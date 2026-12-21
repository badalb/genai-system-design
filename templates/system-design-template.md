# System Design NN — Title

## 1. Problem statement
Business objective, users, use cases and scope exclusions.

## 2. Requirements
### Functional requirements
### Non-functional requirements
Specify scale, latency, availability, freshness, security and quality targets. Label assumptions.

## 3. Capacity estimation
Estimate daily and peak traffic, storage, token throughput, concurrency, bandwidth and growth. Show formulas, units and assumptions; distinguish estimates from benchmarks.

## 4. High-level architecture
```mermaid
flowchart LR
    A[Client] --> B[API Gateway]
    B --> C[Application Service]
    C --> D[(Storage)]
```
Explain component responsibilities and trust boundaries.

## 5. APIs and data model
Contracts, identifiers, ownership, versioning and idempotency.

## 6. Detailed data and request flows
```mermaid
sequenceDiagram
    participant U as User
    participant S as Service
    participant D as Storage
    U->>S: Request
    S->>D: Read authorized data
    D-->>S: Result
    S-->>U: Response
```

## 7. Component deep dives
Algorithms, alternatives and technology selection.

## 8. Scalability and consistency
Partitioning, replication, concurrency, caching, backpressure and migration.

## 9. Security and governance
Identity, authorization, isolation, untrusted content, data retention and audit.

## 10. Reliability and failure handling
Timeouts, retries, fallback, recovery, degraded modes and failure boundaries.

## 11. Evaluation and observability
SLIs, SLOs, golden datasets, quality metrics, cost and regression gates.

## 12. Technology stack and trade-offs
| Decision | Selected approach | Alternatives and rationale |
|---|---|---|

## 13. Interview questions and answers
Include questions about bottlenecks, correctness, scaling and trade-offs.

## 14. Interview presentation plan
Allocate time for requirements, estimates, architecture, deep dives and trade-offs.

## 15. Key takeaways and limitations
Summarize the design and identify assumptions requiring validation.
