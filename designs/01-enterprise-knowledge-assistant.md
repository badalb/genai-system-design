# System Design 01 — Enterprise Knowledge Assistant

**Level:** Intermediate–advanced | **Audience:** Principal Engineer / Architect | **Study time:** 60–75 minutes

## 1. Problem statement
Design a production-scale knowledge assistant that answers employee questions across millions of internal documents with grounded responses, citations and current access permissions. Sources include Confluence, SharePoint, PDFs, wikis, Git repositories and incident systems. Example questions: How do we troubleshoot Kafka consumer lag? What is the Payment Service disaster recovery procedure? What is the current deployment approval policy?

## 2. Requirements

| Functional requirement | Description |
|---|---|
| Ingestion | Multiple sources; incremental updates and deletions |
| Retrieval | Semantic and keyword search; optional graph traversal |
| Generation | Grounded answers, citations and abstention |
| Authorization | Document-level permissions and tenant isolation |
| Conversation | Contextual follow-ups with bounded history |
| Feedback | Collect feedback and evaluate quality |

| Non-functional requirement | Illustrative target |
|---|---:|
| Registered users | 100,000 |
| Daily active users | 20,000 |
| Documents | 10 million |
| Peak query throughput | 500 QPS |
| Availability | 99.9% |
| P95 time to first token | <2 seconds |
| P95 complete response | <8 seconds |
| Document freshness | Within 15 minutes |
| Unauthorized disclosure | Zero tolerance |

Security and groundedness take precedence over answer coverage. Permission revocation has a separate, stricter requirement than content freshness.

## 3. Capacity estimation

Assume 50 KB per document, 20 chunks per document, 1,536-dimensional float32 embeddings, 500 tokens per chunk and decimal storage units.

| Resource | Calculation | Estimate |
|---|---|---:|
| Raw documents | 10M × 50 KB | 500 GB |
| Chunks | 10M × 20 | 200M |
| Bytes per vector | 1,536 × 4 | 6,144 B |
| Raw vectors | 200M × 6,144 | 1.23 TB |
| Two total vector copies | 1.23 TB × 2 | 2.46 TB |
| Initial embedding tokens | 200M × 500 | 100B |

Two replicas **in addition to** the primary would mean three copies, or 3.69 TB. Index structures, metadata, text, backups and database overhead are additional. Float16 halves raw vector bytes; int8 quarters them, subject to recall evaluation.

Daily queries = 20,000 × 20 = 400,000; average = 4.63 QPS over 24 hours. The 500 QPS peak is a conservative assumed burst target, not derived from the average.

At 500 QPS with 4,000 input and 500 output tokens per request:

- Input: 2M tokens/s; output: 250,000 tokens/s; combined: 135M tokens/min.
- At a mean response time of 5 seconds, Little's Law gives approximately 2,500 concurrent requests under sustained load.
- At 400,000 daily requests, generation consumes approximately 1.8B tokens/day before caching and auxiliary calls.

Provider token quotas and generation capacity may dominate scalability. Benchmark and negotiate capacity; use admission control and routing.

## 4. High-level architecture

```mermaid
flowchart TD
    subgraph Write[Asynchronous write path]
      A[Enterprise sources] --> B[Connectors]
      B --> C[Kafka]
      C --> D[Parse and deduplicate]
      D --> E[Structure-aware chunking]
      E --> F[Embedding workers]
      F --> G[(Hybrid search index)]
      E --> G
      D --> O[(Object storage)]
      B --> M[(Metadata and ACL store)]
    end
    subgraph Read[Online read path]
      U[Employee] --> API[API gateway and identity]
      API --> Q[Query understanding]
      Q --> R[Authorized hybrid retrieval]
      G --> R
      M --> R
      R --> RR[Reranking]
      RR --> CB[Context builder and ACL revalidation]
      M --> CB
      CB --> L[LLM gateway]
      L --> V[Answer and citation validation]
      V --> OUT[Response or abstention]
    end
```

Security, observability and evaluation are cross-cutting. Separate read/write paths for independent scaling and failure isolation.

## 5. Ingestion and data model

```json
{
  "event_id": "EVT-1001",
  "document_id": "DOC-123",
  "tenant_id": "enterprise-a",
  "source": "confluence",
  "operation": "UPSERT",
  "document_version": 7,
  "content_hash": "sha256:...",
  "acl_version": 3
}
```

