# PRD 02 — Non-Functional Requirements

This document captures performance, scalability, reliability, security, compliance, and operational targets. Each item is tagged NFR-x.y for traceability.

## 1. Performance

**NFR-1.1 Time-to-first-hypothesis.** For non-heap workloads (thread dump + GC log + JFR ≤ 200 MB), p50 ≤ 2 minutes and p95 ≤ 10 minutes from trigger to delivered report. For heap dumps up to 32 GB, p50 ≤ 15 minutes and p95 ≤ 45 minutes.

**NFR-1.2 Analyzer throughput.** The platform must sustain at least 100 concurrent non-heap analyses per cluster (per region) and at least 8 concurrent large-heap analyses without degrading p95 latency by more than 25%.

**NFR-1.3 Agent step latency.** Agent reasoning steps (excluding analyzer execution) must average ≤ 4 seconds per step at p95. Total agent overhead per investigation must be ≤ 20% of end-to-end latency.

## 2. Scalability

**NFR-2.1 Horizontal scaling.** Skill workers, MCP servers, and agent runners all scale horizontally. Adding a worker pod must increase capacity linearly within the worker pool's resource class.

**NFR-2.2 Heap dump scaling.** Heap dump workers are a dedicated pool with high-memory node selectors. The pool autoscales by queue depth, capped by a per-tenant quota and a cluster-wide budget.

**NFR-2.3 Multi-cluster.** A single JDPP control plane manages analyses across multiple Kubernetes clusters. Worker pools live in each cluster; the control plane brokers work via an event/queue backbone with regional affinity.

**NFR-2.4 Storage scale.** Findings and reports scale to ≥ 10 million findings and ≥ 100k reports per tenant per year with search latency p95 ≤ 2 seconds on indexed fields.

## 3. Reliability & Availability

**NFR-3.1 Control plane availability.** Control plane SLO: 99.9% monthly. Worker pools degrade gracefully — a worker pool outage queues work, never loses it.

**NFR-3.2 At-least-once execution.** Every triggered investigation is at-least-once: the orchestrator's checkpoints make a re-run from any failed step idempotent.

**NFR-3.3 Backpressure.** Queues are bounded; over-quota requests get queued with a documented max wait, then either rejected with retry hints or downgraded to a sampled analysis path.

**NFR-3.4 Determinism.** Given the same artifact set + skill version + analyzer config, an analysis produces the same findings on every re-run (modulo timestamps and IDs). Skill versions are pinned per investigation and recorded in the report.

## 4. Cost Efficiency

**NFR-4.1 Cost-per-analysis targets.** Average cost-per-analysis: ≤ $0.50 for non-heap analyses, ≤ $3.00 for heap analyses up to 32 GB, including LLM, compute, and storage amortization.

**NFR-4.2 LLM cost discipline.** Agent reasoning uses retrieval over findings, not raw artifacts. Raw artifact bytes are never sent to the LLM. Prompt context is bounded by a per-investigation token budget; long-context expansions are explicit and logged.

**NFR-4.3 Caching.** Identical artifacts (by content hash) reuse prior analyzer output. The pattern library short-circuits known-pattern investigations.

## 5. Security

**NFR-5.1 Artifact handling.** Artifacts may contain PII or secrets in stack traces or strings. The platform must (a) never persist raw artifact bytes outside the customer-owned S3, (b) redact known secret patterns from findings text, and (c) honor a per-tenant DLP policy.

**NFR-5.2 Network egress.** Worker pods that process artifacts must run with no egress to the public internet except via an allowlisted proxy. The LLM call is the only external network dependency for the agent layer and runs through a tenant-scoped gateway.

**NFR-5.3 Credential isolation.** Each MCP tool runs with credentials scoped to a single tenant; cross-tenant credential reuse is prohibited and enforced by IAM policy.

**NFR-5.4 Tenant isolation.** Strong logical isolation: per-tenant namespaces, network policies, queues, IAM roles, and storage prefixes. Optionally strong physical isolation (dedicated node pools) for regulated tenants.

**NFR-5.5 Authentication.** All human interactions are authenticated via OIDC against the org IdP. Service-to-service auth uses short-lived workload identities (e.g., SPIFFE/SPIRE or cloud workload identity).

**NFR-5.6 Authorization.** RBAC per FR-8.2 is enforced at the API gateway and re-verified at the orchestrator. MCP tool calls are authorized at the tool boundary.

**NFR-5.7 Approval gates.** Any MCP tool that mutates production (profiler trigger, restart, scale-up) requires a second-human approval recorded in the audit log.

## 6. Compliance & Audit

**NFR-6.1 Audit log retention.** Append-only audit log of agent decisions, tool calls, approvals, report deliveries. Retention configurable per tenant (default: 13 months).

**NFR-6.2 Data residency.** Findings, reports, and audit logs are stored in the tenant's designated region. Cross-region replication is opt-in.

**NFR-6.3 Right-to-erasure.** Tenant-initiated deletion removes findings, reports, audit derivatives, and references to S3 artifacts in a documented timeframe (≤ 30 days).

## 7. Observability

**NFR-7.1 Metrics.** Prometheus metrics for: investigations triggered/completed/failed by trigger type, analyzer success/failure/duration histograms, queue depths and worker utilization, LLM token usage and cost, MCP tool latency and error rates, agent step counts.

**NFR-7.2 Tracing.** Every investigation has a root trace ID. Spans cover: trigger → orchestrator step → analyzer execution → MCP tool call → LLM call → report delivery. Trace propagation via W3C TraceContext.

**NFR-7.3 Logging.** Structured JSON logs at INFO baseline. Per-tenant log volumes are capped and shipped to the tenant's log sink.

