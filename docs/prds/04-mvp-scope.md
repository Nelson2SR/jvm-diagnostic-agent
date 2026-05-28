# PRD 04 — MVP Scope & Roadmap

## 1. MVP Mission

Prove, in 12 weeks, that the hybrid Agent + Skills + MCP architecture can turn a JVM-related Prometheus alert into a useful, grounded RCA report in under five minutes for the top three incident archetypes — *thread deadlock*, *memory leak*, and *GC storm* — on a single Kubernetes cluster.

The MVP is deliberately narrow. It exists to retire risk on the three components most likely to be wrong: (1) Findings normalization, (2) the agent's discipline in reasoning only over Findings, and (3) the worker pool's handling of large heap dumps.

## 2. In-Scope (MVP) — PROF-anchored

The MVP delivers PROF-01..04, PROF-05, PROF-07 end-to-end and PROF-06 in a narrow "comment-only PR" form. Each row below maps a PROF requirement to the workflow it implements and the Skill IDs that produce its Findings. Skill IDs are defined in [10-jvm-skills-catalog.md](../architecture/10-jvm-skills-catalog.md); workflow IDs in [11-prof-workflows.md](../architecture/11-prof-workflows.md); edge cases in [13-prof-edge-cases.md](../architecture/13-prof-edge-cases.md).

