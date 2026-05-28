# PRD 00 — Product Overview & Vision

## 1. Product Name (working title)

**JVM Diagnostics & Profiling Platform (JDPP)** — an enterprise-grade, AI-assisted JVM diagnostics platform for SRE teams and production incident investigators.

## 2. One-Line Pitch

JDPP ingests JVM diagnostic artifacts (thread dumps, heap dumps, JFR, GC logs, flamegraphs, async-profiler outputs) from S3 and produces deterministic analysis plus AI-driven root-cause hypotheses and remediation recommendations — automatically, on every alert, with full audit trails.

## 3. Problem Statement

When a JVM-based production service degrades, SREs face the following pain points:

- Diagnostic artifacts (hprof, JFR, async-profiler) are large, slow to open, and require specialist tools (Eclipse MAT, JMC, FlameGraph, etc.).
- The triage process is manual, sequential, and depends on a small group of JVM experts.
- The same incident pattern is investigated repeatedly because findings are not normalized or searchable.
- Alerts from Prometheus/Grafana rarely come with diagnostic context attached.
- Incident timelines stretch because gathering, transferring, and analyzing artifacts is slow.
- LLM-only solutions hallucinate root causes when they reason directly over raw artifacts.

The platform must collapse the time-to-first-hypothesis from hours to minutes while keeping the underlying analysis deterministic, repeatable, and auditable.

## 4. Vision

A diagnostic platform where:

- Any alert, incident workflow, or scheduled health check can trigger a full JVM forensic analysis.
- Heavy lifting is done by deterministic analyzers (Skills), not by an LLM.
- An Agent layer orchestrates investigations, synthesizes Findings, and produces an executive RCA summary with linked evidence.
- Integrations (S3, Kubernetes, Prometheus, Grafana, Slack, Jira, profiler execution) are exposed as well-typed MCP tools.
- All Findings are normalized into a common schema so they are searchable, comparable across incidents, and feed long-term regression detection.

## 5. AIOps Platform Context

JDPP is one module within a broader AIOps platform. It owns JVM profiling (PROF-01..07) and exposes its capabilities through typed contracts to sibling modules — ORCH-XX (orchestration), SREM-XX (remote execution), OBS-XX (observability), RCA-XX (root-cause analysis), CODE-XX (source lookup), FIX-XX (PR authoring), CHNG-XX (change management), and SOP-XX (runbooks). See [12-aiops-integration-contracts.md](../architecture/12-aiops-integration-contracts.md) for the full contract surface.

![AIOps integration overview](../architecture/diagrams/aiops-integration-overview.mmd)

Four architecture invariants govern how JDPP integrates with the rest of the platform (per SPEC §1.3 and `CLAUDE.md` § Architecture invariants):

1. **Findings-only.** The agent harness never sees raw artifact bytes. Skills are the single boundary at which bytes become structured Findings; all downstream reasoning (agent, RCA-XX, CODE-XX) consumes Findings only.
2. **Deterministic vs AI-driven boundary.** Evidence is deterministic (Skills); interpretation is AI-driven (agent harness). The two layers are wired together but never blurred — a Skill never calls an LLM, and the agent never re-derives evidence.
3. **Tool-mediated side effects.** Every external interaction — capture (SREM-XX), source lookup (CODE-XX), PR authoring (FIX-XX), change submission (CHNG-XX), Slack delivery — goes through an MCP tool with explicit authorization and audit-log emission. JDPP itself takes no side-effecting action outside the MCP surface.
4. **Human-in-the-loop for production mutations.** Nothing destructive runs without an explicit approval recorded in the audit log. PROF-06 produces comment-only PRs through MVP/Q1/Q2; CHNG-XX-gated auto-mutation is Q3 post-MVP (see [05-enterprise-roadmap.md](05-enterprise-roadmap.md)).

These invariants are restated in §1 of each architecture leaf doc ([10-jvm-skills-catalog.md](../architecture/10-jvm-skills-catalog.md), [11-prof-workflows.md](../architecture/11-prof-workflows.md), [12-aiops-integration-contracts.md](../architecture/12-aiops-integration-contracts.md), [13-prof-edge-cases.md](../architecture/13-prof-edge-cases.md)) so they cannot drift.

## 6. Target Users

The primary user is the on-call SRE who receives an alert. Secondary users include performance engineers running scheduled health analyses, application owners reviewing post-incident RCAs, platform engineers wiring new clusters into the system, and security/compliance reviewers auditing artifact handling. User personas are detailed in `03-user-personas-stories.md`.

## 7. Goals

The platform should reduce mean time to hypothesis (MTTH) for JVM incidents from hours to under five minutes for cached/known patterns and under thirty minutes for novel large-heap analyses. It should make every analysis fully reproducible from the same artifact set, eliminate dependence on a single JVM-expert on-call, and produce normalized Findings that accumulate institutional knowledge over time. It must remain safe by construction: the AI assists investigation and never executes destructive actions without human approval.

