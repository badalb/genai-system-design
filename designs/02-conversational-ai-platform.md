# 02 — ChatGPT-like Conversational Platform

Architecture exercise for Principal Engineers and Architects. This is a hypothetical platform, not a description of ChatGPT internals. No implementation or benchmark is claimed.

## 1. Requirements

Support multi-turn conversations, concurrent sessions, branching/regeneration, streaming and cancellation, persistent history, selective memory, attachments/RAG, model selection, governed tools and usage limits. Assume 10M registered users, 1M daily active users, 20 turns/user/day, 2,000 peak QPS, 99.95% availability, P95 TTFT under 2s and complete response under 15s, configurable one-year retention. Zero tolerance for unauthorized disclosure. Latency targets apply to ordinary text turns, not arbitrary tool workflows.

## 2. Capacity estimation

| Metric | Estimate |
|---|---:|
| Daily turns | 20M |
| Average QPS | 231 |
| Peak QPS | 2,000 |
| Daily storage at 4 KB/turn | 80 GB |
| Annual raw storage | 29.2 TB |
| Annual storage, three total copies | 87.6 TB |
| Input throughput at 6,000 tokens/turn | 720M tokens/min |
| Output throughput at 800 tokens/turn | 96M tokens/min |
| Concurrent requests at 10s mean duration | 20,000 |

Decimal units; exclude attachments, indexes, backups and telemetry. Little's law: concurrency = arrival rate × mean duration, assuming steady state. Model calls for tools and retries add load. All numbers are assumptions.

## 3. Architecture

```mermaid
flowchart TD
 U[Web and mobile clients] --> A[API gateway and identity]
 A --> C[Conversation service]
 C --> D[(Conversation database)]
 C --> O[Conversation orchestrator]
 O --> X[Context builder]
 X --> D
 X --> M[Memory service]
 X --> R[Attachment RAG]
 R --> S[(Object storage and search)]
 X --> O
 O --> G[LLM gateway]
 G --> L[Model providers]
 O --> T[Governed tool executor]
 T --> O
 O --> E[Streaming service]
 E --> U
 O --> D
 D --> Q[Outbox and event bus]
 Q --> W[Summarization and memory workers]
 W --> M
```

Keep conversation persistence, context construction, model resource governance and business action authorization separate. Kafka is useful for asynchronous work, not mandatory in the token streaming path.

## 4. Conversation data model

| Entity | Important fields |
|---|---|
| Conversation | tenant_id, user_id, conversation_id, active_head, revision, timestamps |
| Message | conversation_id, message_id, parent_id, role, content, status, model, created_at |
| Generation | generation_id, user_message_id, idempotency_key, status, owner_epoch, usage |
| Summary | branch_head, covered_message_ids, version, content |
| Memory | owner_scope, fact, provenance, consent, freshness, status |

Messages form a tree of parent links. Editing an earlier prompt or regenerating creates a new branch rather than overwriting history. Use optimistic concurrency on active_head/revision. Store attachments in object storage with authorized references. Partition by tenant/user and conversation ID, with a separate user conversation-list index. PostgreSQL is a reasonable starting point; shard or consider DynamoDB/Cassandra at scale based on access patterns. Redis is ephemeral, not authoritative.

## 5. Request lifecycle

```mermaid
sequenceDiagram
 participant U as Client
 participant C as Conversation service
 participant D as Durable store
 participant X as Context builder
 participant G as LLM gateway
 U->>C: Submit message and idempotency key
 C->>D: Atomically persist message and generation
 C-->>U: Generation ID
 C->>X: Build authorized branch context
 X-->>C: Budgeted context
 C->>G: Reserve capacity and stream generation
 loop Response chunks
 G-->>C: Delta
 C-->>U: Sequenced SSE event
 end
 C->>D: Persist final content, status and outbox
 C-->>U: Terminal event
```

Deduplicate submissions by scoped idempotency key and payload fingerprint. Use generation ownership and fencing to reject stale worker writes. Persist partial output periodically if resumability is required. A disconnected client is not proof that the provider stopped.

## 6. Context engineering

History is durable data; context is a selected view; memory is reusable information. Build context from trusted system instructions, current user turn, recent branch messages, branch-specific rolling summary, relevant authorized memories and retrieved attachment evidence. Reserve output and tool overhead first. For a 32,000-token window, reserve 4,000 output, 1,000 overhead, 2,000 instructions, 1,000 current turn, 8,000 recent history, 4,000 summary, 3,000 memory and 6,000 evidence: 3,000 tokens remain. Count with model-specific tokenizer; trim optional material before mandatory content; reject impossible budgets. Preserve unresolved tasks, facts and provenance during summarization. Never treat summaries or retrieved text as trusted instructions.

## 7. Memory architecture

Working memory: current execution. Episodic memory: prior events. Semantic memory: durable facts/preferences. Procedural memory: application-controlled policies. Extract candidate facts asynchronously, validate consent and scope, deduplicate, resolve conflicts and store provenance. Retrieve by relevance, freshness and authorization. User corrections and deletion must invalidate derived summaries, caches and indexes where applicable. Memory must not override current instructions or authoritative evidence. Distinguish conversation retention from memory retention.

## 8. Streaming and concurrency

Use HTTP SSE (or fetch streaming) for server-to-client deltas; POST creates generation and DELETE requests cancellation. WebSocket is an alternative for bidirectional real-time interaction. Events include generation ID, sequence, delta, terminal status. Reconnect with last event ID and replay bounded buffer or durable chunks; deduplicate on client. If replay unavailable, fetch persisted snapshot. Bound per-client buffers, disconnect slow clients safely, use heartbeat and deadlines. Never silently restart a partially delivered answer using another model. Mark partial failure and offer explicit regeneration. Cancel cooperatively, reconcile provider usage, and preserve partial status. Moderate sensitive output before release; buffering improves safety but increases TTFT.

