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
- An Agent layer orchestrates investigations, synthesizes findings, and produces an executive RCA summary with linked evidence.
- Integrations (S3, Kubernetes, Prometheus, Grafana, Slack, Jira, profiler execution) are exposed as well-typed MCP tools.
- All findings are normalized into a common schema so they are searchable, comparable across incidents, and feed long-term regression detection.

## 5. Target Users

The primary user is the on-call SRE who receives an alert. Secondary users include performance engineers running scheduled health analyses, application owners reviewing post-incident RCAs, platform engineers wiring new clusters into the system, and security/compliance reviewers auditing artifact handling. User personas are detailed in `03-user-personas-stories.md`.

## 6. Goals

The platform should reduce mean time to hypothesis (MTTH) for JVM incidents from hours to under five minutes for cached/known patterns and under thirty minutes for novel large-heap analyses. It should make every analysis fully reproducible from the same artifact set, eliminate dependence on a single JVM-expert on-call, and produce normalized findings that accumulate institutional knowledge over time. It must remain safe by construction: the AI assists investigation and never executes destructive actions without human approval.

## 7. Non-Goals (for v1)

The platform is not a JVM agent that runs inside customer applications, not a live profiler attached to production processes (initial scope reads artifacts after the fact), not an APM replacement for Datadog/New Relic/Dynatrace, and not a general-purpose LLM chatbot. It does not automatically execute remediation in production; remediation actions are surfaced as recommendations and gated behind explicit human approval.

## 8. Success Metrics

Adoption is measured by the share of JVM-related Sev-1/Sev-2 incidents that have an automatically attached JDPP report at triage time (target: 90% within six months of GA). Quality is measured by SRE-rated usefulness of the top-three hypotheses on each report (target: ≥80% rated "useful" or "correct"). Speed is measured by the p50/p95 time-to-first-hypothesis (targets: 2 min / 10 min for non-heap workloads; 15 min / 45 min for heap-dump workloads up to 32 GB). Reliability is measured by analyzer success rate excluding corrupted inputs (target: ≥99%). Cost is measured by average cost-per-analysis (target: under $0.50 amortized for non-heap analyses, under $3 for heap analyses up to 32 GB).

## 9. High-Level Capabilities

The platform offers automatic ingestion of artifacts from S3-compatible storage; deterministic analysis of thread dumps (deadlocks, contention, thread states), heap dumps (dominator trees, leak suspects, retained sizes), JFR recordings (CPU samples, allocation profiles, safepoint events), GC logs (pause distribution, throughput, generation sizing), and flamegraph / async-profiler outputs; AI-driven orchestration that decides which analyzers to run, in what order, and how to synthesize their outputs; a normalized findings schema for cross-incident search and regression detection; integration with Prometheus/Grafana alerts, Kubernetes APIs, Slack, and Jira; and a human-in-the-loop approval gate for any remediation that touches production.

## 10. Constraints

The platform must run on Kubernetes, support multi-cluster deployment, target S3-compatible storage, produce deterministic and repeatable analyses, treat the LLM as an assistant (never a sole source of truth for root cause), accommodate heap dumps in the tens of gigabytes, support asynchronous long-running analyses, and remain extensible to new artifact types and new analyzers without redeploying the agent layer.

## 11. Out-of-Scope Risks (acknowledged)

Heap-dump analysis on extremely large dumps (>64 GB) may exceed practical single-node memory limits and require sampled or streaming analysis; the initial release handles this with a documented size cap and a clear fallback path. LLM-driven hypothesis generation must be constrained by retrieval-augmented evidence to avoid hallucinated root causes; the architecture enforces this via a "findings-only" reasoning contract described in `docs/architecture/02-component-responsibilities.md`.

## 12. Document Map

This PRD is one of six. `01-functional-requirements.md` enumerates concrete features and analyzer behaviors. `02-non-functional-requirements.md` covers performance, scalability, security, and compliance targets. `03-user-personas-stories.md` describes the people who use the platform and their workflows. `04-mvp-scope.md` defines the minimum viable release. `05-enterprise-roadmap.md` sketches the evolution from MVP to enterprise-scale.
