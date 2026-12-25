# 09 — LLM Serving Platform

> Design 9 of 10 | High-level architecture focus

## 1. Problem statement

Design an enterprise platform that serves multiple foundation models reliably at scale across internal chat, RAG assistants, coding assistants, customer support agents, multi-agent workflows and document intelligence pipelines.

The platform exposes a consistent API while centrally managing provider integrations, model selection, authentication, rate limits, concurrency, retries, streaming, usage tracking and failures.

**Scope:** serving architecture, routing, concurrency, latency, autoscaling, reliability, cost, security and observability. GPU internals, quantization, kernel optimization, training and deep model optimization are out of scope.

## 2. Requirements

### Functional

1. Unified API for external providers and self-hosted models.
2. Model discovery, metadata and version management.
3. Routing based on task, quality, latency, cost, capacity and availability.
4. Streaming and non-streaming inference.
5. Tenant authentication, quotas, rate limits and budgets.
6. Timeouts, bounded retries, fallback and circuit breakers.
7. Usage, token and cost tracking.
8. Request-level observability and evaluation.
9. Synchronous and asynchronous inference.
10. Controlled model rollout, version pinning and rollback.

### Non-functional assumptions

| Requirement | Illustrative target |
|---|---:|
| Registered tenants | 1,000 |
| Daily active users | 100,000 |
| Requests/day | 10 million |
| Average request rate | 116 req/s |
| Peak request rate | 1,000 req/s |
| Availability | 99.95% |
| Gateway overhead | P95 < 100 ms |
| First-token latency | P95 < 2 seconds* |
| Tenant isolation | Mandatory |

\* A target for a suitably provisioned deployment; actual latency depends on model, prompt, provider and workload.

## 3. Capacity estimation

Average request rate:

`10,000,000 / 86,400 ≈ 116 requests/second`

Assume peak-to-average ratio of approximately 8.6: peak is approximately 1,000 requests/second.

Assume 4,000 input tokens and 500 output tokens per request:

| Metric | Average | Peak |
|---|---:|---:|
| Requests/sec | 116 | 1,000 |
| Input tokens/sec | 464,000 | 4,000,000 |
| Output tokens/sec | 58,000 | 500,000 |
| Total tokens/sec | 522,000 | 4,500,000 |

Using Little's Law, `L = λW`. At 1,000 requests/sec and an assumed average duration of 8 seconds, in-flight concurrency is approximately 8,000. This is not a fixed worker count: streaming connections, provider concurrency limits, queues and async execution all affect implementation.

## 4. High-level architecture

```mermaid
flowchart TB
    A[Applications: RAG, Chat, Agents, Coding] --> B[API Gateway]
    B --> C[Authentication and Tenant Policy]
    C --> D[Quota and Rate Limiter]
    D --> E[Request Normalization]
    E --> F[Model Router]
    F --> G[Model Registry]
    F --> H[Routing Policy Engine]
    F --> I[Capacity and Health Manager]
    H --> J[Provider Adapter Layer]
    I --> J
    J --> K[External LLM Providers]
    J --> L[Self-hosted Model Serving]
    J --> M[Streaming Response Handler]
    M --> A
    B --> N[Usage and Cost Events]
    J --> N
    N --> O[Analytics and Observability]
    P[Async Job Queue] --> Q[Inference Workers]
    Q --> J
```

Separate two logical planes:

- **Control plane:** model registry, routing policies, tenant configuration, model versions, quotas and deployment configuration.
- **Data plane:** authentication, normalization, routing, inference execution, streaming and usage metering.

This separation allows configuration and model lifecycle changes without coupling them to every request-serving instance.

## 5. Core components

### 5.1 API Gateway

The gateway is the common entry point. It authenticates clients, identifies tenants, validates schemas and payload sizes, enforces quotas, assigns request/correlation IDs, applies deadlines, supports streaming, and publishes usage events.

A normalized request could look like:

