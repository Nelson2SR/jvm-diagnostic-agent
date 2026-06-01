
# PRD 01 — Functional Requirements

## Additive Overlay: PROF-01..07 (AIOps-aligned)

This section overlays the legacy FR-x.y structure with the new AIOps-aligned PROF-01..07 requirements, as specified in the 2026-05-28 refactor. All legacy FR-x.y content is preserved below for traceability.

### 1. Overview & ID conventions

- **PROF-XX**: Upstream AIOps requirements (primary IDs)
- **FR-x.y**: Platform requirements (legacy, mapped in Appendix A)
- **Traceability matrix**: PROF-XX ↔ FR-x.y ↔ acceptance test (see Appendix A)

### 2. PROF-01 — Automated Profiler Orchestration
**Intent:** Trigger async-profiler, jmap, jstack on K8s pods via SREM-XX. Implements AIOps PROF-01.
**Scope:** In: JVM pods on supported clusters. Out: non-JVM, non-K8s targets.
**Sub-requirements:**
| ID | Requirement | Priority | Acceptance |
|---|---|---|---|
| PROF-01.a | Trigger async-profiler via SREM-XX | MUST | SREM-XX Op-1 contract, see [12-aiops-integration-contracts.md](../architecture/12-aiops-integration-contracts.md) |
| PROF-01.b | Capture heap/thread/JFR artifacts | MUST | Artifact present in S3, manifest in Findings Store |
| PROF-01.c | Guardrail enforcement | MUST | Denials logged, cooldowns applied, see [13-prof-edge-cases.md](../architecture/13-prof-edge-cases.md) EC-R-* |
**Inputs/outputs:** Trigger: ORCH-XX; Artifacts: S3; Findings: none (capture-only). See [11-prof-workflows.md](../architecture/11-prof-workflows.md) §5.
**Dependencies:** SREM-XX (C-SREM), Guardrail, Object Store.
**Non-goals:** No direct pod exec; no auto-mutation.
**Open questions:** None — see SPEC §7.2.

### 3. PROF-02 — Thread Dump Intelligence
**Intent:** Convert thread dumps into deterministic Findings (deadlocks, pool exhaustion, lock contention, state distribution). Implements AIOps PROF-02.
**Scope:** In: HotSpot/OpenJ9 thread dumps, JFR thread events. Out: native traces.
**Sub-requirements:**
| ID | Requirement | Priority | Acceptance |
|---|---|---|---|
| PROF-02.a | Parse HotSpot thread dump | MUST | Round-trip parse, see [10-jvm-skills-catalog.md](../architecture/10-jvm-skills-catalog.md) THR-01 |
| PROF-02.b | Detect deadlocks | MUST | 100% recall on fixture corpus |
| PROF-02.c | Detect thread-pool exhaustion | MUST | Emits ThreadPoolExhaustion Finding |
| PROF-02.d | Cluster BLOCKED threads | MUST | Stable cluster output |
| PROF-02.e | Detect thread starvation | SHOULD | Multi-snapshot, explicit request |
| PROF-02.f | Detect safepoint stall | SHOULD | |
| PROF-02.g | Detect GC threads dominating | SHOULD | |
| PROF-02.h | Detect parked/livelock | MAY | Post-MVP |
| PROF-02.i | Emit summary string per Finding | MUST | ≤280 chars, deterministic |
**Inputs/outputs:** Trigger: MCP tool; Inputs: artifact_id; Findings: Deadlock, ThreadPoolExhaustion, etc. See [11-prof-workflows.md](../architecture/11-prof-workflows.md) §6.
**Dependencies:** THR-01..10 Skills, SREM-XX (for capture).
**Non-goals:** No remediation; no capture trigger.
**Open questions:** None — see SPEC §7.2.

