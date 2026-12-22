# 06 — Enterprise Incident RCA Assistant

Principal Engineer / Architect reference. Extend the synthetic GraphRAG capstone into a near-real-time enterprise investigation platform. No implementation or measured benchmarks are claimed.

## 1. Requirements

Ingest metrics, logs, traces, deployment and configuration events; detect anomalies; correlate alerts; maintain temporal service topology; retrieve historical incidents and runbooks; rank evidence; generate and validate hypotheses; estimate blast radius; recommend governed remediation. Preserve evidence provenance, tenant isolation, audit and feedback.

Illustrative targets: 10,000 services, 100,000 instances, 1M events/s average and 3M peak, 20,000 deployments/day, 100,000 alerts/day, 10,000 investigations/day, 20 peak investigation QPS, telemetry freshness <30s, initial response <10s, deep investigation <60s, 99.95% investigation availability. No unauthorized remediation.

## 2. Capacity estimation

| Metric | Estimate |
|---|---:|
| Events/day | 86.4B |
| Average bandwidth at 500 bytes/event | 500 MB/s |
| Peak bandwidth | 1.5 GB/s |
| Raw telemetry/day | 43.2 TB |
| 30-day raw telemetry | 1.296 PB |
| Annual raw telemetry | 15.768 PB |
| Seven-day Kafka retention, three total copies | 907.2 TB |
| Model calls/day at six per investigation | 60,000 |
| Input tokens/day at 8K/call | 480M |
| Output tokens/day at 1K/call | 60M |
| Peak model calls/s at steady state | 120 |
| Concurrent investigations at 30s mean | 600 |

Decimal uncompressed estimates exclude overhead, indexes, backups and headroom. At a benchmarked 10 MB/s per partition, 150 partitions cover peak ingestion; 195 with 30% headroom. Start planning around 200, subject to topic distribution, skew, broker and consumer benchmarks. Peak assumptions are not derived from average traffic.

## 3. Architecture

```mermaid
flowchart TD
  A[Metrics logs traces changes] --> B[OpenTelemetry collectors and Kafka]
  B --> C[Spark Structured Streaming]
  C --> D[ClickHouse and metrics store]
  C --> E[Temporal service graph]
  C --> F[OpenSearch]
  C --> G[Object storage]
  H[Engineer or incident event] --> I[Investigation orchestrator]
  I --> D
  I --> E
  I --> F
  I --> J[Evidence ranking and context builder]
  J --> K[LLM gateway]
  K --> L[RCA validator]
  L --> M[Report and diagnostic recommendations]
  L -->|Missing evidence| I
  M --> N[Policy approval and controlled remediation]
```

Separate telemetry, intelligence and action planes. LLM outages must not stop ingestion or conventional alerting.

## 4. Telemetry ingestion and processing

Kafka topics: telemetry.metrics, telemetry.logs, telemetry.traces, deployment.events, configuration.changes, anomaly.events, incident.events, rca.investigations, remediation.events. Partition high-volume telemetry by tenant/service/instance; service-level keys for change events. Ordering is partition-local, not cross-topic. Use event time, identifiers, schema versions and deduplication.

Spark Structured Streaming normalizes, enriches, aggregates and detects anomalies. Aggregate request counts, errors, latency quantiles, pool utilization, retry rates and Kafka lag. Use event-time windows, watermarks, checkpoints and late-event reconciliation. Sink writes must be idempotent or transactional; checkpointing alone does not guarantee exactly-once across all sinks. Preserve raw evidence references. Do not turn every telemetry event into a graph node or model token.

```json
{"evidence_id":"EVD-1001","service_id":"SVC-CUSTOMER","window_start":"2026-12-22T10:30:00Z","window_end":"2026-12-22T10:31:00Z","metric":"connection_pool_utilization","observed_value":1.0,"baseline_value":0.45,"anomaly_type":"POOL_SATURATION","source":"metrics"}
```

## 5. Storage

Kafka for transport/replay; ClickHouse for operational analytics; Prometheus/Mimir for metrics; OpenSearch for logs and hybrid retrieval; Neo4j for topology and incident relationships; PostgreSQL for investigation/approval/operation state; Redis for caches; S3/Parquet/Iceberg for historical data. Hot 7 days, warm 30–90 days, cold up to one year are illustrative tiers. Sample and aggregate responsibly, preserving important incident evidence and coverage metadata.

## 6. Temporal dependency graph

