# System Design 04 — AI Customer Support Platform

Principal Engineer / Architect reference. All figures are illustrative assumptions, not benchmarks.

## 1. Problem statement
Design an e-commerce support platform that answers policy questions, looks up orders, investigates payment issues, performs authorized cancellations/refunds and hands off to human agents. Live transactional facts come from authoritative business APIs, not embeddings. No direct database mutations by the model.

## 2. Requirements
Functional: multi-channel conversations, intent and risk classification, hybrid retrieval, corrective retrieval, bounded agentic investigation, governed tools, durable state, human escalation, audit and feedback.

| Non-functional requirement | Target |
|---|---:|
| Registered customers | 50M |
| Daily conversations | 500K |
| Turns per conversation | 8 |
| Peak turns/sec | 500 |
| Availability | 99.95% |
| P95 first token | <2s |
| Simple response | <8s |
| Complex investigation | <30s excluding approval |
| Automated resolution | 70% target |
| Unauthorized actions | Zero tolerance |

## 3. Capacity estimation
500K × 8 = 4M turns/day, or 46.3 average QPS. At 5 KB per turn, storage is 20 GB/day, 7.3 TB/year, 21.9 TB with three total copies. Excludes attachments, indexes, detailed tool outputs and audit records.

| Workload | Share | Turns/day | Model calls/turn |
|---|---:|---:|---:|
| Knowledge | 40% | 1.6M | 1 |
| Transaction lookup | 30% | 1.2M | 2 |
| Investigation | 20% | 0.8M | 4 |
| Business action | 10% | 0.4M | 3 |

Total 8.4M model calls/day; at the same steady-state peak mix, 1,050 model calls/sec. Includes assumed classification/generation calls within each average; retries and extra model-based evaluation can increase load. At 3,000 input and 400 output tokens per call, peak demand is 189M input and 25.2M output tokens/minute. At a mean turn duration of 8s, Little's law gives 4,000 active turns at peak. Human approval waits are persisted, not active workers.

## 4. Architecture
```mermaid
flowchart TD
    U[Customer channels] --> G[API Gateway]
    G --> C[Conversation Service]
    C --> I[Intent and Risk Router]
    I --> R[Deterministic or Corrective RAG]
    I --> W[Fixed Transaction Workflow]
    I --> A[Bounded Agentic Investigation]
    I --> H[Human Support]
    R --> K[(Authorized Knowledge Index)]
    R --> L[LLM Gateway]
    A --> L
    A --> P[Policy Enforcement]
    W --> P
    P --> T[Governed Tool Adapters]
    T --> S[Order Payment Shipping CRM APIs]
    T --> A
    A --> D[(Durable Case State and Operation Ledger)]
    W --> D
    A --> H
    R --> V[Response Validation]
    W --> V
    A --> V
    V --> U
```
Reuse the knowledge assistant, conversation platform, LLM gateway and durable agent orchestrator. Business systems retain authority over transactions.

## 5. Intent routing and retrieval
Policy questions use deterministic RAG; order status uses a fixed read-only workflow; payment investigations use bounded agentic retrieval; cancellations use fixed policy-controlled workflows; explicit human requests escalate. Classifier confidence is not authorization. Clarify ambiguous requests. Route multi-intent requests into separately governed tasks.

```mermaid
flowchart TD
    Q[Question] --> R[Hybrid Retrieval]
    R --> E{Evidence sufficient?}
    E -->|Yes| A[Grounded answer]
    E -->|No| W[Rewrite or alternate source]
    W --> S[Retrieve again within budget]
    S --> T{Evidence sufficient?}
    T -->|Yes| A
    T -->|No| H[Clarify abstain or escalate]
```
Corrective RAG repairs inadequate retrieval; Agentic RAG selects evidence and tools dynamically. Use effective policy versions, jurisdiction, product and purchase date filters. Never substitute indexed order/payment data for live authoritative facts.

## 6. APIs and case state
`POST /conversations/{id}/messages`, `GET /cases/{id}`, `POST /cases/{id}/confirmations`, `POST /cases/{id}/handoff`. Authenticate and verify ownership on every endpoint. Case fields: case_id, tenant_id, customer_id, conversation_id, intent, status, revision, evidence references, policy version, proposed action, approval and operation IDs, deadline. Case lifecycle: OPEN, INVESTIGATING, WAITING_CUSTOMER, WAITING_APPROVAL, ACTION_PENDING, RESOLVED, ESCALATED, CLOSED. Track operation status separately: PENDING, SUCCEEDED, FAILED, UNKNOWN. Use optimistic revisions and fenced workers. A completed model response is not a resolved case.

## 7. Investigation and controlled actions
Example: payment captured but order pending. Query order, payment and reconciliation APIs; retrieve applicable policy; create an authorized reconciliation ticket if permitted; explain confirmed facts and next steps. Do not invent a refund or promise a completion date.

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Orchestrator
    participant P as Policy Service
    participant L as Operation Ledger
    participant B as Business API
    C->>A: Request refund
    A->>B: Read order and payment
    A->>P: Evaluate eligibility and proposed action
    P-->>A: Eligible subject to confirmation or approval
    A-->>C: Show amount and request confirmation if required
    C->>A: Confirm
    A->>P: Revalidate current policy and approval
    A->>L: Persist stable operation ID
    A->>B: Refund with idempotency key
    B-->>A: Authoritative outcome or timeout
    A->>L: Record outcome or UNKNOWN
    A-->>C: Report verified status only