### 4. PROF-03 — Memory Leak Detection
**Intent:** Analyze heap dumps for leaks, dominator trees, classloader leaks. Implements AIOps PROF-03.
**Scope:** In: hprof files. Out: non-JVM heap formats.
**Sub-requirements:** (see [10-jvm-skills-catalog.md](../architecture/10-jvm-skills-catalog.md) HEAP-01..10)
**Inputs/outputs:** Trigger: artifact_id; Findings: ClassloaderLeak, UnboundedCollection, etc.
**Dependencies:** MAT, HEAP Skills.
**Non-goals:** No auto-remediation.
**Open questions:** None — see SPEC §7.2.

### 5. PROF-04 — Flame Graph Generation & Parsing
**Intent:** Parse JFR/flamegraph artifacts, extract hot methods/packages. Implements AIOps PROF-04.
**Scope:** In: JFR, collapsed stacks. Out: non-JVM profilers.
**Sub-requirements:** (see [10-jvm-skills-catalog.md](../architecture/10-jvm-skills-catalog.md) FLM-01..04, JFR-01..06)
**Inputs/outputs:** Trigger: artifact_id; Findings: HotMethod, HotPackage, etc.
**Dependencies:** JFR parser, async-profiler, FLM/JFR Skills.
**Non-goals:** No code patching.
**Open questions:** None — see SPEC §7.2.

### 6. PROF-05 — Profiling Safety Guardrails
**Intent:** Enforce max duration, CPU overhead, cooldown, concurrency, blast-radius, tenant budget. Implements AIOps PROF-05.
**Scope:** All profiling operations.
**Sub-requirements:** See [02-non-functional-requirements.md](02-non-functional-requirements.md) NFR-G-01..07.
**Inputs/outputs:** Guardrail decisions, denials, cooldowns.
**Dependencies:** Guardrail module, SREM-XX.
**Non-goals:** No auto-override without CHNG-XX approval.
**Open questions:** None — see SPEC §7.2.

### 7. PROF-06 — Automated Remediation Proposals
**Intent:** Synthesize code/infrastructure proposals from Findings. Implements AIOps PROF-06.
**Scope:** In: Findings. Out: comment-only PRs (MVP/Q1/Q2), auto-mutation (Q3+).
**Sub-requirements:** See [11-prof-workflows.md](../architecture/11-prof-workflows.md) §10, [12-aiops-integration-contracts.md](../architecture/12-aiops-integration-contracts.md) C-CODE, C-FIX, C-CHNG.
**Inputs/outputs:** Proposal objects, PR URLs.
**Dependencies:** Agent Harness, CODE-XX, FIX-XX, CHNG-XX.
**Non-goals:** No auto-merge through MVP/Q1/Q2.
**Open questions:** None — see SPEC §7.2.

### 8. PROF-07 — Diagnostic Artifact Archiving
**Intent:** Stream and retain artifacts, apply redaction, enforce TTLs. Implements AIOps PROF-07.
**Scope:** All artifacts.
**Sub-requirements:** See [11-prof-workflows.md](../architecture/11-prof-workflows.md) §11, [13-prof-edge-cases.md](../architecture/13-prof-edge-cases.md) EC-A-*, EC-C-06.
**Inputs/outputs:** S3 hot/cold tier, retention policy.
**Dependencies:** SREM-XX, Object Store.
**Non-goals:** No artifact mutation post-upload.
**Open questions:** None — see SPEC §7.2.

---

# Appendix A — Traceability matrix (PROF-XX ↔ FR-x.y ↔ acceptance test)

| PROF-XX | Legacy FR-x.y absorbed | Acceptance test ref |
|---|---|---|
| PROF-01 | FR-4.7, FR-5.1, FR-5.2 | tests/acceptance/prof01_* |
| PROF-02 | FR-2.1, FR-6.2 | tests/acceptance/prof02_* |
| PROF-03 | FR-2.2, FR-2.3 | tests/acceptance/prof03_* |
| PROF-04 | FR-2.5, FR-2.6 | tests/acceptance/prof04_* |
| PROF-05 | FR-3.4 (partial), FR-8.x (partial) | tests/acceptance/prof05_* |
| PROF-06 | FR-7.x (partial) | tests/acceptance/prof06_* |
| PROF-07 | FR-1.x (partial), FR-6.x (partial) | tests/acceptance/prof07_* |