Nodes: Service, Instance, Database, Topic, Deployment, ConfigurationChange, Incident, Anomaly, Runbook. Edges: CALLS, USES, PRODUCES_TO, CONSUMES_FROM, DEPLOYED_TO, AFFECTS, OBSERVED_ON, PRECEDES, MITIGATED_BY. Discover through traces, service mesh, Kubernetes, configuration, Kafka metadata and service catalog. Track provenance, confidence, valid_from, valid_to and last_observed. Unknown topology is not proof of no dependency. 10K services × 15 outgoing edges = 150K logical edges before history and other entities.

```mermaid
flowchart TD
  A[Payment API] --> B[Payment Service]
  B --> C[Customer Service]
  B --> D[Fraud Service]
  C --> E[Customer Database]
  D --> F[Fraud Database]
  G[Pool saturation anomaly] --> E
  H[Customer deployment] --> C
```

Illustrative Cypher (add authorization to every traversed entity in production):

```cypher
MATCH p = (s:Service {id: $service_id})-[:CALLS|USES*1..3]->(dependency)
WHERE all(r IN relationships(p) WHERE r.valid_from <= $incident_time
 AND (r.valid_to IS NULL OR r.valid_to > $incident_time))
RETURN p LIMIT 100
```

Limit depth, fan-out, runtime and intermediate expansion; LIMIT alone is not a complete resource bound. Store detailed telemetry outside the graph.

## 7. Incident correlation

Synthetic capstone timeline: DEP-002 Payment deployment 08:30Z; DEP-001 Customer deployment 10:00Z; INC-101 pool exhaustion 10:30Z; INC-102 payment timeout 10:42Z. Correlate temporal proximity, topology, metric changes, deployments, historical patterns and request traces. Group alerts without losing individual identities; support split/merge and late evidence. Correlation does not establish causality.

## 8. Hybrid retrieval and evidence ranking

Use semantic search for runbooks/history, BM25 for identifiers/error codes, graph traversal for explicit relationships, and structured telemetry queries for current facts. Apply tenant/ACL filters before retrieval and revalidate before context construction. Semantic similarity may miss Customer Database exhaustion when the query mentions Payment timeout. Graph traversal can discover that dependency but is limited by topology completeness.

Illustrative deterministic ranking: S = 0.30T + 0.30G + 0.25M + 0.15R, with normalized temporal relevance, graph relevance, metric correlation and source reliability. For 0.9, 0.9, 0.8, 0.95 the score is 0.8825. This is relevance, not causal probability. Calibrate weights on historical incidents, preserve contradictory evidence, deduplicate correlated observations, and avoid treating missing telemetry as healthy. Context includes incident, topology, evidence, timeline, changes, historical cases, contradictions and runbooks; budget tokens and retain evidence IDs.

## 9. Hypotheses and validation

INC-102 example: H1 Customer Service pool exhaustion (MEDIUM), supported by INC-101, DEP-001 and service dependency; missing request-level traces linking timeouts to connection waits. H2 Payment retry amplification (MEDIUM), historical INC-112 pattern; missing current retry measurements. Both may coexist. Distinguish trigger, underlying cause, contributing factor, symptom and mitigation.

Validate citation existence, scope, temporal consistency, semantic support, contradictions and confidence. Deterministic checks verify IDs and authorization; semantic entailment may need evaluators or human review. LOW = weak association; MEDIUM = corroborated timing/topology; HIGH = mechanism-specific evidence and alternatives evaluated; CONFIRMED = authoritative verification. Rollback recovery is evidence, not automatic causal proof. Abstain when evidence is insufficient.

## 10. Investigation flow

```mermaid
sequenceDiagram
  participant E as Engineer
  participant O as Orchestrator
  participant G as Graph
  participant T as Telemetry
  participant R as Ranker
  participant L as LLM Gateway
  participant V as Validator
  E->>O: Investigate incident
  par Topology
    O->>G: Authorized temporal traversal
    G-->>O: Dependencies
  and Operational evidence
    O->>T: Metrics logs traces changes
    T-->>O: Observations
  end
  O->>R: Rank and deduplicate
  R-->>O: Evidence and contradictions
  O->>L: Structured context
  L-->>O: Hypotheses
  O->>V: Validate
  V-->>O: Report or missing evidence
  O-->>E: Hypotheses and next steps
```

Bound agentic diagnostic loops by model/tool calls, tokens, deadlines and cost. Stop on no progress. Reverse graph traversal estimates potential blast radius; confirm actual impact using telemetry and account for fallbacks/caches.

## 11. Remediation