**NFR-7.4 Dashboards.** Built-in Grafana dashboards: control-plane health, analyzer fleet utilization, cost-per-tenant, top finding patterns, agent decision histograms.

**NFR-7.5 Self-diagnostics.** The platform produces a "platform health digest" daily summarizing its own performance against these NFRs.

## 8. Maintainability

**NFR-8.1 Skill versioning.** Each Skill (analyzer) is independently versioned. Investigations record the exact Skill versions used. A Skill upgrade does not retroactively change prior findings.

**NFR-8.2 Schema evolution.** The Finding schema is versioned; consumers handle forward-compatible additions. Breaking changes require a major version bump and migration tooling.

**NFR-8.3 Testability.** Each Skill ships with a deterministic fixture suite. Agent prompts ship with golden traces for regression testing. End-to-end scenarios run against canned artifact bundles.

**NFR-8.4 Documentation.** Each Skill ships with a README describing inputs, outputs, time/memory complexity, known limits, and example findings. Each MCP tool ships an OpenAPI/MCP schema and an authorization matrix.

## 9. Extensibility / Future-Proofing

**NFR-9.1 Plugin contracts.** Skill and MCP tool contracts are stable, semver'd, and language-agnostic (the platform supports JVM, Python, and Go implementations).

**NFR-9.2 Multi-runtime.** While JVM is the v1 focus, the agent and Skills architecture must permit non-JVM diagnostic types (e.g., Go pprof, .NET dumps) in future releases without redesign.

**NFR-9.3 LLM portability.** The agent layer is decoupled from any single LLM vendor. The agent uses an abstraction layer permitting swap among major providers and on-prem models.

## 10. Operational

**NFR-10.1 Deployment model.** Helm charts + Argo CD; per-environment overlays. Mandatory blue/green or progressive rollout for control-plane components.

**NFR-10.2 RTO / RPO.** Control plane RTO ≤ 30 minutes; RPO ≤ 5 minutes (findings store + audit log). Worker pools have RTO ≤ 10 minutes after node availability.

**NFR-10.3 Chaos readiness.** Quarterly chaos drills against control plane, queue backbone, and worker pools.

**NFR-10.4 Runbooks.** Each control-plane component ships with a runbook covering top failure modes and recovery steps (see `docs/architecture/09-failure-modes-anti-patterns.md`).

## 11. PROF-05 Profiling Safety Guardrails

Quantitative guardrails enforced by the PROF-05 workflow (W-PROF-05) before any profiling capture is authorized. These NFRs are normative for [PROF-05](01-functional-requirements.md#6-prof-05--profiling-safety-guardrails) and back-stop the deny/warn/allow decision tree.

![PROF-05 guardrail decision tree](../architecture/diagrams/prof05-guardrail.mmd)

**NFR-G-01 Max profile duration per capture kind.** Per-kind ceilings: thread dump 5 s; jstack-loop 30 s; JFR 30 s default / 60 s ceiling; async-profiler 30 s; heap dump bounded by the 32 GB MVP heap-size cap. JDPP rejects requests exceeding these durations with `DENY: duration_exceeded`. Cross-link: [W-PROF-05](../architecture/11-prof-workflows.md#9-w-prof-05--guardrail-enforcement-cross-cutting-stub); [EC-R-05](../architecture/13-prof-edge-cases.md) (heap-size cap).

**NFR-G-02 CPU overhead ceiling.** Default cap 5% steady-state CPU overhead on the target pod, observed via cgroup; emergency cap 10% (requires `force=true` + approved CHNG-XX proposal). Violation triggers cooperative cancel. Cross-link: [W-PROF-05](../architecture/11-prof-workflows.md#9-w-prof-05--guardrail-enforcement-cross-cutting-stub).

**NFR-G-03 Per-pod cooldown.** Default 5 minutes between captures on any given pod, doubled to 10 minutes after an OOM-mid-capture (F7) on that pod. Cross-link: [W-PROF-05](../architecture/11-prof-workflows.md#9-w-prof-05--guardrail-enforcement-cross-cutting-stub); [EC-R-01](../architecture/13-prof-edge-cases.md).

**NFR-G-04 Per-cluster concurrency cap.** MVP default = 5 concurrent captures per cluster; configurable per environment. Requests beyond the cap are rejected with `DENY: concurrency_cap`. Cross-link: [W-PROF-05](../architecture/11-prof-workflows.md#9-w-prof-05--guardrail-enforcement-cross-cutting-stub); [EC-R-02](../architecture/13-prof-edge-cases.md).

**NFR-G-05 Tenant budget.** Per-tenant daily budget N captures/day; configurable. Exhaustion produces `DENY: budget_exceeded` and an audit-logged budget event. Cross-link: [W-PROF-05](../architecture/11-prof-workflows.md#9-w-prof-05--guardrail-enforcement-cross-cutting-stub); [EC-R-03](../architecture/13-prof-edge-cases.md).

**NFR-G-06 Blast-radius rule.** Deny any capture against a pod that is the sole healthy replica of its Deployment/StatefulSet, unless `force=true` is set and an approved CHNG-XX proposal is referenced. Cross-link: [W-PROF-05](../architecture/11-prof-workflows.md#9-w-prof-05--guardrail-enforcement-cross-cutting-stub); [EC-R-04](../architecture/13-prof-edge-cases.md).

**NFR-G-07 Kill-switch SLO.** Cooperative cancel of an in-flight capture must take effect within 2 s p95 of the kill signal (F5 path). Cross-link: [W-PROF-05](../architecture/11-prof-workflows.md#9-w-prof-05--guardrail-enforcement-cross-cutting-stub).
