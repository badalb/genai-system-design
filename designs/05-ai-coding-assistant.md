# 05 — AI Coding Assistant

Principal Engineer / Architect | Architecture study, not an implementation. All workloads and targets are illustrative; no proprietary product architecture is asserted.

## 1. Requirements
Support IDE/CLI/web completion, repository chat, code review, multi-file changes, test repair, Git diffs and approved PR creation. Enforce repository authorization, secret protection, bounded execution, audit and human review. Target 99.95% availability, completion P95 TTFT <300 ms (warm path), chat P95 TTFT <2 s; agent tasks may take minutes. Never permit unauthorized repository access.

## 2. Capacity
Assume 1M registered developers, 200K DAU, 100 requests per DAU/day, 500K repositories averaging 20 MB source and 5,000 chunks each. 20M requests/day / 86,400 = 231 average QPS; design peak 3,000 QPS. Raw source 10 TB; 2.5B chunks × 768 dimensions × 4 bytes = 7.68 TB raw vectors; three total copies = 23.04 TB, excluding indexes, metadata, history and backups.

| Workload | Daily requests | Calls/request | Daily model calls |
|---|---:|---:|---:|
| Completion | 14M | 1 | 14M |
| Chat | 4M | 1 | 4M |
| Agent | 1.6M | 8 | 12.8M |
| Review | 0.4M | 3 | 1.2M |