```json
{
  "tenant_id": "tenant-123",
  "model": "enterprise-chat",
  "task": "question-answering",
  "messages": [{"role": "user", "content": "Explain distributed tracing"}],
  "max_tokens": 500,
  "stream": true
}
```

Applications should not need to understand provider-specific request formats.

### 5.2 Model Registry

The registry is the control-plane source of truth for model metadata:

- Model ID, provider and deployment endpoint.
- Supported modalities and capabilities.
- Context window and output limits.
- Pricing metadata and usage units.
- Model/deployment version and lifecycle state.
- Health, availability and capacity metadata.
- Tenant access policy.

Frequently used metadata can be cached by serving instances. Avoid making the registry a synchronous bottleneck for every token or streaming event.

### 5.3 Model Router

The router selects an eligible model using task type, required capabilities, quality target, latency budget, estimated tokens, tenant allowlist, provider health, capacity and cost constraints.

Example routing policy:

| Task | Preferred route | Fallback |
|---|---|---|
| Classification | Small, low-cost model | General-purpose model |
| Coding | Code-specialized model | Approved general model |
| Complex reasoning | Reasoning model | Approved alternative |
| Summarization | Fast model | General-purpose model |
| Embeddings | Embedding model | Secondary embedding deployment |

A conceptual score is:

`Score(m) = wq × Q(m) − wl × L(m) − wc × C(m) − wr × R(m)`

where Q is expected quality, L latency, C cost, R reliability risk and w values are business-defined weights. Apply hard constraints first: tenant permissions, capability requirements and data-handling restrictions cannot be overridden by a favorable score.

Start with deterministic policies. Add dynamic optimization only when measured workloads justify it.

### 5.4 Provider Adapter Layer

Providers differ in authentication, APIs, streaming protocols, error codes and response schemas. Adapters normalize those differences behind an internal contract.

```python
class ModelProvider:
    async def generate(self, request):
        raise NotImplementedError

    async def stream(self, request):
        raise NotImplementedError

    async def health_check(self):
        raise NotImplementedError
```

Implementations may include external provider adapters, self-hosted inference adapters, embedding adapters and multimodal adapters. This combines the Adapter pattern with a stable internal contract and avoids business-application coupling to a specific vendor.

### 5.5 Inference Execution Layer

Executes requests against the selected deployment. Responsibilities include provider connections, concurrency limits, streaming, deadlines, in-flight request tracking, normalized responses and execution metrics.

Distinguish request concurrency from model execution capacity. A gateway can accept thousands of connections even when the selected model deployment cannot process that many requests simultaneously.

### 5.6 Streaming Response Handler

For interactive applications, stream tokens rather than buffering the full response. Measure time to first token (TTFT) separately from total completion time, propagate client cancellation upstream where supported, handle partial output, and record usage when available.

A mid-stream failure is different from a failure before generation begins. Retrying blindly may duplicate or contradict content already delivered to the client.

## 6. Reliability and traffic management

### 6.1 Rate limiting and quotas

Enforce limits at multiple levels:

- Requests per second per tenant.
- Input and output tokens per minute.
- Concurrent requests per tenant.
- Daily/monthly spend budgets.
- Model-specific provider limits.

Request-count-only limiting is insufficient because a large-context request consumes more resources than a short classification request.

Use token-aware admission control: estimate token use, reserve input/output budget, admit or reject, reconcile reservation against actual usage, and release unused reservation. A Redis-backed limiter or dedicated quota service can provide distributed atomic operations. Define safe behavior if the quota store becomes unavailable.

### 6.2 Queueing and backpressure

Use bounded queues and admission control rather than accepting unlimited work. Interactive chat needs strict deadlines; bulk extraction and embedding workloads can wait; offline evaluation can run as background work. Apply priority and fair scheduling where required. Avoid unbounded queues that consume memory and accumulate expired work.

