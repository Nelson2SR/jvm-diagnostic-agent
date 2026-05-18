# PRD 05 — Enterprise Evolution Roadmap

This document describes how JDPP evolves from the 12-week MVP into an enterprise-scale platform. Phases are sized roughly by quarter and are designed to be independently shippable.

## Phase 2 — Operational Maturity (Q2, ~3 months post-MVP)

Phase 2 focuses on the gaps that block broad adoption inside the company. We add scheduled health analysis (FR-5.3) so performance engineers get weekly digests across their fleets. We add Jira integration (FR-4.6) so RCAs flow into the existing ticketing workflow. We add PagerDuty / Opsgenie incident linkage so JDPP reports land directly in incident timelines. We add PDF reports (FR-7.1 fully). We implement free-form conversational follow-up (FR-3.5 fully) gated behind the same findings-only reasoning contract. We add the pattern library editor UI (FR-6.3) so Marcus can register patterns without a code change. We add flamegraph diffing against baselines (FR-2.5 extension). We harden chaos and SLO compliance: control plane availability 99.9%, monthly chaos drill cadence.

## Phase 3 — Multi-Cluster & Multi-Region (Q3)

Phase 3 makes JDPP genuinely multi-cluster (NFR-2.3). A single control plane brokers work across N clusters with regional-affinity worker pools. We move the queue backbone from NATS JetStream to Kafka (or keep NATS with a clustered + mirroring topology — decision point at the start of Phase 3 based on Phase-2 volume data). We add regional findings stores with cross-region read federation. We add data-residency controls (NFR-6.2): per-tenant region pinning enforced from trigger to storage. We add on-demand profiler capture (FR-4.7) with the second-human approval gate (NFR-5.7) wired through Slack. We add the right-to-erasure workflow (NFR-6.3) with a verifiable deletion attestation. We add physical-isolation tenancy for regulated tenants (dedicated node pools, dedicated worker pools, dedicated LLM gateway). We add a self-service tenant admin UI for Sam.

## Phase 4 — Knowledge Compounding (Q4)

Phase 4 turns JDPP into a learning system. We introduce a regression-detection layer that correlates findings across deployments: if the same service starts surfacing a new finding kind after a deploy, JDPP raises a deployment-anomaly signal back into Prometheus/Grafana. We build a service-level health profile that fuses scheduled-analysis findings into a per-service "JVM health score" trended over time. We harden the pattern library with crowdsourced patterns: any investigator can propose a pattern; pattern proposals carry replay-fixtures and are auto-validated against the fixture base. We add cross-incident similarity search powered by a findings embedding model (embedding the *findings*, never the raw artifacts — preserving NFR-5.2). We open a read-only API for downstream consumers (incident-review tooling, SLO platforms) so JDPP findings flow into the broader SRE data fabric.

## Phase 5 — Beyond JVM (Year 2+)

Phase 5 extends the architecture beyond JVM artifacts (NFR-9.2). The Skill and MCP contracts are already runtime-agnostic. We add Go pprof Skills, .NET dump Skills, and Linux perf-trace Skills. We add Kubernetes-native artifact types (cAdvisor snapshots, node-exporter detail dumps). The agent reasoning contract is unchanged: it still reasons only over normalized findings. The MVP/Phase-2 effort to produce a strong findings schema pays compounding dividends here.

## 1. Cross-Phase Themes

### Cost discipline
LLM cost is the largest variable in the per-analysis budget. We bound it by retrieval-over-findings (already enforced from MVP), per-investigation token caps, and aggressive caching of pattern-matched investigations. Each phase ships a "cost-per-analysis" dashboard improvement.

### Security and compliance
Phase 2 closes audit-log coverage gaps. Phase 3 ships the data-residency and right-to-erasure controls. Phase 4 ships the SOC 2-friendly attestation export. Phase 5 extends DLP rules to the new artifact types.

### Observability
Phase 2 expands dashboards and adds SLO burn rate alerts on the control plane itself. Phase 3 adds cross-cluster fleet views. Phase 4 adds the JVM-health-score trend dashboards.

### Extensibility
Every phase adds new Skills and new MCP tools without modifying the agent runtime, validating the architectural bet behind the hybrid design.

## 2. Phase Exit Criteria (summary)

Phase 2 exit: 60% of in-scope JVM Sev-1/Sev-2 incidents have an auto-attached JDPP report at triage time, p50 MTTH on non-heap workloads is ≤ 3 minutes, monthly chaos drill passes, Jira/PagerDuty integrations in production.

Phase 3 exit: JDPP runs in at least three clusters across two regions, data residency enforced and audited, on-demand profiler capture in use with documented approval traces, regulated-tenant physical isolation available.

Phase 4 exit: regression-detection signal in production for at least two services, pattern library has at least 50 patterns, cross-incident similarity search delivers useful results on the historical dataset.

Phase 5 exit: at least one non-JVM artifact type live in production with full feature parity (analyzers, agent reports, MCP tools).

## 3. Roadmap as Reductions of Risk

Each phase removes a specific class of risk: Phase 2 removes operational risk (gaps that block adoption), Phase 3 removes scale-out risk (multi-cluster, multi-region), Phase 4 removes "value-decay risk" (the platform becoming a one-shot summarizer rather than a learning system), Phase 5 removes platform-singleton risk (JDPP being tied to one runtime). The MVP was about removing architectural risk; phases 2–5 are about removing the risks that follow.
