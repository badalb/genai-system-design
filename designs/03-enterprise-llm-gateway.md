# 03 — Enterprise LLM Gateway

Principal Engineer / Architect reference. This chapter extends a single-process reference implementation into a hypothetical distributed production architecture. All workload and pricing figures are assumptions, not benchmarks or current provider prices.

## 1. Requirements

Unified provider-independent API; model eligibility and routing; exact and semantic caching; token rate limits, quotas and financial budgets; retries, fallback, circuit breakers; streaming; asynchronous jobs; tenant isolation; audit and usage accounting.

| Non-functional requirement | Target |
|---|---:|
| Tenants | 1,000 |
| Applications | 5,000 |
| Daily requests | 50 million |
| Peak throughput | 10,000 QPS |
| Availability | 99.99% |
| Gateway processing overhead P95 | <50 ms, excluding provider, queueing and expensive semantic lookup |
| Regions | 3 |
| Unauthorized model access | Zero tolerance |

## 2. Capacity estimation

Assume 3,000 input and 500 output tokens per request, mean duration 5 seconds. Average QPS = 50M/86,400 = 579. Peak concurrency = 10,000 × 5 = 50,000. Daily input/output = 150B/25B tokens. Peak input/output throughput = 1.8B/300M tokens per minute. These are logical requests; retries and agent calls add load.

Fictional pricing: $1 per million input tokens and $4 per million output tokens. Cost per request = (3,000 × 1 + 500 × 4)/1M = $0.005. Daily cost without cache = $250,000. At 20% valid answer-cache hits, cost = $200,000/day or $6M/30 days, saving $50,000/day before cache infrastructure and other calls. Actual prices, token mix and provider capacity require measurement.

## 3. Architecture

```mermaid
flowchart TD
    CP[Control plane: tenants, model registry, pricing, secrets] --> CFG[Versioned policy snapshots]
    CFG -.-> GW[Regional gateway instances]
    A[Enterprise applications] --> GW
    GW --> AUTH[Authentication and ingress admission]
    AUTH --> R[Eligibility and model routing]
    R --> C[Authorized cache]
    C -->|Miss| B[Token and budget reservation]
    B --> E[Resilient provider executor]
    E --> P[Provider adapters and LLMs]
    P --> L[Durable usage ledger and reconciliation]
    L --> OUT[Response or stream]
    C -->|Hit| OUT
    B <--> REDIS[(Regional Redis counters)]
    L --> K[Outbox and Kafka]
    K --> ANALYTICS[Analytics and billing]
```

Control plane distributes immutable policy versions; data plane uses local snapshots. Security revocation requires bounded staleness and authoritative checks for sensitive operations. Credentials are resolved from a secret manager, not embedded in snapshots.

## 4. Request lifecycle

```mermaid
sequenceDiagram
    participant A as Application
    participant G as Gateway
    participant B as Governance
    participant P as Provider
    participant L as Ledger
    A->>G: Request with scoped idempotency key
    G->>G: Authenticate, ingress limit, route, cache lookup
    alt Cache hit
        G-->>A: Authorized cached response
    else Cache miss
        G->>B: Reserve estimated tokens and cost
        B-->>G: Reservation ID
        G->>P: Execute attempt
        P-->>G: Output and usage
        G->>L: Persist usage and reconcile reservation
        G-->>A: Response or completion event
    end
```

Streaming deltas may precede final usage reconciliation. Every retry or fallback gets its own attempt ID and admission. Ingress is charged once per logical request. Cache hits consume ingress capacity but not new generation tokens.

## 5. Intelligent model routing

Filter by tenant permission, residency, model capabilities, context/output limits, enabled status and mandatory quality/latency/cost constraints. Rank eligible models by estimated cost, quality and latency. Use deterministic tie-breaking. Unknown mandatory metadata fails eligibility. No eligible model means explicit rejection, not silent relaxation. Quality scores come from versioned task-specific evaluation; latency and cost estimates are not guarantees. Separate policy eligibility from dynamic provider health. Reserve output capacity using model-specific tokenization and pricing.