| Workload | Execution approach |
|---|---|
| Interactive chat | Synchronous, streaming |
| Agent task | Synchronous or bounded async |
| Bulk document extraction | Asynchronous queue |
| Embedding generation | Batch processing |
| Offline evaluation | Background workers |

### 6.3 Retry, fallback and circuit breakers

| Failure | Handling |
|---|---|
| Provider rate limit | Respect retry guidance, bounded by deadline |
| Temporary provider error | Bounded retry with backoff and jitter |
| Provider unavailable | Open circuit; consider approved fallback |
| Invalid request | Do not retry |
| Authentication failure | Do not retry blindly |
| Client cancellation | Cancel upstream where supported |
| Timeout | Retry only if safe and within remaining deadline |

Circuit breaker states: **closed** (normal traffic), **open** (fail fast or route elsewhere), **half-open** (limited probes). Fallback must preserve required capabilities, tenant permissions, data-handling constraints and quality expectations. Retrying inference and retrying a downstream business action are separate concerns.

## 7. Scaling and concurrency

| Component | Scaling approach |
|---|---|
| API Gateway | Stateless horizontal autoscaling |
| Router | Stateless horizontal scaling |
| Registry | Replication and metadata caching |
| Rate limiter | Partitioning and atomic distributed operations |
| Queue | Partitioning and consumer scaling |
| Inference workers | Scale against deployment capacity |
| Observability | Independent ingestion and storage scaling |

For self-hosted serving, use queue depth, in-flight requests, token throughput, TTFT, generation latency and deployment capacity as scaling signals. CPU utilization alone is insufficient. Account for model loading/warm-up, maintain minimum warm capacity for latency-sensitive traffic, protect active requests during scale-in, and use cooldowns to prevent oscillation.

GPU internals and low-level inference optimization are outside this design's scope.

## 8. Synchronous versus asynchronous serving

**Synchronous:** request-response API, streaming output, strict deadline, immediate result and client cancellation. Best for chat and interactive agents.

**Asynchronous:** submit job, receive job ID, queue and execute, poll or receive callback, persist result. Best for long-running extraction, bulk jobs and offline workloads.

Example:

```http
POST /v1/inference/jobs
```

```json
{"job_id": "job-123", "status": "accepted"}
```

The client later calls `GET /v1/inference/jobs/job-123`. A durable job state machine should distinguish accepted, queued, running, succeeded, failed and cancelled.

## 9. Cost management

With 10 million requests/day, 4,000 input tokens and 500 output tokens per request:

- Input: 40 billion tokens/day.
- Output: 5 billion tokens/day.
- Total: 45 billion tokens/day.

Illustrative pricing example: input at $1 per million tokens and output at $4 per million tokens gives:

`40,000 × $1 + 5,000 × $4 = $60,000/day`

This is a hypothetical calculation, not a current provider quote or forecast. Actual cost depends on model mix, caching, provider pricing, discounts and workload.

Optimization strategies:

1. Route simple tasks to smaller models.
2. Use exact or semantic caching where correctness permits.
3. Avoid repeatedly sending irrelevant conversation history.
4. Enforce context and output-token limits.
5. Batch suitable offline workloads.
6. Attribute cost by tenant, application, model and task.
7. Detect abnormal token consumption.
8. Measure cost per successful business task, not only cost per token.

## 10. Security and multi-tenancy

- Authenticate with API keys, OAuth2 or workload identity.
- Apply tenant-specific model allowlists, quotas and budgets.
- Separate provider and deployment credentials.
- Store secrets in a secrets manager.
- Encrypt data in transit and at rest.
- Avoid logging raw prompts/responses by default.
- Apply configurable PII masking and retention policies.
- Restrict access to traces, logs and usage records.
- Prevent cross-tenant cache leakage.

Cache keys should account for tenant, authorization scope, model/version, request content and relevant parameters/policy context. Semantic caching still requires authorization checks before returning a result. Observability must not become a secondary data-leakage channel.