```
Policy service checks ownership, refundable balance, return window, fraud flags, currency, amount and role. Example fictional thresholds: eligible refund <= ₹1,000 may be automated after required customer confirmation; higher amounts require human approval. Thresholds are illustrative business policy, not universal rules. Business API atomically enforces refundable balance and idempotency. Approval binds customer/order/action/amount/policy/evidence version and expiry. Revalidate before execution. A timeout is not proof of failure: query status using the same operation ID; do not retry blindly. Exactly-once local records do not guarantee exactly-once external effects.

## 8. Human escalation and durable execution
Escalate on explicit request, policy exceptions, high-risk actions, conflicting evidence, exhausted budgets or unresolved issues. Provide authorized handoff summary: customer intent, verified facts, tool outcomes, pending operations, policy citations and proposed next step. Use a durable ticket ID and transactional outbox; acknowledge transfer only after confirmed acceptance. Fence automated actions when human ownership takes over. Approval waits suspend workers; resume from durable checkpoints, revalidate authorization and deadlines. Bound tool calls, replans, retries, concurrency and token/cost budgets.

## 9. Scalability and consistency
Partition conversations/cases by tenant and case ID; route operations to authoritative order/payment services. Scale API by QPS, streaming by connections, orchestration by active tasks, tools by downstream quotas and human queues by backlog/age. Kafka handles ticket events, notifications, feedback and offline evaluation; not every streamed token. Use strong consistency for action admission, ownership, approvals and financial transactions; eventual consistency for knowledge indexes and analytics. Cache policy answers only with applicable policy/version and authorization; avoid caching live order or payment status as authoritative. Use per-tool bulkheads, deadlines and fair scheduling.

## 10. Security and governance
Authenticate customer and derive identity server-side; validate order ownership on every tool call. Restrict tools by capability and risk; validate arguments; never accept arbitrary SQL or URLs. Treat customer messages, retrieved documents and tool output as untrusted data. Minimize PII, mask payment details, encrypt data, redact telemetry and audit actions. Fail closed when authorization or mandatory policy is unavailable. Separate read-only investigation from side-effect execution. No model-generated approval or permission escalation.

## 11. Failure handling
| Failure | Response |
|---|---|
| Knowledge retrieval insufficient | Bounded correction, clarify or escalate |
| Order API unavailable | Report inability to verify; retry within deadline |
| Payment API timeout after refund | Mark UNKNOWN and reconcile |
| Duplicate request | Stable operation ID and idempotent business API |
| Agent loop | Terminate on budget/no progress |
| Worker crash | Resume durable checkpoint and reconcile operations |
| Human queue unavailable | Persist pending handoff; do not claim transfer |
| Authorization unavailable | Fail closed |
| LLM unavailable | Eligible fallback or deterministic support path |

## 12. Evaluation and observability
Track verified resolution, repeat contact within a defined window (e.g. 7 days), escalation appropriateness, CSAT, grounding, policy compliance, tool accuracy, duplicate actions, cost per resolved case, TTFT, end-to-end latency, queue age and unresolved operations. Automation rate alone is insufficient. Define automated resolution as verified resolved cases without human intervention divided by eligible cases, and report overall coverage and repeat-contact rate separately. Example: 500K cases × 70% = 350K automated resolutions and 150K remaining cases requiring other handling, not necessarily all human tickets. At 10 minutes per human case and 6 productive hours/agent/day, if all 150K require human handling, about 4,167 agent-days/day are needed before staffing overhead.

Golden scenarios: valid/invalid refund, wrong customer order, stale policy, missing evidence, captured payment with pending order, duplicate refund, timeout after external success, crash recovery, malicious retrieved instruction, explicit human request, exhausted budget. Zero tolerance for unauthorized actions, cross-customer disclosure, duplicate logical refunds and false claims of completed actions. Measure actual business state, not just answer wording.

## 13. Technology and trade-offs
Spring Boot/FastAPI for APIs; PostgreSQL for case state and ledger; Redis for caching/rate limits; Kafka for events; OpenSearch for hybrid retrieval; LangGraph for bounded durable orchestration; enterprise LLM gateway for model access; CRM adapter for human support; OpenTelemetry for traces; Kubernetes for deployment. Prefer deterministic workflows for known business actions, agents for uncertain investigation, authoritative APIs for live facts, asynchronous human approval, and correctness over availability for money movement. No need for a separate autonomous agent for each business tool.

## 14. Interview questions
1. Why not use agents for every query? Known workflows are cheaper, faster and more predictable.
2. Corrective versus Agentic RAG? Corrective repairs retrieval; agentic dynamically chooses evidence and tools.
3. How prevent unauthorized refunds? Independent policy enforcement, ownership checks, approval and authoritative business API validation.
4. How prevent duplicate refunds? Stable operation ID, durable ledger, idempotent business API and reconciliation.
5. What if a refund times out? Mark unknown and query authoritative status; never assume failure.
6. How handle human escalation? Durable ticket, verified handoff context and explicit ownership transfer.
7. Why not vector search for order status? Live transactional facts require authoritative APIs.
8. How scale agentic workloads? Bound steps, model calls and tool concurrency; scale workers independently and use gateway admission.
9. How measure success? Verified resolution, repeat contact, satisfaction, compliance and cost per resolved case.
10. How handle policy changes mid-workflow? Version evidence and approvals; revalidate current applicable policy before side effects.

**Principal Engineer takeaway:** Customer support AI is a governed business workflow platform with probabilistic understanding and investigation. The model proposes; authoritative services validate, execute and confirm.