## 6. Distributed rate limiting

Use a weighted token bucket per tenant and provider/model capacity pool. For elapsed time t, refill = min(capacity, previous balance + rate × t); atomically check and debit estimated input + maximum output. Example: 60,000 TPM = 1,000 tokens/s refill; request reserves 3,500 tokens. If actual usage is 2,800, refund 700 only when usage is known and the bucket semantics permit it. Provider rate limits may count estimated or requested tokens differently; maintain provider-specific admission separately from actual usage accounting.

Redis Lua can atomically update related keys on the same cluster hash slot. Cross-slot tenant and provider limits require separate reservations with rollback/expiry or a coordinated admission service; a Lua script does not provide cluster-wide atomicity. Use Redis server time with monotonic guards, TTLs, bounded retries and idempotent reservation IDs. Redis failover can lose acknowledged writes depending on replication configuration. For strict financial limits use durable accounting, not Redis alone. Hot tenants may use hierarchical regional allocations; avoid a single global counter on every request.

## 7. Financial governance

```mermaid
stateDiagram-v2
    [*] --> RESERVED
    RESERVED --> RECONCILED: Known usage
    RESERVED --> RELEASED: Confirmed no charge
    RESERVED --> UNRESOLVED: Unknown outcome
    UNRESOLVED --> RECONCILED: Provider reconciliation
    UNRESOLVED --> RELEASED: Confirmed no charge
```

Example: tenant daily budget $100, settled $90, outstanding reservations $8, available $2. A $3 reservation must be rejected. A $1.50 reservation is accepted; if actual cost is $0.90, settled becomes $90.90 and outstanding returns to $8, leaving $1.10. Use integer microcurrency or Decimal, immutable pricing version, tenant/request/attempt IDs, unique settlement constraints and atomic transactions. A timeout is not proof of zero usage. Unknown reservations remain outstanding until reconciled. Actual usage may exceed estimates; record overage and stop further admissions. Strict caps require conservative upper bounds and provider enforcement. Use durable ledger and transactional outbox; Kafka is not the balance authority. Reconcile provider reports with internal usage; exactly-once accounting does not guarantee exactly-once provider billing.

## 8. Multi-region architecture

```mermaid
flowchart TD
    U[Global traffic router] --> A[Region A gateway]
    U --> B[Region B gateway]
    U --> C[Region C gateway]
    A --> RA[Regional admission and ledger]
    B --> RB[Regional admission and ledger]
    C --> RC[Regional admission and ledger]
    G[Global allocation authority] --> RA
    G --> RB
    G --> RC
    RA --> E[Usage reconciliation]
    RB --> E
    RC --> E
```

Choose active-active regional data planes with escrow-like budget and token allocations. A $1,000 global budget can allocate $400/$350/$250. Regions admit locally within their allocations; transfer only unspent, unreserved capacity using durable, fenced ownership changes. During a partition, continue within valid allocations, deny further admissions when exhausted. Do not reissue an unreachable region's allocation until safely revoked/reconciled. This trades utilization for bounded exposure and low latency. Global strong consistency is an alternative with cross-region latency and partition availability trade-offs. Respect data residency during failover.

## 9. Resilience and streaming

Retry transient failures with bounded exponential backoff, jitter, deadline and Retry-After. Do not retry invalid requests or authorization failures. Circuit breakers use CLOSED/OPEN/HALF_OPEN and bounded probes per provider failure domain. Bulkheads isolate provider and tenant concurrency. Fallback must preserve mandatory capability, residency, quality and cost policies; explicit model fallback requires permission. Never silently switch models after streaming output. Persist partial status and reconcile unknown usage. Cancellation is cooperative and may not stop provider billing. Use bounded queues and weighted fair scheduling; reject overload rather than allowing unbounded latency. Async jobs need durable queue, ownership, idempotency, status and cancellation.

## 10. Caching

