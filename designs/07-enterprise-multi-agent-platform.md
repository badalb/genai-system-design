# System Design 07 — Enterprise Multi-Agent Platform

Architecture reference for Principal Engineers. All figures are illustrative, not measured benchmarks. No implementation is required.

## 1. Problem and requirements

Provide a shared platform for registering, discovering, scheduling and governing specialized agents across enterprise teams. Support sequential and parallel workflows, dynamic delegation, structured results, MCP tools, A2A remote agents, durable state, human approvals, tenant isolation, observability and evaluation. Example: release assessment delegates quality, security, infrastructure and compliance checks; mandatory policies determine GO/NO_GO/CONDITIONAL or INCONCLUSIVE.

Targets: 1,000 tenants, 10,000 registered agents, 1M workflows/day, 200 peak submissions/s, 99.95% availability, P95 dispatch below 500 ms, 60s mean active duration. Long-running workflows may suspend for days without holding a worker. Zero tolerance for unauthorized actions.

## 2. Capacity

At six tasks/workflow and three model calls/task: 6M tasks/day, 18M calls/day, 11.57 average workflows/s, 1,200 peak tasks/s and 3,600 peak model calls/s under steady-state amplification. At 4,000 input and 500 output tokens/call: 72B input and 9B output tokens/day; peak 972M total tokens/minute. Hypothetical $0.50/M input and $2/M output implies $54,000/day before other costs. Little's law gives 12,000 active workflows at 200/s and 60s mean duration. Actual bursts, retries, cache hits and provider quotas require measurement.

## 3. Architecture

```mermaid
flowchart TD
 U[Enterprise clients] --> G[API gateway]
 G --> O[Workflow orchestrator]
 O <--> R[Agent registry]
 O <--> S[Durable state]
 O --> P[Policy engine]
 O --> D[Task scheduler]
 D --> Q[Durable queues]
 Q --> W[Agent workers]
 W --> A[Remote A2A agents]
 W --> L[LLM gateway]
 W --> C[Context service]
 W --> T[MCP and API tools]
 T --> E[Action policy enforcement]
 E --> H[Human approval and controlled executor]
 W --> S
 S --> O
```

Control plane: registry, versioning, workflow definitions, policies and quotas. Execution plane: scheduler, workers, context, model and tool calls. Cross-cutting audit, telemetry, evaluation and billing. Separate pools and admission controls prevent one tenant or agent type from exhausting shared capacity.

## 4. Registry and contracts

Register capability, agent ID/version, endpoint, supported protocol, input/output schema, tenant scope, side-effect classification, timeout and health. Filter by authorization and compatibility before ranking by quality, latency and cost. Pin versions for running workflows. Discovery does not grant invocation permission.

Internal delegation envelope: workflow_id, task_id, parent_task_id, capability, contract_version, tenant scope, input, deadline and budget. Authenticate the caller and derive tenant scope from trusted identity, not payload alone. Result: task status, business outcome, evidence IDs, agent version and artifact references. COMPLETED and NO_GO can coexist. Internal contracts are not standardized A2A wire schemas.

## 5. Orchestration patterns

Sequential for dependent steps; parallel fan-out/fan-in for independent checks; supervisor-worker for dynamic decomposition; evaluator-optimizer for bounded repairs; hierarchical for multiple domains. Prefer deterministic DAGs when business flow is predictable. Do not require multiple agents for tasks a single agent can handle.

```mermaid
flowchart TD
 F[Fetch release] --> Q[Quality]
 F --> S[Security]
 F --> I[Infrastructure]
 F --> C[Compliance]
 Q --> A[Aggregate]
 S --> A
 I --> A
 C --> A
 A --> P[Deterministic policy decision]
 P --> H[Approval if needed]
```

## 6. Scheduling and backpressure

Persist dependency state; dispatch ready tasks through durable queues. Weighted fair scheduling, tenant quotas, priorities, leases, deadlines, bounded fan-out and model-aware admission. Kafka transports events but does not itself implement DAG scheduling. Separate worker pools by capability/resource class. Autoscale by queue age, throughput and saturation, not just CPU. Reserve capacity for critical workflows.

## 7. MCP and A2A

MCP connects AI applications to tools, resources and prompts; A2A supports delegation and task/result exchange between independent agents. A supervisor may delegate a quality assessment through A2A; the specialist may use MCP to query test reports. Neither protocol substitutes for authorization, workflow durability or policy enforcement. Use internal typed calls when independent remote agents are unnecessary.

## 8. Durable execution

Persist workflow definition version, task states, agent versions, checkpoints, evidence, budgets, approval state and ownership epoch. States: submitted, running, waiting, retrying, completed, failed, cancelled. Resume from checkpoints and reconcile uncertain side effects. Suspended workflows release workers. LangGraph can manage bounded agent reasoning; Temporal can manage the outer durable workflow, with explicit retry ownership. Avoid overlapping engines without a clear need.

```mermaid
sequenceDiagram
 participant O as Orchestrator
 participant W as Worker
 participant L as Operation ledger
 participant T as Target
 O->>W: Dispatch stable operation ID
 W->>L: Reserve operation
 W->>T: Execute with idempotency key
 T-->>W: Success
 Note over W: Crash before recording success
 O->>W: Retry after lease expiry
 W->>L: Check operation
 W->>T: Reconcile status
 T-->>W: Already completed
 W->>L: Record confirmed outcome
```