Store stable document/chunk IDs, source URI, section, version, content hash, tenant, ACL reference, embedding version and provenance. A query API accepts a question and optional conversation ID; identity and scope come from trusted authentication, not client-supplied tenant fields.

| Problem | Design |
|---|---|
| Duplicate events | Idempotent writes with stable IDs |
| Out-of-order updates | Conditional writes using monotonic versions |
| Bursts | Kafka buffering and backpressure |
| Embedding throttling | Bounded asynchronous batches and quotas |
| Parse failures | Bounded retries and dead-letter queue |
| Deletions | Tombstones, immediate serving exclusion, asynchronous cleanup |
| ACL changes | High-priority synchronization and authoritative checks |
| Model migration | Versioned parallel indexes, dual updates, evaluated cutover and rollback |

Use durable processing status and reconciliation across indexes. Do not expose incomplete or incompatible document versions. Kafka delivery alone does not guarantee exactly-once external indexing effects.

### Initial embedding throughput

| Sustained tokens/min | Theoretical duration |
|---:|---:|
| 1M | 69.44 days |
| 5M | 13.89 days |
| 10M | 6.94 days |
| 50M | 1.39 days |

Excludes parsing, retries, throttling and indexing overhead. Reserve separate capacity for bulk backfill and incremental updates. Spark is suitable for initial bulk transformation and offline evaluation; Kafka consumers for incremental updates; dedicated asynchronous workers for embedding calls. Spark is not required on the online serving path.

## 6. Chunking

| Strategy | Advantage | Limitation |
|---|---|---|
| Fixed size | Predictable | Splits related content |
| Sliding window | Preserves boundaries | Duplicates text and vectors |
| Structure-aware | Preserves sections | Parsing complexity |
| Semantic | Groups concepts | Processing cost |
| Parent-child | Precise search, broader context | Extra lookups and storage |

Choose structure-aware chunks, initially 300–600 tokens, with parent-child retrieval where useful. Tune using retrieval evaluation. Parent sections must also be authorized; do not expand a child into unauthorized content.

## 7. Hybrid retrieval and reranking

```mermaid
flowchart TD
    Q[Authorized query] --> V[Vector search top 50]
    Q --> K[BM25 keyword search top 50]
    V --> F[Rank fusion and deduplication]
    K --> F
    F --> R[Rerank candidates]
    R --> A[Revalidate ACL and freshness]
    A --> C[Select 5 to 10 chunks within token budget]
```

Semantic search helps conceptual questions; keyword search handles exact identifiers such as INC-102 and HikariCP connectionTimeout. Graph traversal helps explicit dependency and multi-hop queries. Apply ACL filters in both search branches.

Reciprocal Rank Fusion (RRF): `score(d) = sum(1 / (k + rank_i(d)))`, with k initially 60. A document ranked second and fifth scores `1/62 + 1/65 = 0.03151`. Missing ranks contribute zero. RRF avoids directly comparing incompatible BM25 and vector similarity scores.

Retrieval optimizes recall over a large corpus; reranking optimizes precision over a small candidate set. Use bounded cross-encoder reranking where latency permits. Deduplicate overlapping chunks, preserve provenance, and select evidence within the context budget.

## 8. Search infrastructure and scaling

| Technology | Strength | Consideration |
|---|---|---|
| OpenSearch / Elasticsearch | Unified keyword and vector search | Memory and operational cost |
| Qdrant | Vector search and filtering | Evaluate lexical/hybrid requirements |
| Milvus | Distributed vector search | Operational complexity |
| pgvector | PostgreSQL integration | Benchmark large-scale workload |
| Pinecone | Managed infrastructure | Cost and dependency |
| Neo4j | Relationship traversal | Not default general document search |

| Algorithm | Trade-off |
|---|---|
| Flat | Exact but expensive |
| HNSW | Fast high-recall ANN, memory overhead |
| IVF | Partition-based approximate search |
| IVF-PQ | Compression versus recall |

Initial choice: OpenSearch with hybrid retrieval and ANN, subject to benchmarking at 200M chunks. No node count is asserted without measured index memory, shard throughput, filtering selectivity and latency.