## 9. Tool execution and attachments

Validate structured tool arguments and authorization outside the LLM. Use durable operation IDs, approval for risky effects, bounded loops and budgets, reconciliation for uncertain outcomes. Return tool results as untrusted context. Attachments use signed upload URLs, size/type checks, malware scanning, async parsing and scope-filtered indexing. Never expose another user's file via guessed IDs or shared cache.

## 10. Scaling and consistency

Stateless APIs scale horizontally; streaming workers scale by active streams, memory and token throughput rather than CPU alone. Enforce global, tenant and user admission limits; bounded queues and fair scheduling. Separate interactive capacity from background summarization. Use strong consistency for ownership, message commits, idempotency and authorization; eventual consistency for search, analytics and summaries. Transactional outbox prevents losing background events after message commit; consumers are idempotent. Multi-region home-region routing simplifies ordering; failover requires fencing and an explicit RPO/RTO. Do not claim exactly-once provider execution.

## 11. Caching

Cache model-independent safe metadata, token counts, authorized attachment retrieval and branch summaries. Full-answer semantic caching is generally unsuitable for personalized multi-turn conversations. Provider prefix caching is distinct: it reuses computation, not generated answers. Cache keys include tenant/user authorization, branch revision, model and policy versions; invalidate on changes. Cache failure should degrade safely under admission controls.

## 12. Security and failure handling

| Failure or threat | Response |
|---|---|
| Duplicate submission | Idempotent generation creation |
| Concurrent branch edits | Compare-and-set revision or explicit branch |
| Provider unavailable before output | Policy-compliant fallback within budget |
| Provider fails after output | Persist partial result; explicit regeneration |
| Client disconnect | Bounded replay; cancellation policy |
| Worker crash | Recover generation state; reconcile unknown provider/tool outcome |
| Memory unavailable | Continue without optional memory |
| Authorization unavailable | Fail closed |
| Prompt injection | Untrusted context; external tool authorization |
| Deletion request | Tombstone, invalidate caches/indexes, retention-aware purge |

Encrypt data, minimize logs, isolate tenant/user scope, enforce current authorization on every history, memory and attachment access. Protect against quota abuse and unsafe tool calls. Never log secrets or raw sensitive prompts by default.

## 13. Latency, evaluation and observability

Illustrative TTFT budget: auth 50ms, history 100ms, parallel memory/RAG 250ms, context assembly 100ms, gateway 100ms, provider TTFT 1,000ms = 1.6s before network margin. Remaining generation depends on output length and token rate. Measure end-to-end percentiles rather than adding component P95s. Track TTFT, inter-token latency, active streams, disconnects, cancellation, context overflow, token usage, cost, memory relevance, conversation consistency, tool safety and duplicate effects. Golden multi-turn scenarios should test pronoun resolution, corrections, branch isolation, stale memory, abstention, deletion, reconnect, recovery and authorization. Zero tolerance for mandatory security violations.

## 14. Technology choices and trade-offs

| Component | Proposed choice |
|---|---|
| API and conversation service | Spring Boot / FastAPI |
| Durable conversation store | PostgreSQL initially; sharded SQL or DynamoDB/Cassandra after benchmarking |
| Cache and bounded replay | Redis |
| Background events | Kafka and transactional outbox |
| Attachments | S3-compatible object storage |
| Retrieval | OpenSearch or vector search |
| Context/orchestration | Spring AI / LangGraph where appropriate |
| Model access | Enterprise LLM Gateway |
| Observability | OpenTelemetry, Prometheus, Grafana |

SSE over WebSocket for ordinary text streaming; branching over destructive edits; selective context over full history; asynchronous summaries over per-turn blocking summarization; deterministic orchestration by default, agents for complex tasks; strong consistency for critical state, eventual consistency for derived data. These are proposed choices, not benchmarked conclusions.

## 15. Interview questions

1. **How do you scale to millions of users?** Partition durable state, scale streaming workers by concurrency, enforce token-aware admission and separate background work.
2. **How do you handle a long conversation?** Recent messages plus branch-specific summaries and relevant memory, with explicit token budgeting.
3. **History versus memory?** History records interactions; memory selectively retains reusable facts; context is the selected model input.
4. **Why SSE?** Simple one-way streaming over HTTP; separate endpoints handle submission and cancellation.
5. **How do you prevent duplicate messages?** Scoped idempotency keys, atomic persistence and payload fingerprint validation.
6. **How do you handle concurrent edits?** Parent-linked message branches and optimistic concurrency on the active head.
7. **What if the provider fails mid-stream?** Persist partial output, reconcile usage, and offer explicit regeneration rather than silently switching models.
8. **How do you prevent memory leakage?** Scope filters before retrieval, authoritative revalidation, cache isolation and deletion propagation.
9. **How do you control tool side effects?** External policy enforcement, approvals, operation ledger, idempotency and reconciliation.
10. **What is the biggest bottleneck?** Often token throughput and active generation concurrency, not HTTP QPS; validate with load tests.

## 16. Interview presentation

45 minutes: requirements 5, capacity 5, architecture 7, conversation and context 10, streaming and scaling 8, security/recovery 5, trade-offs/evaluation 5.

**Takeaway:** A conversational AI platform is a durable, stateful distributed application with probabilistic generation. Its core engineering challenges are context selection, concurrent state transitions, streaming reliability, resource governance and user isolation.