## 11. Observability and evaluation

| Category | Metrics |
|---|---|
| Traffic | Requests/sec, accepted, rejected |
| Latency | Gateway latency, TTFT, total latency |
| Model | Input/output tokens, generation throughput |
| Reliability | Error, timeout and fallback rates |
| Capacity | In-flight requests, queue depth |
| Provider | Availability, rate-limit responses |
| Cost | Cost per request, tenant and model |
| Quality | Task success, evaluation scores, feedback |

Use OpenTelemetry for traces, Prometheus for metrics, Grafana for dashboards and an analytical store for usage/cost. Propagate correlation IDs across gateway, router, adapter and provider calls. Avoid raw prompts as metric labels due to cardinality and privacy risks.

Maintain golden datasets for representative workloads. Evaluate task correctness, structured-output validity, tool-call correctness, unsupported-claim rate, safety/policy compliance, latency and cost. A fast, inexpensive model is not necessarily suitable for a task.

## 12. Model rollout and version management

Treat model upgrades like production software deployments:

1. Register the new version.
2. Validate capabilities and access policies.
3. Run offline golden-dataset evaluation.
4. Use shadow traffic where feasible.
5. Route a small percentage of live traffic.
6. Compare quality, latency, errors and cost.
7. Gradually increase traffic.
8. Roll back when acceptance criteria are violated.

Keep version pinning for applications requiring predictable behavior. An alias should not silently change production behavior without governance and observability.

## 13. Technology choices

| Layer | Options |
|---|---|
| API gateway | Spring Boot, FastAPI, Envoy |
| Routing and policy | Java, Python, policy engine |
| Registry | PostgreSQL |
| Rate limiting | Redis |
| Queue | Kafka, RabbitMQ, cloud queues |
| Workflow | Temporal |
| Provider integration | Provider SDKs behind adapters |
| Self-hosted serving | vLLM, Triton, managed inference services |
| Observability | OpenTelemetry, Prometheus, Grafana |
| Analytics | ClickHouse, data lake |
| Secrets | Cloud secrets manager, Vault |
| Deployment | Kubernetes |

These are options, not a requirement to use every technology. The right stack depends on whether the platform primarily brokers external providers, operates self-hosted models or does both.

## 14. Architectural trade-offs

| Decision | Option A | Option B | Consideration |
|---|---|---|---|
| Routing | Rule-based | Dynamic scoring | Start deterministic; optimize from measurements |
| Serving | External providers | Self-hosted | Managed simplicity vs control |
| Execution | Synchronous | Asynchronous | Interactive latency vs long-running jobs |
| Registry | Central DB | Distributed config | Governance vs operational complexity |
| Quotas | Gateway-local | Distributed | Simplicity vs global enforcement |
| Fallback | Same model family | Cross-model | Compatibility and quality |
| Cache | Exact | Semantic | Reliability vs higher hit potential |
| Deployment | Shared pool | Isolated pools | Utilization vs tenant isolation |

Recommended starting point: centralized gateway, deterministic routing, provider adapters, tenant-aware quotas, observability and bounded retries. Add sophisticated routing and capacity optimization only when measured traffic justifies the complexity.

## 15. Failure scenarios

| Scenario | Expected response |
|---|---|
| Primary provider unavailable | Circuit breaker and approved fallback |
| Provider rate limit reached | Admission control and bounded retry |
| Router instance crashes | Stateless replacement; preserve request deadline |
| Redis unavailable | Fail safely according to quota policy |
| Queue backlog grows | Backpressure, priority handling, admission control |
| Client disconnects | Cancel upstream generation where possible |
| Usage event lost | Durable publication or reconciliation |
| Model version degrades | Roll back routing configuration |
| Tenant exceeds budget | Reject or defer per tenant policy |
| Observability pipeline fails | Buffer or shed optional telemetry without blocking inference |

