# 08 — Large-Scale Document Intelligence Platform

**Audience:** Principal Engineers / Architects  
**Study time:** 60–75 minutes  
**Scope:** Enterprise-scale document ingestion, OCR, layout understanding, structured extraction, validation, human review, search and governance.

> Core principle: document intelligence is a distributed processing platform with AI-powered extraction and deterministic validation—not a single LLM call.

## 1. Problem statement

Process millions of enterprise documents— invoices, purchase orders, statements, contracts, claims, identity documents, spreadsheets, scanned PDFs and reports—into validated, traceable structured information. Support downstream ERP/CRM integration, search, analytics and RAG.

Example invoice fields: invoice number, supplier, invoice date, currency, line items, subtotal, tax, total and payment terms. Preserve field-level evidence and route uncertain/high-risk values to review.

## 2. Requirements

### Functional
- Upload, email, API and batch ingestion; format detection and malware scanning.
- Classification and routing by document type.
- OCR, handwriting recognition where needed, layout and table reconstruction.
- Structured extraction, normalization, entity resolution and duplicate detection.
- Schema, arithmetic, cross-field, cross-document and business-rule validation.
- Confidence-based human review; search, RAG and downstream integration.
- Versioning, provenance, audit and selective reprocessing.

### Non-functional assumptions

| Metric | Illustrative target |
|---|---:|
| Tenants | 1,000 |
| Documents/day | 10 million |
| Average pages/document | 5 |
| Average file size | 2 MB |
| Peak ingestion | 500 documents/sec |
| Standard processing | Under 2 minutes |
| Availability | 99.9% |
| Critical-field provenance | 100% |
| Unauthorized disclosure | Zero tolerance |

These are design assumptions, not measured benchmarks.

## 3. Capacity estimation

- Pages/day = 10M × 5 = **50M pages**.
- Raw storage/day = 10M × 2 MB = **20 TB**.
- Raw storage/year ≈ **7.3 PB**, before replication, compression and derived artifacts.
- Average document ingestion ≈ 116 documents/sec for 10M/day; a 500/sec peak is a separate planning assumption.
- At 1.5 processing seconds/page: 75M worker-seconds/day, or about 868 continuously busy page workers. At 70% utilization: approximately **1,240 workers**.

Worker estimate assumes one page per worker at a time; actual capacity depends on page complexity, hardware, batching, provider limits and stage concurrency.

## 4. Architecture

```mermaid
flowchart TD
 U[Upload / Email / APIs / Batch] --> A[API Gateway: Auth, quotas, validation]
 A --> O[Immutable Object Storage]
 A --> M[Document Metadata + Outbox]
 M --> K[Kafka Document Events]
 K --> W[Durable Workflow Orchestrator]
 W --> C[Classification and Routing]
 C --> P[PDF parsing / rendering / preprocessing]
 P --> T[OCR and layout analysis]
 T --> X[Canonical document representation]
 X --> E[Structured extraction: rules / ML / LLM]
 E --> V[Schema + business + evidence validation]
 V --> H[Human review for exceptions]
 V --> S[Structured results and lineage]
 H --> S
 S --> I[Search / Vector Index / ERP / CRM / Analytics]
```

Separate ingestion, processing, validation and consumption. Each stage scales independently. LLM-provider failure must not stop durable upload or conventional processing.

## 5. Ingestion and event processing

The API authenticates, validates file type/size, computes a content hash, stores the original immutably, registers metadata and reliably publishes an event. Return a document ID; do not synchronously run OCR or extraction.

Example event:

```json
{
  "event_id": "EVT-10001",
  "document_id": "DOC-10001",
  "tenant_id": "tenant-a",
  "document_type": "INVOICE",
  "source": "PORTAL_UPLOAD",
  "object_uri": "s3://documents/tenant-a/DOC-10001",
  "content_hash": "sha256:abc123",
  "document_version": 1
}
```

Use idempotent registration, transactional outbox or equivalent reliable publication, tenant quotas, immutable originals and versioned updates. Accepted upload does not mean completed extraction.

## 6. Classification and routing

Route invoices, contracts, statements, identity documents, spreadsheets and technical reports to specialized pipelines. Combine file metadata, source system, text/layout features, conventional classifiers and LLM classification for ambiguous cases. Unknown types go to generic processing or review. Classification is a routing hypothesis, not a business decision.

## 7. OCR, layout and multimodal processing