```mermaid
flowchart TD
    C[Search coordinator] --> S1[Shard 1 primary]
    C --> S2[Shard 2 primary]
    C --> S3[Shard 3 primary]
    S1 -. replication .-> R1[Replica 1]
    S2 -. replication .-> R2[Replica 2]
    S3 -. replication .-> R3[Replica 3]
```

Partition by tenant or domain where practical; split large tenants and share smaller partitions with strict filters. Search eligible shards in parallel and merge globally. Balance fan-out, shard size, isolation, hot tenants, memory and availability. Replicas serve reads and provide resilience; avoid querying both copies unnecessarily.

## 9. Security and request flow

```mermaid
sequenceDiagram
    participant U as Employee
    participant A as API and identity
    participant S as Search
    participant P as Permission service
    participant L as LLM gateway
    U->>A: Question and session
    A->>P: Resolve trusted identity and permissions
    A->>S: Authorized hybrid query
    S-->>A: Ranked candidates
    A->>P: Revalidate candidate permissions
    P-->>A: Authorized evidence
    A->>L: Bounded authorized context
    L-->>A: Answer and citations
    A->>A: Validate output and citations
    A-->>U: Response or abstention
```

| Threat | Mitigation |
|---|---|
| Cross-tenant access | Trusted tenant scope and retrieval filters |
| Unauthorized documents | Document ACL checks before model exposure |
| Stale permissions | Current authoritative checks; fail closed |
| Indirect prompt injection | Treat documents as untrusted data; no instruction authority |
| PII leakage | Classification, masking, output controls |
| Cache leakage | Scope-aware keys and current authorization checks |
| Conversation leakage | Session ownership and isolation |
| Malicious ingestion | Authorized sources, provenance and validation |

Permission revocation must not wait for the ordinary indexing SLA. Revalidate cached results and parent chunks. Define the revocation race policy explicitly; strict guarantees require coordinated authorization and serving semantics, not merely periodic checks. Never rely on the LLM to hide unauthorized input.

## 10. Caching

Cache query embeddings, retrieval IDs, reranking scores, document chunks, exact answers and selectively semantic answers. Keys include tenant, authorization scope, query/conversation fingerprint, knowledge version, embedding version, prompt version, model version and relevant generation settings. Revalidate freshness and permissions on hits. Bypass semantic answer caching for sensitive, personalized, ambiguous or time-dependent queries.

At 500 QPS and 30% valid answer-cache hits: 350 generation calls/s, 150 avoided calls/s, 84M input tokens/min and 10.5M output tokens/min. Assumes one generation call per miss, excludes auxiliary calls. Use stampede protection, bounded TTLs and admission control when cache fails.

## 11. Latency budget

| Stage | Illustrative allocation |
|---|---:|
| Authentication | 50 ms |
| Query understanding | 200 ms |
| Query embedding | 100 ms |
| Hybrid retrieval | 250 ms |
| Reranking | 200 ms |
| Context construction | 50 ms |
| Model time to first token | 1,000 ms |
| Remaining generation | 5,000 ms |
| Final validation | 300 ms |
| Total | 7,150 ms |

Illustrative model-first-token path: 1,850 ms. These are allocations, not measured P95 values; component percentiles cannot simply be added. If validation requires buffering the entire response, user-visible TTFT will be longer. For streaming, use appropriate pre-exposure controls or buffer high-risk content; post-generation validation cannot retract disclosed tokens.

Optimize parallel retrieval, bounded reranking, context compression, routing and streaming. Propagate deadlines across components.

## 12. Failure handling

| Failure | Degradation |
|---|---|
| Vector or embedding unavailable | Authorized keyword search if adequate |
| Keyword unavailable | Authorized semantic search if adequate |
| Reranker unavailable | Fused rankings with quality threshold |
| Primary model unavailable | Policy-compatible fallback |
| Redis unavailable | Bypass cache with admission controls |
| Ingestion delayed | Serve still-valid indexed content; disclose staleness where relevant |
| Authorization unavailable | Fail closed |
| Insufficient evidence | Abstain |
| Conflicting evidence | Explain uncertainty or escalate |

Retries are bounded and deadline-aware. Do not retry a streamed response invisibly after content has been exposed. Security failures must never trigger insecure fallback.

## 13. Evaluation and observability