The observability pipeline should not become a dependency that takes down inference. Critical billing/usage events need stronger delivery guarantees than optional debug logs.

## 16. End-to-end request flow

```mermaid
sequenceDiagram
    participant App as Application
    participant GW as API Gateway
    participant Policy as Policy and Quota
    participant Router as Model Router
    participant Model as Model Provider
    participant Obs as Usage and Observability
    App->>GW: Chat completion request
    GW->>Policy: Authenticate and reserve quota
    Policy-->>GW: Approved
    GW->>Router: Normalized request
    Router->>Router: Select eligible healthy model
    Router->>Model: Execute inference
    Model-->>Router: Stream tokens
    Router-->>GW: Normalized stream
    GW-->>App: Stream response
    Model-->>Router: Completion and usage
    Router->>Obs: Publish execution metrics
    GW->>Policy: Reconcile actual usage
    GW->>Obs: Publish request outcome
```

## 17. Interview questions

1. **LLM Gateway vs LLM Serving Platform?** A gateway provides unified access, policy and routing. A full serving platform additionally manages inference execution, capacity, deployment lifecycle, concurrency, scaling and operations. Boundaries vary by organization.
2. **Why a model router?** Models differ in capabilities, cost, latency and availability; routing selects an eligible model for each task.
3. **How prevent one tenant consuming all capacity?** Tenant quotas, token budgets, concurrency limits, fair scheduling and reserved capacity.
4. **Why token-based rate limiting?** Request counts do not reflect resource use; large-context requests can be much more expensive.
5. **How handle provider failure?** Deadlines, bounded retries, circuit breakers, health-aware routing and approved fallback; avoid blind retries after partial streaming output.
6. **How improve TTFT?** Reduce gateway overhead and queueing, select low-latency models, maintain warm capacity and control prompt size; measure TTFT separately.
7. **How serve millions of async jobs?** Durable submission, partitioned queues, bounded workers, tenant-aware scheduling, idempotency, checkpointing and persisted results.
8. **How safely roll out a model?** Golden-set evaluation, shadow traffic, canary rollout, version pinning, monitoring and rollback.
9. **How implement global quotas?** Distributed quota service or atomic shared counters, token reservation/reconciliation and explicit failure behavior.
10. **How measure success?** Availability, latency, throughput, task quality, cost per successful task, tenant fairness and policy violations.

## 18. Connecting traditional software engineering to LLM serving

| Traditional engineering | LLM serving application |
|---|---|
| API Gateway | Unified model API |
| Service discovery | Model registry and deployment discovery |
| Load balancing | Model/provider routing |
| Circuit breakers | Provider failure isolation |
| Rate limiting | Request and token quotas |
| Distributed tracing | End-to-end inference traces |
| Message queues | Async inference and batch jobs |
| Multi-tenancy | Tenant-specific model access and budgets |
| Feature flags | Model rollout and routing policies |
| SLOs/error budgets | TTFT, availability and completion latency |
| Cost attribution | Token-level usage and model cost |

GenAI adds model-specific concerns—prompt context, tokens, quality evaluation, hallucination, model versions and safety—but the underlying engineering foundations remain familiar.

## 19. Principal Engineer takeaways

1. Separate control plane from request-serving data plane.
2. Normalize provider APIs behind stable contracts.
3. Apply hard constraints before optimizing quality, cost and latency.
4. Enforce token-aware quotas and concurrency limits.
5. Treat streaming cancellation and partial failures as first-class scenarios.
6. Use bounded queues and backpressure.
7. Make model rollout measurable and reversible.
8. Track quality and cost alongside conventional service SLOs.
9. Isolate tenant data, credentials, caches and observability.
10. Optimize for successful business outcomes rather than raw token throughput.

**Core idea:** an LLM Serving Platform is not merely an API proxy around a model. It is a multi-tenant distributed system responsible for model access, inference execution, capacity management, reliability, governance and economics.