Use leases, fencing, optimistic concurrency, transactional outbox and inbox deduplication. External systems must enforce idempotency or fencing for those protections to extend beyond the platform. Unknown non-idempotent outcomes require reconciliation or escalation, not blind retries.

## 9. Shared state and context

Authoritative workflow facts are separate from task-local state and advisory historical memory. Agents write namespaced results with version checks; reducers merge deterministically. Large artifacts live in object storage with authorized references. Scope context by task and tenant, retain provenance, budget tokens and share only necessary cross-domain facts. Four agents receiving 5K rather than 20K tokens each reduce specialist input from 80K to 20K (75%, excluding coordination).

## 10. Conflict resolution and policy

Distinguish factual disagreement, missing evidence and policy conflict. Validate evidence and freshness, preserve dissent, ask for targeted verification and escalate unresolved mandatory checks. A critical security blocker cannot be overridden by majority vote or supervisor prose. A deterministic policy engine returns NO_GO for verified blockers, INCONCLUSIVE for missing mandatory evidence, CONDITIONAL for permitted conditions, GO only when all required checks pass. Policy precedence is explicit.

## 11. Budget and autonomy governance

Hierarchical tenant/workflow/task budgets for tokens, model calls, tool calls, money, time, fan-out and depth. Atomically reserve before delegation; reconcile actual usage, retain reservations for unknown outcomes. Child agents cannot expand parent scope. Detect repeated task signatures and no-progress loops; stop on budget exhaustion. Cancellation propagates but cannot undo already committed effects. Independent kill switches and scoped credentials enforce policy.

## 12. Human approval and security

Separate recommendation from execution. Approval binds tenant, actor, exact action/parameters, target, evidence and policy versions, expiry and operation ID. Revalidate state and policy immediately before execution; changed actions require new approval. Use workload identity, least privilege, audience-bound short-lived delegated credentials, tenant isolation, tool allowlists, egress controls and audit. Treat agent messages, tool results and retrieved documents as untrusted data; do not allow them to grant privileges. Validate artifacts and structured outputs. Remote agents must enforce their own authorization.

## 13. Reliability and consistency

Strong transactional invariants for task ownership, approval consumption, budget reservation and operation ledger. Eventual consistency for registry health, search indexes and analytics; validate current authorization at use. Worker crash: recover checkpoint. Remote timeout: reconcile or retry only safe tasks. Missing mandatory result: INCONCLUSIVE, not GO. Provider outage: policy-compatible fallback. Queue overload: admission control and fairness. State store unavailable: pause unsafe execution. Partial results must identify missing evidence. Use deadlines, jittered retries, circuit breakers and bounded retry amplification.

## 14. Evaluation and observability

Trace workflow/task/model/tool spans using correlation IDs; record versions, latency, cost, retries, queue age, evidence and policy decisions without leaking secrets. Evaluate individual agents and end-to-end workflows. Golden scenarios: successful release, critical blocker, missing security result, contradictory evidence, duplicate delivery, worker crash, stale result, expired approval, cross-tenant request, budget exhaustion and delegation loop. Measure task success, mandatory check coverage, false GO rate, cost per successful workflow, recovery success, policy violations and latency. Require zero mandatory invariant violations in release gates; no aggregate score can hide a security failure. Use deterministic assertions plus calibrated human/LLM evaluation for semantic quality.

## 15. Technology and trade-offs

Spring Boot/FastAPI APIs; PostgreSQL durable state; Kafka event backbone; Temporal or equivalent workflow engine; LangGraph bounded agent execution; A2A remote delegation; MCP tool integration; Redis ephemeral caching; S3 artifacts; OPA or equivalent policy engine; enterprise LLM gateway; Kubernetes workers; OpenTelemetry/Prometheus/Grafana. Choose minimal components initially. Prefer centralized policy with distributed enforcement, structured contracts over free text, scoped context over shared transcript, bounded autonomy over unrestricted loops, durable asynchronous execution over synchronous chains for long tasks.

## 16. Interview questions

1. Why multi-agent? Independent capabilities, ownership and parallelism; not always better than one agent.
2. MCP vs A2A? Tool/context integration vs independent agent delegation.
3. How schedule tasks? Durable dependency state, ready queues, fair scheduling and leases.
4. How recover crashes? Checkpoints plus reconciliation of external effects.
5. How avoid duplicate actions? Stable IDs, idempotent targets, ledger and reconciliation.
6. How resolve conflicts? Evidence verification and deterministic mandatory policies.
7. How control costs? Hierarchical atomic budgets and model routing.
8. How isolate tenants? Trusted identity and authorization at every retrieval and action boundary.
9. How handle missing results? Explicit partial/inconclusive status; never silently pass mandatory checks.
10. How evaluate? Agent-level quality plus workflow outcomes and mandatory invariants.

## 17. Interview presentation

45 minutes: requirements 5, capacity 5, architecture 7, scheduling and durability 10, governance and security 8, evaluation and failures 5, trade-offs 5.

Principal takeaway: a multi-agent platform is a distributed workflow and execution platform augmented by probabilistic reasoning. Agents propose; deterministic software controls state, resources, permissions and consequential actions.