Exact cache key includes trusted tenant and authorization scope, resolved model/version, prompt/version, messages, generation settings, knowledge version and response schema. Semantic lookup filters compatibility before similarity. Bypass personalized, dynamic, sensitive, tool-bearing or uncertain requests. Revalidate current authorization and freshness. Use TTL, bounded eviction, single-flight and stampede protection. Provider prefix caching saves computation, not necessarily entire calls; account for actual provider pricing.

## 11. Security

Authenticate via OIDC or scoped service credentials. Enforce tenant/model allowlists, residency, quotas and data handling before invocation. Store provider keys in Vault/KMS-backed secret manager; rotate without exposing credentials. Redact logs, encrypt transport/storage, isolate caches and ledger records. Treat prompts and tool results as untrusted. The gateway governs model consumption; business tool authorization belongs to the execution platform. Fail closed on unknown critical permissions or financial authority.

## 12. Failure handling

| Failure | Response |
|---|---|
| Redis unavailable | Reject strict admission or use preallocated safe capacity |
| Ledger unavailable | Do not initiate unaccountable new calls |
| Provider timeout | Preserve unknown usage, reconcile; retry only with new reservation |
| Region unavailable | Route eligible new requests to another region with available allocation |
| Control plane unavailable | Use valid snapshots; fail closed when critical policy expires |
| Cache unavailable | Bypass with capacity controls |
| Kafka unavailable | Retain durable outbox and publish later |
| Stream disconnect | Bounded replay or persisted snapshot; reconcile usage |

## 13. Observability and evaluation

Measure logical requests separately from provider attempts; P95 gateway overhead, TTFT, completion latency, tokens/minute, active streams, queue delay, cache hit rate, provider failures, retry amplification, reserved/settled/unresolved spend, reconciliation lag and tenant fairness. Use OpenTelemetry traces without raw prompts or high-cardinality metric labels. Golden scenarios validate eligibility, cross-tenant isolation, atomic admission, duplicate settlement, unknown usage, regional allocation transfer, fallback and recovery. Zero tolerance for unauthorized access and duplicate settlement; load and chaos tests verify capacity and failure assumptions.

## 14. Technology selection and trade-offs

Spring Boot or FastAPI for gateway; Redis for regional fast counters/cache; PostgreSQL or strongly consistent distributed SQL for durable ledger/control plane; Kafka for asynchronous events; Vault/KMS for credentials; OpenTelemetry/Prometheus/Grafana for telemetry; Kubernetes for regional deployment. Choose durable accounting over Redis-only budgets, local allocations over global per-request coordination, constrained routing over cheapest-model-only, bounded retries over unlimited resilience, and fail-closed security over availability. Benchmark before selecting shard counts or claiming SLO compliance.

## 15. Interview questions

1. **Why an LLM gateway?** Centralize provider abstraction, model policies, token capacity, cost and resilience.
2. **Why not ordinary RPM limits?** Requests consume very different token and compute resources.
3. **How prevent concurrent budget overspend?** Atomic durable reservations against settled and outstanding spend.
4. **Why Redis Lua?** Atomic low-latency operations on colocated keys; not cross-slot transactions or durable financial truth.
5. **How handle unknown usage?** Keep unresolved reservations and reconcile provider evidence.
6. **How enforce global budgets across regions?** Durable regional allocations with fenced transfers, or strongly consistent global admission.
7. **When is fallback unsafe?** When it violates policy, lacks capacity or would silently replace partial output.
8. **How handle provider throttling?** Provider-specific capacity pools, bounded queues, backoff and eligible alternatives.
9. **How prevent cache leakage?** Scope keys, filter before similarity and revalidate permissions.
10. **How ensure accounting correctness?** Unique attempt IDs, transactional settlement, outbox and reconciliation; no claim of exactly-once external billing.

**Principal takeaway:** An LLM gateway is a distributed resource scheduler and financial governance boundary, not merely a provider proxy. The architecture must balance latency, utilization, availability and enforceable resource limits.