## 8. Non-Goals (for v1)

The platform is not a JVM agent that runs inside customer applications, not a live profiler attached to production processes (initial scope reads artifacts after the fact), not an APM replacement for Datadog/New Relic/Dynatrace, and not a general-purpose LLM chatbot. It does not automatically execute remediation in production; remediation actions are surfaced as recommendations and gated behind explicit human approval.

## 9. Success Metrics

Adoption (incident coverage) is measured by the share of JVM-related Sev-1/Sev-2 incidents that have an automatically attached JDPP report at triage time (target: 90% within six months of GA). Quality is measured by SRE-rated usefulness of the top-three hypotheses on each report (target: ≥80% rated "useful" or "correct"). Speed is measured by the p50/p95 time-to-first-hypothesis — MTTH — (targets: 2 min / 10 min for non-heap workloads; 15 min / 45 min for heap-dump workloads up to 32 GB). Reliability is measured by analyzer success rate excluding corrupted inputs (target: ≥99%). Cost is measured by average cost-per-analysis (target: under $0.50 amortized for non-heap analyses, under $3 for heap analyses up to 32 GB).

## 10. High-Level Capabilities

The platform offers automatic ingestion of artifacts from S3-compatible storage; deterministic analysis of thread dumps (deadlocks, contention, thread states), heap dumps (dominator trees, leak suspects, retained sizes), JFR recordings (CPU samples, allocation profiles, safepoint events), GC logs (pause distribution, throughput, generation sizing), and flamegraph / async-profiler outputs; AI-driven orchestration that decides which analyzers to run, in what order, and how to synthesize their outputs; a normalized Findings schema for cross-incident search and regression detection; integration with Prometheus/Grafana alerts, Kubernetes APIs, Slack, and Jira; and a human-in-the-loop approval gate for any remediation that touches production.

## 11. Constraints

The platform must run on Kubernetes, support multi-cluster deployment, target S3-compatible storage, produce deterministic and repeatable analyses, treat the LLM as an assistant (never a sole source of truth for root cause), accommodate heap dumps in the tens of gigabytes, support asynchronous long-running analyses, and remain extensible to new artifact types and new analyzers without redeploying the agent layer.

## 12. Out-of-Scope Risks (acknowledged)

Heap-dump analysis on extremely large dumps (>64 GB) may exceed practical single-node memory limits and require sampled or streaming analysis; the initial release handles this with a documented size cap and a clear fallback path. LLM-driven hypothesis generation must be constrained by retrieval-augmented evidence to avoid hallucinated root causes; the architecture enforces this via the **Findings-only** reasoning contract described in §5 above and in `docs/architecture/02-component-responsibilities.md`.

## 13. Document Map

This PRD is one of six PRD documents, complemented by the architecture leaf docs listed below.

### 13.1 PRDs

| File | Purpose |
|---|---|
| [01-functional-requirements.md](01-functional-requirements.md) | PROF-01..07 functional requirements + legacy FR-x.y prose, with Appendix A traceability matrix. |
| [02-non-functional-requirements.md](02-non-functional-requirements.md) | Performance, scalability, security, compliance targets; §11 carries the NFR-G-01..07 PROF-05 guardrails. |
| [03-user-personas-stories.md](03-user-personas-stories.md) | Personas and user stories; §F covers cross-module AIOps stories. |
| [04-mvp-scope.md](04-mvp-scope.md) | PROF-XX-anchored MVP scope, out-of-scope deferrals, and 12-week plan. |
| [05-enterprise-roadmap.md](05-enterprise-roadmap.md) | Post-MVP Skill catalog rollout (Q1/Q2/Q3/Future) and phased enterprise evolution. |

### 13.2 Architecture leaf docs (referenced from PRDs)

| File | Purpose |
|---|---|
| [10-jvm-skills-catalog.md](../architecture/10-jvm-skills-catalog.md) | 32-Skill catalog (THR/HEAP/JFR/FLM/GC/XC) with HEAP-02 worked example; MAT-coverage column on heap Skills. |
| [11-prof-workflows.md](../architecture/11-prof-workflows.md) | W-PROF-01..07 + W-INC-01 composite, with W-PROF-01 worked end-to-end including F1..F9 failure paths. |
| [12-aiops-integration-contracts.md](../architecture/12-aiops-integration-contracts.md) | 8 contracts (C-ORCH/SREM/OBS/RCA/CODE/FIX/CHNG/SOP) with C-SREM worked (Op-1..Op-5). |
| [13-prof-edge-cases.md](../architecture/13-prof-edge-cases.md) | 39 edge cases (EC-A/C/N/G/I/R/T) with EC-C-04 (OOMKilled) worked example. |

### 13.3 Diagrams

15 Mermaid diagrams live in [`docs/architecture/diagrams/`](../architecture/diagrams/) and are embedded throughout the architecture leaf docs and this overview (D-11). See `diagrams/README.md` for the per-diagram index.