- Digital PDFs: extract embedded text where possible.
- Scanned PDFs/images: render pages, preprocess and run OCR.
- Complex pages: layout analysis, table recognition and selective vision-model escalation.
- Handle skew, rotation, low resolution, handwriting, multilingual content, columns, stamps and signatures.

OCR identifies text and may return bounding boxes/confidence. Layout analysis reconstructs headings, reading order, tables, cells, footers and sections. Use conventional OCR/layout by default for predictable high-volume work; route difficult pages to multimodal models. Do not send every page to an LLM.

## 8. Canonical document representation

Decouple downstream extraction from OCR vendors with a canonical page/element model containing document/version ID, page, element ID/type, text, bounding box, table structure, source engine and confidence. Normalize coordinates against page dimensions. This enables provider substitution, reproducible evaluation and stable evidence references.

## 9. Structured extraction

Use template/rule extraction for stable forms, ML for repetitive classes and LLM extraction for variable semantic fields. Combine approaches. Use schema-constrained output and typed models, but remember valid JSON can contain incorrect values.

Every field should retain value, source text, page, bounding box/element ID, extraction method, model/prompt/schema version and quality indicators. Large tables should retain row/column relationships rather than flatten into arbitrary text.

## 10. Validation and human review

Validation layers:
1. Schema and type validation.
2. Format and cross-field checks.
3. Arithmetic checks (e.g. subtotal + tax = total).
4. Cross-document matching (invoice vs PO/receipt).
5. Master-data/entity validation.
6. Business policy checks.
7. Evidence/provenance checks.

Use field-level quality indicators, not only a document-level score. Model confidence is not automatically a calibrated probability. Route uncertain critical financial fields, inconsistent totals, duplicate candidates and unresolved entities to review. Human corrections are governed feedback—not automatically approved training data.

## 11. Cross-document intelligence and duplicate detection

Three-way matching compares purchase order, goods receipt and invoice across supplier, item, quantity, price, tax and totals. Combine exact identifiers, entity resolution, fuzzy description matching and numerical tolerances.

Duplicate detection combines binary hashes, normalized-content hashes, metadata, semantic similarity and business-level transaction matching. Resolve supplier aliases against authoritative master data; LLMs may propose matches but must not establish authoritative identity.

## 12. Storage and lineage

| Store | Responsibility |
|---|---|
| Object storage | Original files, page images and large artifacts |
| PostgreSQL | Metadata, workflow state, structured results |
| OpenSearch | Full-text and metadata search |
| Vector store | Semantic retrieval |
| ClickHouse | Processing analytics |
| Redis | Temporary state/cache |
| Data lake | Historical analytics and evaluation |

Track document/version/hash, OCR engine/version, extraction model and prompt, schema/rule versions, timestamps and human corrections. Reprocess selectively without destroying prior results. Apply lifecycle policies to originals and derived artifacts.

## 13. RAG integration

Segment by structure: clauses for contracts, sections for reports, transaction rows for statements, structured fields for invoices. Preserve headers, parent context, page references, tenant and ACL metadata. Use hybrid retrieval and enforce ACL before context reaches the LLM. Avoid blind fixed-size chunking that breaks tables or clauses.

## 14. Durable workflow

```mermaid
stateDiagram-v2
 [*] --> RECEIVED
 RECEIVED --> VALIDATING
 VALIDATING --> REJECTED
 VALIDATING --> OCR_PENDING
 OCR_PENDING --> OCR_RUNNING
 OCR_RUNNING --> EXTRACTION_PENDING
 EXTRACTION_PENDING --> EXTRACTING
 EXTRACTING --> VALIDATING_RESULT
 VALIDATING_RESULT --> HUMAN_REVIEW
 VALIDATING_RESULT --> INDEXING
 HUMAN_REVIEW --> INDEXING
 HUMAN_REVIEW --> REJECTED
 INDEXING --> COMPLETED
 OCR_RUNNING --> RETRYING
 EXTRACTING --> RETRYING
 RETRYING --> OCR_PENDING
 RETRYING --> EXTRACTION_PENDING
```

Use Kafka for event transport/replay, Spark for high-volume batch/stream processing, Temporal or equivalent for durable stage state, and Kubernetes for worker deployment. Persist successful intermediate artifacts; retry only the failed stage. Include cancellation, expiration, permanent failure and reconciliation in a full implementation.

## 15. Security and governance

