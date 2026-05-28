# PRD 04 — MVP Scope & Roadmap

## 1. MVP Mission

Prove, in 12 weeks, that the hybrid Agent + Skills + MCP architecture can turn a JVM-related Prometheus alert into a useful, grounded RCA report in under five minutes for the top three incident archetypes — *thread deadlock*, *memory leak*, and *GC storm* — on a single Kubernetes cluster.

The MVP is deliberately narrow. It exists to retire risk on the three components most likely to be wrong: (1) findings normalization, (2) the agent's discipline in reasoning only over findings, and (3) the worker pool's handling of large heap dumps.

## 2. In-Scope (MVP)

### 2.1 Triggers
- Alertmanager webhook → investigation.
- Manual investigation via CLI with an S3 prefix.

### 2.2 Analyzers (Skills) — minimum viable set
- Thread dump analyzer (FR-2.1) with deadlock + blocked-cluster detection.
- Heap dump analyzer (FR-2.2) with dominator tree + top-N retainers + classloader leak detector. Hard cap: 32 GB heap dumps.
- JFR analyzer (FR-2.3) limited to CPU sample profile + GC pause events + allocation profile.
- GC log analyzer (FR-2.4) for G1 and ZGC.
- Flamegraph analyzer (FR-2.5) — collapsed-stack only.
- Cross-artifact correlation (FR-2.6) restricted to time-window grouping (full graph correlation is post-MVP).

### 2.3 Agent
- Plan-and-dispatch orchestration (FR-3.1).
- Hypothesis generation (FR-3.2) constrained to the *findings-only* contract.
- RCA summarization (FR-3.3) in Markdown.
- Remediation recommendations (FR-3.4) as text only; remediation execution is post-MVP.
- Conversational follow-up (FR-3.5) limited to a small set of templated questions (post-MVP for free-form Q&A).

### 2.4 MCP Tools
- S3 read (FR-4.1).
- Kubernetes read-only (FR-4.2 minus the artifact-capture mutation).
- Prometheus query (FR-4.3).
- Slack post + threaded reply (FR-4.5).

### 2.5 Multi-tenancy
- Two tenants (one internal pilot, one early-adopter team). Strong logical isolation by namespace and IAM. No physical isolation in MVP.

### 2.6 Reports
- Markdown + HTML; PDF post-MVP.
- Delivered into Slack thread + accessible by URL in the JDPP web UI.

### 2.7 Observability
- Prometheus metrics for trigger counts, analyzer durations, agent step counts, LLM token usage.
- W3C tracing on the orchestrator.
- A single built-in Grafana dashboard.

## 3. Out-of-Scope (MVP)

Multi-cluster operation; on-demand profiler capture; Jira integration; PDF reports; PagerDuty/Opsgenie linkage; pattern library editor UI; flamegraph diffing; scheduled health analysis; physical tenant isolation; full RBAC UI (config-file based for MVP); right-to-erasure tooling (manual ops process for MVP); non-JVM artifact types.

## 4. 12-Week Plan

### Weeks 1–2: Foundations
Provision the control plane Kubernetes namespace, the queue backbone (NATS JetStream or Redis Streams — see `docs/architecture/05-technology-stack.md`), the findings store (MySQL 8.0+ + OpenSearch), the n8n orchestrator + `workflow_state` schema, and the artifact-metadata schema. Define the Skill contract (gRPC + protobuf) and the MCP tool contract. Wire OIDC + workload identity. Ship a "hello-world" Skill and a "hello-world" MCP tool end-to-end.

### Weeks 3–5: Skills v1
Implement the thread dump, GC log, and JFR analyzers as Skills running in a worker pool. Ship a deterministic fixture suite per Skill. Validate normalized Finding payloads. Add the flamegraph collapsed-stack analyzer.

### Weeks 6–8: Heap dump analyzer
Implement the heap dump analyzer as a Skill running on the high-memory worker pool. Use a streaming/segmented approach for hprof parsing. Validate against fixtures from 256 MB up to 32 GB. Wire queue backpressure and the per-tenant heap-dump quota.

### Weeks 9–10: Agent + orchestrator
Implement the plan-and-dispatch agent runtime with the findings-only reasoning contract. Wire the LLM gateway with token budget enforcement. Implement Slack delivery, the Markdown/HTML renderer, and the basic Grafana dashboard.

### Week 11: Hardening
Soak tests on synthetic incident bundles. Chaos drills against the worker pool and queue. Tenant isolation validation. Security review (Dana).

### Week 12: Pilot
Run JDPP against the internal pilot tenant in dry-run mode (no Slack delivery, results in UI only) for one week, then enable Slack delivery. Collect MTTH and hypothesis-quality metrics against the success criteria.

## 5. MVP Success Criteria

End-to-end demos on three reference incidents — *thread deadlock*, *memory leak (classloader retention)*, *G1 GC storm under sustained load* — produce reports whose top hypothesis matches the seeded root cause in at least 8 out of 10 synthetic runs per scenario. Heap dump analyzer completes on a 32 GB fixture in under 45 minutes p95. p50 time-to-first-hypothesis on non-heap workloads is under 5 minutes during the pilot week. Zero raw artifact bytes appear in LLM call traces (verified by audit log inspection). Pilot tenant users (Priya + Marcus equivalents) rate the report useful or correct on ≥70% of investigations.

## 6. Known MVP Limits

The pattern library is hand-seeded with ≤10 patterns by Marcus and friends; there is no editor UI. Conversational follow-up is templated; free-form Q&A waits for Phase 2. Cross-artifact correlation is time-window-only; graph-based correlation waits for Phase 2. Heap dumps over 32 GB are explicitly rejected with a documented error — not silently degraded.

## 7. Risk Register (MVP)

The highest-risk MVP item is the heap dump worker's behavior on large dumps: parsing approach, memory footprint, and pod sizing. We mitigate with early heap-dump fixtures (week 4 onward, in parallel with Skill v1 work) and a documented fallback to a sampled / sketch-only path. The second-highest risk is agent "hypothesis drift" — the LLM proposing root causes not supported by findings. We mitigate with the findings-only contract enforced at the agent runtime layer plus golden-trace regression tests on every agent prompt change. The third-highest risk is queue-backbone choice; we pick NATS JetStream for MVP with a documented exit ramp to Kafka/Pulsar at enterprise scale.

## 8. Exit Gate to Phase 2 (post-MVP)

MVP exit requires meeting the success criteria above, a clean security review sign-off (Dana), and a stable two-week pilot with no Sev-1 platform incidents. Once cleared, Phase 2 begins per `05-enterprise-roadmap.md`.