| PROF | Workflow | MVP Skills | Key edge cases | Notes |
|---|---|---|---|---|
| PROF-01 — Capture orchestration | W-PROF-01 | (none — orchestration only) | EC-A-01..04, EC-C-01..06 | Drives SREM-XX via C-SREM Op-1; admits artifacts (incl. `Truncated=true`) via XC-01. |
| PROF-02 — Thread dump intelligence | W-PROF-02 | THR-01, THR-02, THR-03, THR-04, THR-05 | EC-I-* (parser corruption) | Deadlock + blocked-cluster + GC-thread starvation detection. |
| PROF-03 — Memory leak detection | W-PROF-03 | HEAP-01, HEAP-02, HEAP-03, HEAP-04, HEAP-10, GC-01, GC-02, GC-03 | EC-C-04 (OOMKilled), EC-R-05 (32 GB cap) | Dominator tree, classloader leak, GC log correlation. Heap dumps ≤ 32 GB. |
| PROF-04 — Flame graph generation & parsing | W-PROF-04 | FLM-01, FLM-02, JFR-01, JFR-02, JFR-03 | EC-A-04 (truncated artifact) | Collapsed-stack ingest + JFR CPU/GC/allocation parsers. |
| PROF-05 — Profiling safety guardrails | W-PROF-05 (cross-cutting) | (enforcement layer; no Skills) | EC-R-01..05 | Enforces NFR-G-01..07; see [02-non-functional-requirements.md §11](02-non-functional-requirements.md#11-prof-05-profiling-safety-guardrails). |
| PROF-06 — Automated remediation proposals (narrow) | W-PROF-06 | (consumes Findings; no Skills) | EC-N-* (CODE/CHNG unreachable) | MVP form: Findings → CODE-XX `locate_source` → comment-only PR via FIX-XX. No CHNG-XX submission, no auto-merge. |
| PROF-07 — Diagnostic artifact archiving | W-PROF-07 (cross-cutting) | XC-01 (admit/quarantine gate) | EC-A-01..04, EC-C-06 | SREM-managed S3 upload (Q2 decision); redaction + TTL hot-30d / cold-365d. |

### 2.1 Triggers
- Alertmanager webhook → investigation.
- Manual investigation via CLI with an S3 prefix.
- ORCH-XX `POST /investigations` from n8n-orchestrated incident flow (C-ORCH).

### 2.2 Agent
- Plan-and-dispatch orchestration (FR-3.1).
- Hypothesis generation (FR-3.2) constrained to the *Findings-only* contract.
- RCA summarization (FR-3.3) in Markdown.
- Remediation recommendations (FR-3.4) emitted as PROF-06 comment-only PRs; remediation execution (CHNG-XX submission, SREM-XX mutation) is post-MVP.
- Conversational follow-up (FR-3.5) limited to a small set of templated questions (free-form Q&A post-MVP).

### 2.3 MCP Tool surface (MVP)
- S3 read (FR-4.1).
- Kubernetes read-only (FR-4.2 minus artifact-capture mutation — capture is brokered through SREM-XX via C-SREM Op-1).
- Prometheus query (FR-4.3).
- Slack post + threaded reply (FR-4.5).
- CODE-XX `locate_source` + FIX-XX comment-only PR (for PROF-06 narrow form).

### 2.4 Multi-tenancy
- Two tenants (one internal pilot, one early-adopter team). Strong logical isolation by namespace and IAM. No physical isolation in MVP.

### 2.5 Reports
- Markdown + HTML; PDF post-MVP.
- Delivered into Slack thread + accessible by URL in the JDPP web UI.

### 2.6 Observability
- Prometheus metrics for trigger counts, analyzer durations, agent step counts, LLM token usage, PROF-05 guardrail denials.
- W3C tracing on the orchestrator.
- A single built-in Grafana dashboard.

## 3. Out-of-Scope (MVP) — PROF-anchored

| Item | Defer to | Decision ref |
|---|---|---|
| OpenJ9 javacore artifact parsing (PROF-02 extension) | Q2 post-MVP (see [05-enterprise-roadmap.md](05-enterprise-roadmap.md)) | SPEC Q7 |
| Multi-snapshot auto-run (PROF-01 firing a sequence of captures from one trigger) | Post-MVP | SPEC Q8 |
| PROF-06 auto-mutation (open PR → auto-merge or CHNG-XX submission → SREM-XX exec) | Q3 post-MVP | SPEC Q9 |
| Staging-env CHNG fast-path (bypass approval gate in non-prod) | Not on roadmap — always require CHNG-XX approval | SPEC Q5 |
| Multi-cluster operation (PROF-01 across clusters) | Phase 3 | — |
| Heap dumps > 32 GB | Phase 3 | NFR-G-01 / EC-R-05 |
| Jira / PagerDuty / Opsgenie linkage | Phase 2 | — |
| PDF reports | Phase 2 | — |
| Pattern library editor UI | Phase 2 | — |
| Flamegraph diffing against baselines | Phase 2 | — |
| Scheduled (proactive) health analysis | Phase 2 | — |
| Physical tenant isolation | Phase 3 | — |
| Full RBAC UI (config-file based for MVP) | Phase 2 | — |
| Right-to-erasure tooling (manual ops process for MVP) | Phase 3 | — |
| Non-JVM artifact types | Phase 5 | — |

## 4. 12-Week Plan — PROF-anchored

### W1–2: Foundations
Provision the control plane Kubernetes namespace, the queue backbone (NATS JetStream or Redis Streams — see `docs/architecture/05-technology-stack.md`), the Findings store (MySQL 8.0+ + OpenSearch), the n8n orchestrator + `workflow_state` schema, and the artifact-metadata schema. Define the Skill contract (gRPC + protobuf) and the MCP tool contract. Wire OIDC + workload identity. Stand up [C-ORCH](../architecture/12-aiops-integration-contracts.md) and [C-SREM](../architecture/12-aiops-integration-contracts.md) skeleton endpoints. Render and embed diagrams [D-01](../architecture/diagrams/prof-module-architecture.mmd) and [D-02](../architecture/diagrams/prof-state-machine.mmd). Ship a "hello-world" Skill and a "hello-world" MCP tool end-to-end.

### W3–5: PROF-01 + PROF-07 (W-PROF-01 end-to-end)
Implement [W-PROF-01](../architecture/11-prof-workflows.md#5-worked-workflow--w-prof-01-triggered-profiling-capture) — capture orchestration — including states `PENDING → CAPTURING → READY_FOR_ANALYSIS`. Wire SREM-managed S3 upload (Q2 decision) and PROF-07 retention/redaction (W-PROF-07). Build fixtures for EC-A-01..04 (artifact intake) and EC-C-01..06 (capture failure modes). Land XC-01 admission gate (handles `Truncated=true`).

### W6–8: PROF-02 (Thread dump intelligence)
Implement MVP Skills [THR-01](../architecture/10-jvm-skills-catalog.md), THR-02, THR-03, THR-04, THR-05 on the worker pool with deterministic fixture suite per Skill. Wire [W-PROF-02](../architecture/11-prof-workflows.md#6-w-prof-02--thread-dump-intelligence-stub). Validate normalized Finding payloads (`deadlock`, `blocked_cluster`, `gc_thread_starvation`).

### W9–10: PROF-03 (Memory leak detection)
Implement MVP Skills [HEAP-01](../architecture/10-jvm-skills-catalog.md), HEAP-02, HEAP-03, HEAP-04, HEAP-10 on the high-memory worker pool with streaming/segmented hprof parsing. Add GC log correlation Skills GC-01, GC-02, GC-03. Wire [W-PROF-03](../architecture/11-prof-workflows.md#7-w-prof-03--heap-dump-leak-detection-stub). Validate against fixtures from 256 MB up to 32 GB.

### W11: PROF-04 (Flame graph generation & parsing)
Implement MVP Skills [FLM-01](../architecture/10-jvm-skills-catalog.md), FLM-02 (collapsed-stack) and JFR parsers JFR-01, JFR-02, JFR-03 (CPU sample, GC pause, allocation). Wire [W-PROF-04](../architecture/11-prof-workflows.md#8-w-prof-04--flame-graph-generation--parsing-stub).

### W12: PROF-06 narrow MVP + hardening
Implement [W-PROF-06](../architecture/11-prof-workflows.md#10-w-prof-06--remediation-proposal-stub) narrow MVP: Findings → CODE-XX `locate_source` → FIX-XX **comment-only PR** (no CHNG-XX submission, no auto-merge — Q9 decision). Soak tests on synthetic incident bundles, chaos drills against the worker pool and queue, tenant isolation validation, security review (Dana). Hand off to pilot.

> PROF-05 guardrail enforcement (W-PROF-05) is woven through every PROF-01/02/03/04 capture path from W3 onward — it is not a discrete week.

## 5. MVP Success Criteria

End-to-end demos on three reference incidents — the three MVP archetypes — produce reports whose top hypothesis matches the seeded root cause in at least 8 out of 10 synthetic runs per scenario. Each archetype maps to the specific Skill Findings it must produce:

| Archetype | Required Findings | Producing Skills |
|---|---|---|
| Thread deadlock | `deadlock` (cycle detected with monitor IDs + frames) | [THR-01](../architecture/10-jvm-skills-catalog.md) (deadlock detector), THR-02 (blocked-cluster) |
| Memory leak (classloader retention) | `classloader_leak` (dominator + retained-size + classloader instance count) | [HEAP-02](../architecture/10-jvm-skills-catalog.md#4-detailed-skill-entries) (classloader leak), HEAP-01 (dominator tree), HEAP-10 (top-N retainers), GC-01/02 (rising live-set after GC) |
| G1 GC storm under sustained load | `gc_storm` (GC pause-time distribution + allocation-rate spike) | [GC-01](../architecture/10-jvm-skills-catalog.md), GC-02, GC-03; JFR-02 (GC pause events), JFR-03 (allocation profile) |

Heap dump analyzer completes on a 32 GB fixture in under 45 minutes p95. p50 time-to-first-hypothesis on non-heap workloads is under 5 minutes during the pilot week. Zero raw artifact bytes appear in LLM call traces (verified by audit log inspection — Findings-only invariant). Pilot tenant users (Priya + Marcus equivalents) rate the report useful or correct on ≥70% of investigations.

## 6. Known MVP Limits

The pattern library is hand-seeded with ≤10 patterns by Marcus and friends; there is no editor UI. Conversational follow-up is templated; free-form Q&A waits for Phase 2. Cross-artifact correlation is time-window-only (XC-01 admission only); graph-based correlation (XC-02/03) waits for post-MVP. Heap dumps over 32 GB are explicitly rejected with a documented error per NFR-G-01 / EC-R-05 — not silently degraded. PROF-06 produces comment-only PRs only; CHNG-XX submission and SREM-XX execution remain Q3 post-MVP work (Q9 decision).

## 7. Risk Register (MVP)

The highest-risk MVP item is the heap dump worker's behavior on large dumps: parsing approach, memory footprint, and pod sizing. We mitigate with early heap-dump fixtures (W4 onward, in parallel with Skill v1 work) and a documented fallback to a sampled / sketch-only path. The second-highest risk is agent "hypothesis drift" — the LLM proposing root causes not supported by Findings. We mitigate with the Findings-only contract enforced at the agent harness layer plus golden-trace regression tests on every agent prompt change. The third-highest risk is queue-backbone choice; we pick NATS JetStream for MVP with a documented exit ramp to Kafka/Pulsar at enterprise scale.

## 8. Exit Gate to Phase 2 (post-MVP)

MVP exit requires meeting the success criteria above, a clean security review sign-off (Dana), and a stable two-week pilot with no Sev-1 platform incidents. Once cleared, Phase 2 begins per [05-enterprise-roadmap.md](05-enterprise-roadmap.md).