---

# Appendix B — Glossary

- **Agent harness**: Minimal scaffold around an LLM (loop + structured output parsing + tool dispatch). Not an agent framework.
- **Agent framework**: Heavier libraries that own the loop (LangChain, LangGraph, etc). Distinct from agent harness.
- **Workflow orchestrator**: Engine that runs multi-step flows (n8n, Temporal, Argo). Not an agent.
- **MCP (Model Context Protocol)**: Protocol for typed, authorized, audited tool calls.
- **Skill**: Deterministic analyzer that produces Findings (capitalized as platform concept).
- **Finding**: Boundary object between deterministic and AI-driven layers (capitalized as platform concept).
- **LLM gateway**: Provider-neutral service in front of LLM providers. Not "LLM proxy".
- **Investigation**: The aggregate object representing a single incident analysis run.
- **Proposal**: Structured output from PROF-06, representing a code or infra change suggestion.
- **Evidence**: Deterministic, referenced data supporting a Finding.
- **Guardrail**: Policy module enforcing safety constraints on profiling.

---

# Legacy FR-x.y content (for reference)

## 1. Ingestion & Artifact Management

**FR-1.1 Artifact ingestion from S3.** The platform must list, read, and stream JVM diagnostic artifacts from any S3-compatible object store (AWS S3, MinIO, GCS via S3-gateway, Ceph RGW). It must support server-side encryption, KMS-encrypted buckets, and presigned URL access. Artifact selection is by bucket + key, by S3 prefix (folder), or by an event payload (e.g., S3 Notification → SQS → JDPP).

**FR-1.2 Artifact type detection.** The platform must auto-detect artifact type from file extension and magic bytes (`.hprof`, `.jfr`, `.txt`/`.tdump`, `.log`, `.svg`, `.html`, `.collapsed`). It must reject or quarantine unknown types and emit a structured error.

**FR-1.3 Artifact metadata.** Each artifact ingested carries metadata: source cluster, namespace, pod, container, JVM version, application name, capture timestamp, capture trigger (alert/manual/scheduled), and an opaque correlation ID. Metadata is captured from the upload event when available and from filename conventions as a fallback.

**FR-1.4 Artifact lifecycle.** Artifacts are referenced by URI, never copied into the platform's own datastore at rest. The platform retains analysis outputs (findings, summaries, intermediate parsed structures) but not the raw artifact body unless explicit replay caching is configured.

## 2. Analyzer Capabilities (Skills)

**FR-2.1 Thread dump analyzer.** Parse one or more thread dumps (HotSpot, OpenJ9). Detect: deadlocks (cycle in lock ownership graph), live locks, blocked-thread clusters, lock contention hotspots (top monitors by waiters), thread-state distribution (RUNNABLE/BLOCKED/WAITING/TIMED_WAITING), suspicious thread names (e.g., known framework hot threads), and stack-trace clustering for grouping correlated threads. Output: structured findings with severity, evidence (stack frames, monitor IDs), and a human-readable summary.

**FR-2.2 Heap dump analyzer.** Parse `.hprof` files. Compute: dominator tree, top retainers by retained size, leak-suspect report (Eclipse-MAT-style), class histogram, duplicate string detector, classloader leak detector, and per-classloader retained sizes. Must scale to at least 32 GB heap dumps using streaming/segmented analysis on a dedicated worker pool. Output: top-N retainers, leak suspects with confidence scores, and a normalized findings payload.