Tenant-scoped storage/indexes and ACL propagation; encryption; malware scanning and sandboxed parsers; PII minimization; restricted provider routing; auditable access and deletion. Treat OCR text, tables, images and embedded instructions as untrusted data (indirect prompt injection). Extraction models must not gain unrestricted tool authority. Deletion must propagate to originals, derived files, results, indexes, caches and backup lifecycle according to policy; verify completion.

## 16. Resilience

| Failure | Recovery |
|---|---|
| OCR provider unavailable | Bounded retry or alternate provider |
| Malformed PDF | Quarantine/review |
| LLM rate limit | Backoff and queue |
| Invalid structured output | Validate and bounded retry |
| Extraction failure after OCR | Retry extraction only |
| Duplicate event | Idempotent processing |
| Search indexing failure | Retry indexing independently |
| Review backlog | Priority queues and SLA escalation |
| Model version change | Versioned selective reprocessing |
| Partial processing | Resume from durable stage |

Monitor queue age and apply admission control, tenant quotas, priority and backpressure. Unlimited acceptance is not scalability.

## 17. Evaluation

| Layer | Metrics |
|---|---|
| OCR | Character/Word Error Rate |
| Layout | Region and table structure precision/recall |
| Classification | Precision, recall, F1 |
| Extraction | Field exact match and critical-field accuracy |
| Tables | Cell and row/column reconstruction accuracy |
| Validation | Error detection precision/recall |
| Entity resolution | Match precision/recall |
| Human review | Review and correction rates |
| End-to-end | Correct completion, latency and cost |

Golden datasets should include clean/scanned/complex/multilingual/handwritten documents, tables, missing/conflicting values, duplicates and malicious embedded instructions. Avoid future-data leakage in evaluation. Illustrative targets: invoice number ≥99%, supplier ≥98%, total amount ≥99%, table reconstruction ≥97%, classification F1 ≥98%, critical-field provenance 100%. Calibrate targets to business risk.

## 18. Cost optimization

Use OCR/rules for simple documents, smaller models for straightforward fields, vision models only for complex pages, targeted sections instead of full documents, batching where supported, tiered storage, duplicate suppression and stage-level retries.

Optimize **cost per correctly processed document**, not cost per model call:

`total processing cost / correctly processed documents`

A cheap model that drives high review/reprocessing costs may be more expensive end-to-end.

## 19. Technology choices

| Layer | Options |
|---|---|
| APIs | Spring Boot / FastAPI |
| Events | Kafka |
| Batch | Spark |
| Durable workflow | Temporal |
| Binary storage | S3-compatible object storage |
| Metadata | PostgreSQL |
| OCR/document AI | Textract, Azure Document Intelligence, Google Document AI, Tesseract |
| Search | OpenSearch |
| Vector | OpenSearch, Qdrant, Milvus |
| Analytics | ClickHouse |
| Validation | Pydantic / JSON Schema |
| LLM routing | Enterprise LLM Gateway |
| Observability | OpenTelemetry, Prometheus, Grafana |
| Deployment | Kubernetes |

Providers are alternatives, not a requirement to deploy all. Benchmark against the actual corpus, especially tables, handwriting, multilingual documents and scans.

## 20. Interview questions

1. **Why is document intelligence different from RAG?** RAG retrieves; document intelligence classifies, extracts, validates and transforms structured business data. They integrate.
2. **Why not use an LLM for everything?** Cost, latency, throughput, determinism and reliability; conventional OCR/layout/rules are often better.
3. **How process 50M pages/day?** Asynchronous ingestion, distributed page workers, independently scaled stages, quotas and backpressure.
4. **How handle scans?** Render, preprocess, OCR, reconstruct layout and selectively escalate to vision models.
5. **How preserve tables?** Detect boundaries, reconstruct rows/columns, associate headers and retain structure.
6. **How ensure accuracy?** Schema, business and arithmetic checks, cross-document validation, provenance and human review.
7. **How detect duplicates?** Binary/content hashes, metadata, semantic and business-level matching.
8. **How reprocess after model changes?** Immutable originals, versioned artifacts and stage-level workflows.
9. **How protect sensitive documents?** Tenant isolation, ACLs, encryption, PII controls, sandboxing and auditable deletion.
10. **How evaluate?** Versioned reviewed golden datasets and field-level metrics with critical-field quality gates.

## 21. Principal Engineer takeaway

A large-scale document intelligence platform is a distributed data processing system that transforms unstructured information into validated, traceable business data. The LLM is one component; the hard engineering problems are ingestion, capacity, layout fidelity, correctness, lineage, security and operational reliability.