```mermaid
flowchart TD
  A[Validated hypothesis] --> B[Proposed action]
  B --> C{Policy and risk}
  C -->|Denied| D[Reject]
  C -->|Approval needed| E[Human approval]
  E -->|Approved| F[Revalidate target and policy]
  E -->|Rejected| D
  F --> G[Controlled executor]
  G --> H[Verify operational outcome]
  H --> I[Update incident record]
```

Read-only investigation by default. Production restart, scale, rollback and configuration changes require scoped authorization and applicable approval. Bind approval to action fingerprint, target, version and expiry. Use durable operation IDs, idempotency, fencing and reconciliation. Verify post-action health; mitigation is not proof of cause. Never assume raising a connection pool is safe without database capacity checks.

## 12. Scaling and consistency

Scale Kafka by throughput/lag, Spark by state and event rate, ClickHouse by inserts/query latency, OpenSearch by indexing/search, Neo4j by bounded traversal load, orchestrators by active tasks, gateway by tokens. Partition by tenant/domain where useful. Strong consistency for incident ownership, execution state, approvals and operation ledger; versioned eventual consistency for topology, aggregates and search. Record evidence versions, graph snapshot and telemetry cutoff. Use durable checkpoints and idempotent sinks; do not assume cross-store atomicity. Replay and reconcile incomplete projections.

## 13. Security and failure handling

Tenant-scoped queries and graph traversal, workload identity, least privilege, redaction of secrets/PII, untrusted logs/runbooks, restricted tools and audited production changes. Authorization unavailable: fail closed. Kafka lag: expose freshness and replay. Graph unavailable: authorized telemetry and historical retrieval with topology limitation. Missing traces: lower confidence, never infer healthy. LLM unavailable: deterministic evidence report. Late evidence: version and reopen report. Unknown remediation outcome: reconcile before retry. Store outage: do not fabricate evidence. Bound expensive queries to protect production systems.

## 14. Evaluation and observability

Measure ingestion lag, completeness, deduplication, alert grouping precision/recall, retrieval Recall@K, graph path relevance, citation validity/support, hypothesis top-K recall against reviewed postmortems, confidence calibration, abstention, time to useful diagnosis, MTTR and cost. Track unauthorized actions as zero-tolerance invariants. Historical replay must use only evidence available at the investigation cutoff; hold out later postmortems to avoid leakage. Evaluate missing telemetry, independent concurrent incidents, contradictory evidence, stale topology, injection and unknown action outcomes. Compare deterministic baseline, hybrid RAG and GraphRAG with identical evidence availability. MTTR improvements require controlled measurement, not attribution from correlation alone.

## 15. Stack and trade-offs

OpenTelemetry, Kafka, Spark Structured Streaming, ClickHouse, Prometheus/Mimir, OpenSearch, Neo4j, PostgreSQL, Redis, S3/Iceberg, Spring Boot/FastAPI, Spring AI/LangChain, LangGraph, enterprise LLM gateway, Kubernetes. Prefer aggregated evidence over raw telemetry in graph/model; hybrid retrieval over vector-only; temporal topology over current-only; deterministic ranking plus bounded model synthesis; read-only investigation by default; authorization and correctness over unsafe availability. Choose storage systems based on actual workload benchmarks and operational cost.

## 16. Interview questions

1. Why not send raw logs to the LLM? Volume, cost, noise and security; aggregate and retrieve evidence.
2. Why GraphRAG? Explicit dependency paths reveal evidence that semantic similarity may miss.
3. How handle stale topology? Temporal versioning, provenance, freshness and reconciliation.
4. How distinguish correlation and cause? Mechanism-specific evidence, alternatives, controlled verification and uncertainty.
5. Why ClickHouse plus Neo4j? High-volume analytics versus compact relationship traversal.
6. How handle late events? Event-time windows, watermarks and reconciliation with report revisions.
7. How rank evidence? Explainable normalized signals, calibration and contradictory evidence retention.
8. How prevent unsafe remediation? Independent policy, approval, revalidation, idempotency and outcome verification.
9. How evaluate RCA? Historical replay without future leakage, reviewed causes, evidence support and calibrated confidence.
10. What if LLM fails? Continue conventional detection and provide deterministic evidence reports.

## 17. Interview presentation and takeaway

45-minute allocation: requirements 5, capacity 5, architecture 7, ingestion and storage 8, temporal graph and evidence 8, validation/security 7, evaluation/trade-offs 5. The core platform is a distributed operational intelligence system augmented by probabilistic hypothesis generation. All numerical targets and weights are illustrative; no implementation or load testing is part of this chapter.