**FR-2.3 JFR analyzer.** Parse JFR recordings (JDK 11+, JDK 17, JDK 21). Extract: CPU sample profile (top methods, by package, by thread group), allocation profile (top allocation sites, allocation rate), lock contention events, safepoint events with cause and duration, GC pause distribution, exception throw rate, file/network I/O hotspots. Output: per-category findings plus an aggregated flamegraph-ready dataset.

**FR-2.4 GC log analyzer.** Parse GC logs from G1, ZGC, Shenandoah, Parallel, CMS (legacy). Compute: pause histograms, throughput percentage, allocation rate, promotion rate, humongous allocation rate, full-GC events, mixed-GC tuning indicators, IHOP behavior (G1), eviction failures (Shenandoah), and concurrent-mode-failure events. Output: pause statistics, anomaly windows, and tuning recommendations.

**FR-2.5 Flamegraph & async-profiler analyzer.** Parse collapsed-stack and SVG flamegraphs. Extract: top hot methods (CPU/wall/alloc), differential analysis vs. a baseline flamegraph, top inferred packages, and JIT-vs-interpreted distribution where available. Support both `-e cpu` and `-e alloc` modes.

**FR-2.6 Cross-artifact correlation.** Given multiple artifacts captured in the same incident window, the platform must correlate findings (e.g., a thread blocked on a monitor in a thread dump + the dominator owning that monitor in a heap dump + the GC pause in the GC log preceding both). Correlation produces a composite finding with linked evidence.

## 3. Agent & Reasoning

**FR-3.1 Investigation orchestration.** Given an incident trigger and an artifact set, the agent layer must (a) plan which analyzers to run, (b) dispatch them in parallel where independent, in sequence where dependent, (c) collect normalized findings, (d) optionally request follow-up artifacts (e.g., "we need a second thread dump 30s later"), and (e) synthesize a final report.

**FR-3.2 Hypothesis generation.** The agent must produce a ranked list of root-cause hypotheses with: confidence score, supporting findings (linked by ID), counter-evidence considered, and a plain-language explanation. Hypotheses must be derivable from findings — the agent must not invent evidence not present in the findings set.

**FR-3.3 RCA summarization.** The agent must produce an executive summary (≤300 words) plus a detailed technical narrative. Both must link back to specific findings and artifacts and must not contain claims unsupported by the findings set.

**FR-3.4 Remediation recommendations.** The agent recommends remediation steps grouped as: immediate mitigation (e.g., restart pod, bounce traffic), short-term tuning (e.g., GC flag changes, heap sizing), and long-term fix (e.g., code change, library upgrade). Each recommendation cites the findings that justify it. Recommendations that touch production are flagged as `requires-human-approval`.

**FR-3.5 Conversational follow-up.** A human investigator may ask follow-up questions in natural language ("show me the threads waiting on monitor 0x7f...", "what changed since the last deployment?"). The agent answers by invoking analyzer or MCP tools, not by hallucinating; if the answer cannot be grounded in tool output, the agent must say so.

## 4. Integrations (MCP Tools)

**FR-4.1 S3 access tool.** List, head, and stream-read objects with credential isolation per tenant.

**FR-4.2 Kubernetes tool.** Read-only access by default: list pods, get pod descriptions, fetch recent events, get deployments, retrieve container logs, and (gated) trigger an on-demand artifact capture (e.g., `jcmd Thread.print` via an in-cluster sidecar).

**FR-4.3 Prometheus tool.** Range and instant queries against the configured Prometheus / Thanos / Mimir endpoints. Returns timeseries data with query metadata.

**FR-4.4 Grafana tool.** Resolve dashboard URLs into panel queries, retrieve panel data, and produce snapshot URLs for inclusion in RCA reports.

**FR-4.5 Slack tool.** Post structured incident summaries, threaded follow-ups, and approval requests. Reactions / button responses route back to the agent.

**FR-4.6 Jira tool.** Create RCA tickets pre-populated with the report; attach links to artifacts; transition tickets on incident resolution.

**FR-4.7 Profiler execution tool.** Trigger an async-profiler or JFR capture on a target pod via an in-cluster sidecar. Gated behind explicit approval and rate-limited per cluster.