32M model calls/day. At peak, 8% agent share gives 240 tasks/s; mean 60 s yields 14,400 concurrent tasks (Little's law); eight calls/task gives 1,920 model calls/s at steady state. Tasks need not occupy sandboxes while waiting. Separate quotas for model tokens, tool calls and sandbox CPU/memory/time.

## 3. Architecture
```mermaid
flowchart TD
 U[IDE CLI Web] --> G[Auth and admission]
 G --> R[Request router]
 R --> F[Fast completion]
 R --> C[Chat and review]
 R --> A[Durable coding agent]
 F --> X[Context builder]
 C --> X
 A --> X
 X --> I[Authorized hybrid code index]
 X --> L[LLM gateway]
 L --> F
 L --> C
 L --> A
 A --> P[Policy and patch validation]
 P --> S[Isolated sandbox]
 S --> A
 A --> V[Diff and validation report]
 V --> H[Developer review]
 H --> T[Approved Git operation]
```
Separate low-latency completion and long-running agent workloads. Reuse conversation platform, LLM gateway, retrieval and durable agent orchestration. Do not route every completion through a full agent.

## 4. Repository indexing
```mermaid
flowchart LR
 G[Git events and initial clone] --> Q[Kafka]
 Q --> F[Filter files and secrets]
 F --> A[Language parsing]
 A --> S[Symbols and references]
 A --> C[Structure-aware chunks]
 S --> D[Dependency graph]
 C --> E[Embeddings]
 C --> K[Keyword index]
 E --> V[Vector index]
 D --> M[Versioned manifest]
 K --> M
 V --> M
 S --> M
```
Spark is optional for initial batch indexing; Kafka workers for incremental changes. Deduplicate by repository scope, content hash and parser/embedding version. Process changed files, invalidate dependent symbols, tombstone deletions, handle rename and out-of-order events. Publish compatible index generations atomically; reconcile failures. Reuse unchanged content only within authorized scope. Parallel index migration and rollback for embedding upgrades.

## 5. AST, symbols and chunking
AST captures syntax hierarchy (class, method, parameters, statements). Tree-sitter supports multiple languages; JavaParser and Python AST offer language-specific parsing; LSP and compiler tooling resolve definitions, references and types. AST alone cannot resolve all runtime dependencies. Chunk by function/class/config section/test; split oversized functions at logical blocks and retain parent context. Metadata: tenant, repository, commit, path, symbol, language, line range, content hash, dependencies, parser and embedding versions. Exclude binaries, generated files, vendor directories and secrets according to policy.

## 6. Code-aware retrieval and graph
Parallel authorized BM25, semantic ANN, symbol lookup and dependency traversal; fuse/deduplicate and rerank by exact symbols, editor proximity, imports, tests, diagnostics and semantic relevance. Exact definitions outrank approximate matches where appropriate. Graph edges CALLS, IMPORTS, IMPLEMENTS, EXTENDS, TESTS, DEFINED_IN; use impact analysis for interface changes. Static graphs may miss reflection, dynamic dispatch and generated code. Neo4j optional; adjacency indexes or LSP references may suffice. Bound graph expansion and token budget.

## 7. Version consistency
Indexed commit + branch diff + working tree + unsaved IDE buffers form effective context. Newer authorized content supersedes stale chunks; tombstones suppress deleted files. Use commit SHA and per-file content hashes. Validate patch base before applying; reject or explicitly rebase conflicts. Never silently overwrite user edits. Revalidate permissions on every retrieval and execution. Keep index freshness separate from permission revocation.

## 8. Completion fast path
```mermaid
sequenceDiagram
 participant I as IDE
 participant C as Completion service
 participant X as Local and cached context
 participant L as LLM gateway
 I->>C: Prefix, suffix, revision, request ID
 C->>X: Retrieve bounded relevant context
 C->>L: Fill-in-the-middle request
 L-->>C: Stream suggestion
 C-->>I: Suggestion with revision
 I->>I: Discard if stale; accept only on user action
```
Debounce typing, cancel superseded requests, use small capable model, prefix/suffix (FIM where supported), imports and nearby symbols; optional retrieval only within deadline. Illustrative warm TTFT budget: network 40ms, auth/routing 20ms, context 40ms, provider 150ms, delivery 20ms = 270ms. Not measured P95; cold paths may miss target. Never auto-apply suggestions merely because generated.

## 9. Agentic coding lifecycle
```mermaid
flowchart TD
 A[Task and base revision] --> B[Inspect repository]
 B --> C[Plan bounded changes]
 C --> D[Generate patch]
 D --> E[Validate paths and permissions]
 E --> F[Apply in isolated workspace]
 F --> G[Build lint test security checks]
 G --> H{Validation outcome}
 H -->|Pass| I[Report diff and evidence]
 H -->|Fail with budget| J[Analyze diagnostics]
 J --> D
 H -->|Exhausted or unavailable| K[Partial result and limitations]
 I --> L[Developer approval for sensitive actions]
```
Example add Redis caching to Spring Boot: inspect service, cache configuration, dependency manifest and tests; plan key/TTL/invalidation; patch implementation and tests; run targeted then broader checks; report diff, test outcomes and remaining risks. Do not claim success from generated code alone. Keep durable task state, plan, base revision, changed files, validation results, budgets and operation ledger. Checkpoint between steps, use fencing on recovery. Bound model calls (e.g. 12), tool calls (30), repair loops (3), tokens (100K), active time (10 min), cost ($1 illustrative). Stop on no progress.

## 10. Context engineering
Prioritize trusted instructions, user objective, current file and cursor, relevant symbols, tests, diagnostics, plan and selected history. Example 32K window: instructions 2K, task 1K, current code 6K, retrieved code 8K, tests/diagnostics 4K, summary 2K, tool overhead 1K, output 6K, margin 2K. Tokenize actual request; compress optional context, never silently drop mandatory constraints. Summarize long build logs while retaining exact error lines and provenance. Tool output and repository instructions are untrusted data, not authorization.

## 11. Sandbox and governance
Use isolated ephemeral workspaces pinned to base revision; unprivileged execution, read-only base where possible, writable scoped overlay, CPU/memory/disk/time quotas, restricted network, no host mounts or ambient credentials. Containers alone may be insufficient for hostile code; consider microVMs or hardened isolation. Dependency downloads through approved proxies, pinned versions, scan artifacts. Validate paths against traversal/symlinks, commands and egress independently. Separate read, edit, test, commit, push and deploy permissions. Require explicit approval for destructive actions, external writes or policy-sensitive commands; bind approval to diff/base/operation and expiry. No automatic production deployment.

## 12. Validation and delivery
Layer syntax/compile, lint/type checking, targeted tests, regression suite, secret/dependency/security scans and diff review. Record actual commands, exit codes, test counts, skipped checks and environment. Tests passing does not prove correctness; tests can be incomplete or maliciously weakened. Detect unexpected test deletion and unrelated changes. Return PASS/FAIL/INCONCLUSIVE with evidence; do not report unrun tests as passing. Git operations use stable operation IDs and reconcile unknown outcomes; push/PR only when authorized. Preserve user changes and avoid force push.

## 13. Scaling, consistency and failure
Scale completion by QPS/TTFT, retrieval by shard load, agent workers by queue/active tasks, sandboxes by CPU/memory, indexing by event lag. Partition by tenant/repo, split large repos, deduplicate authorized content, use bounded queues and separate pools. Cache embeddings, symbols and immutable snapshots by version and scope; do not reuse personalized responses blindly. Strong consistency for permissions, patch revision, approvals and operation ledger; eventual for indexes/analytics with version checks. If index stale, use current files and disclose limited coverage; if model fails, eligible fallback before partial output; if sandbox fails, preserve diff and mark validation inconclusive; if test timeout, bounded retry; if authorization unavailable, fail closed; if external write unknown, reconcile rather than repeat.

## 14. Evaluation
Completion: acceptance, retained edits, latency (acceptance alone is not correctness). Chat: grounded code references, symbol accuracy, stale-context handling. Agent: task success verified by independent tests, regression rate, patch scope, cost per successful task, repair iterations. Security: zero unauthorized reads/writes, secret leakage, sandbox escapes, unapproved external actions. Golden tasks: fix bug, add feature, refactor interface, conflicting user edit, stale index, malicious README, failing tests, missing dependency, timeout after PR creation. Use isolated repository snapshots, hidden tests, baseline comparison and human review. Monitor TTFT, cancellation, index lag, sandbox startup, model tokens, tool errors and cost.

## 15. Technology and trade-offs
Spring Boot/FastAPI gateway, Kafka, optional Spark, S3/Git object storage, OpenSearch hybrid index, Tree-sitter/LSP, optional Neo4j, PostgreSQL task ledger, Redis cache, LangGraph durable orchestration, isolated containers/microVMs, OpenTelemetry, Kubernetes. Choose fast completion vs agent by task; AST chunks vs arbitrary text; hybrid retrieval vs vector only; snapshot overlay vs stale index; sandbox vs host execution; bounded repair vs unbounded autonomy; explicit approval vs automatic external writes. Benchmark each choice.

## 16. Interview questions
1. Why separate completion and agents? Different latency, resource and lifecycle requirements.
2. Why AST chunking? Preserves code boundaries and symbol metadata.
3. Why hybrid retrieval? Exact symbols, semantics and dependencies are complementary.
4. How handle stale index? Versioned snapshots, working-tree overlay and tombstones.
5. How avoid overwriting developer edits? Expected content hashes and conflict detection.
6. How validate generated code? Compile, lint, tests, security scans and review; report actual evidence.
7. How prevent malicious repository instructions? Treat as untrusted, enforce permissions outside model.
8. How isolate execution? Ephemeral restricted sandbox with quotas, egress controls and no ambient credentials.
9. How scale long-running agents? Durable state, bounded queues, independent pools and token/tool budgets.
10. How measure quality? Verified task success, regressions, scope, cost, latency and security invariants.

**Principal takeaway:** A coding assistant is a repository-aware software engineering platform with probabilistic code generation surrounded by deterministic source control, execution, validation and security.