| Layer | Metrics |
|---|---|
| Ingestion | Lag, failures, throughput, freshness |
| Retrieval | Recall@K, Precision@K, MRR, NDCG |
| Generation | Correctness, groundedness, completeness |
| Citations | Validity, coverage, evidence support |
| Security | Unauthorized retrieval/disclosure, isolation tests |
| Performance | P50/P95/P99, TTFT, completion latency |
| Cost | Cost/query and cost/successful answer |
| UX | Feedback, abandonment, resolution |

Illustrative targets: Recall@10 ≥90%, groundedness ≥95%, citation validity ≥99%, correctness ≥90%, abstention correctness ≥95%, unauthorized disclosure zero. Build a versioned golden dataset with answerable, unanswerable, ambiguous, conflicting, stale and unauthorized questions. Evaluate retrieval separately from generation. Use regression gates and zero tolerance for confirmed authorization violations; missing coverage must not pass. Trace ingestion and query stages with correlation IDs, avoiding sensitive payloads.

## 14. Technology choices and trade-offs

| Component | Initial choice |
|---|---|
| API | Spring Boot / FastAPI |
| Identity | OIDC / OAuth 2.0 / SSO |
| Events | Kafka |
| Bulk processing | Spark |
| Object storage | S3 |
| Search | OpenSearch |
| Metadata and ACL | PostgreSQL plus authoritative identity/permission integration |
| Cache | Redis |
| Model access | Enterprise LLM Gateway |
| RAG orchestration | Spring AI / LangChain |
| Telemetry | OpenTelemetry, Prometheus, Grafana |
| Deployment | Kubernetes |

| Decision | Rationale |
|---|---|
| Async ingestion | Independent scaling and resilience |
| Hybrid search | Semantic and exact technical terms |
| Structure-aware chunking | Preserve document meaning |
| Unified search initially | Reduce operational complexity |
| ANN | Efficient large-scale search with recall trade-off |
| Gateway routing | Cost, quality, quotas and resilience |
| Selected context | Token efficiency and isolation |
| RAG over fine-tuning | Frequently changing knowledge |
| Deterministic RAG by default | Predictability, latency and cost |
| Authorization over availability | Prevent disclosure |

Use agentic RAG selectively for complex multi-hop investigations. Fine-tuning may improve behaviour or format but does not replace current authorized evidence retrieval.

## 15. Interview questions and answers

1. **How do you scale to 200M chunks?** Separate ingestion and serving, distributed ANN indexes, tenant-aware sharding, replicas, bounded reranking and measured capacity planning.
2. **How do you prevent unauthorized retrieval?** Trusted identity, ACL filters in both retrieval branches, authoritative revalidation before model exposure and fail-closed behaviour.
3. **How do you update documents incrementally?** Change events, content hashes, version-aware idempotent writes, tombstones and reconciliation.
4. **How do you migrate embedding models?** Build a parallel versioned index, backfill, synchronize changes, evaluate, cut over gradually and retain rollback.
5. **How do you reduce hallucinations?** Improve retrieval, constrain context, validate citations and evidence support, and abstain when necessary.
6. **Why hybrid search?** Exact identifiers and technical terms complement semantic similarity.
7. **How do you maintain index consistency?** Versioned events, durable processing status, conditional writes and reconciliation; serve only compatible current versions.
8. **What is the biggest bottleneck?** Workload dependent: embedding throughput during backfill; model token quotas and generation latency online; search memory and fan-out may also dominate.
9. **How do you reduce cost?** Valid caching, routing, deduplication, bounded context and output, and selective agentic execution.
10. **When use GraphRAG?** Explicit relationships, dependency traversal, entity correlation and multi-hop investigation.

## 16. 45-minute interview presentation

| Topic | Minutes |
|---|---:|
| Requirements | 5 |
| Capacity estimation | 5 |
| Architecture | 7 |
| Ingestion and retrieval | 10 |
| Security and scaling | 8 |
| Failure handling and evaluation | 5 |
| Trade-offs | 5 |

## 17. Quick revision and limitations

An enterprise RAG platform is a distributed ingestion and information retrieval system augmented by probabilistic generation. Focus on freshness, ACL correctness, retrieval quality, consistency, token capacity, reliability and evaluation. All figures are illustrative, not benchmarks. Actual deployment sizing, cost, retrieval recall, permission revocation semantics and provider capacity require validation. No implementation or live tests are claimed in this chapter.