**FR-4.8 Tool authorization.** Every MCP tool call carries an actor identity (the agent + a human approver where required). Per-tenant policy controls which tools are callable.

## 5. Triggers & Workflows

**FR-5.1 Alert-driven workflow.** A Prometheus/Grafana alert (via Alertmanager webhook) starts an investigation, attaches a Slack thread, and runs the appropriate analyzer pipeline by default for the alert type (e.g., `JVMHighGcTime` → GC + JFR; `JVMOldGenGrowth` → heap + JFR).

**FR-5.2 Manual investigation.** An SRE submits an investigation via UI/CLI with an artifact bundle (S3 prefix or upload URIs). The platform runs the requested analyses and returns a report.

**FR-5.3 Scheduled health analysis.** A configurable schedule runs sampled JFR / GC log analyses against a target population (e.g., all production payment services) and emits a weekly health digest.

**FR-5.4 Incident workflow integration.** PagerDuty / Opsgenie / FireHydrant incidents can be linked; the platform attaches its report to the incident timeline.

## 6. Findings Normalization & Search

**FR-6.1 Common findings schema.** All analyzer outputs conform to a single Finding object: `{ id, kind, severity, confidence, summary, evidence[], related_findings[], artifact_refs[], timestamps, tags{} }`. Schema versioned and forward-compatible.

**FR-6.2 Findings store.** Findings persist in a queryable store with full-text and structured search (by kind, severity, service, time range, tag). Findings are immutable; corrections are append-only.

**FR-6.3 Pattern library.** Recurring finding patterns (e.g., "Netty event loop blocked by JDBC call", "G1 humongous allocation storm") are codified as named patterns. The agent surfaces matches against the pattern library in its hypotheses.

## 7. Reporting & Delivery

**FR-7.1 Report formats.** RCA reports render as Markdown, HTML, and PDF, with embedded flamegraphs (SVG) and inline Mermaid/draw.io diagrams.

**FR-7.2 Delivery channels.** Reports are deliverable via Slack message + threaded detail, Jira ticket attachment, email (optional), and direct URL into the JDPP web UI.

**FR-7.3 Report linkability.** Every finding, hypothesis, and artifact in a report is independently linkable for citation in postmortem documents.

## 8. Multi-Tenancy & Access Control

**FR-8.1 Tenants.** A tenant is a logical isolation boundary (typically a business unit or a Kubernetes namespace group). Findings, artifacts, and reports are scoped to a tenant.

**FR-8.2 RBAC.** Roles: `viewer` (read reports), `investigator` (trigger analyses), `approver` (approve remediation), `admin` (manage tenant config). Roles are assigned via the org IdP (OIDC).

**FR-8.3 Audit log.** Every agent decision, tool invocation, and human approval is recorded in an append-only audit log retained per the tenant's compliance policy.

## 9. Extensibility

**FR-9.1 New analyzers.** A new analyzer is added by implementing the Skill contract (parse → analyze → emit findings) and registering it in the skill catalog. No agent-layer change is required for analyzer additions.

**FR-9.2 New MCP tools.** New integrations are added by implementing an MCP server conforming to the platform's tool contract and registering it in the tool registry.

**FR-9.3 New artifact types.** A new artifact type requires a content sniffer, a parser, and at least one analyzer. The agent learns of new types via the skill catalog at runtime.

## 10. Acceptance Summary

A release is considered functionally complete when (a) all FR-2.x analyzers produce normalized findings on representative artifact fixtures, (b) FR-3.x agent orchestration produces a hypothesis-ranked report on at least three reference incident scenarios (deadlock, memory leak, GC storm), (c) all FR-4.x MCP tools are available and exercised by automated tests, (d) alert-driven and manual workflows (FR-5.1/5.2) are end-to-end demonstrable, and (e) findings persist and are searchable per FR-6.x.
