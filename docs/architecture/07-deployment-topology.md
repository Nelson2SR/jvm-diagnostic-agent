# Architecture 07 — Deployment Topology

This document covers Kubernetes deployment topology, multi-cluster operation, scaling, and the operational footprint of each component. It answers questions 7 ("how should heap dump analysis scale operationally?") and pieces of 9 ("production-grade architecture").

## 1. Logical Topology

JDPP runs as a **control plane** plus **regional/cluster-local worker pools** plus **MCP tool servers**. The control plane runs in a single "home" cluster (MVP) or replicates across two regions (Phase 3+). Worker pools and MCP tool servers run in every cluster where artifact analysis happens.

```
                  Region us-east-2 (home)
   ┌──────────────────────────────────────────────────────┐
   │   Control Plane Namespace (jdpp-system)              │
   │   • api-gateway                                      │
   │   • orchestrator (n8n + workflow_state resumer svc)  │
   │   • n8n control nodes (corporate-shared or in-cluster)│
   │   • findings-store-svc (MySQL + outbox)              │
   │   • opensearch                                       │
   │   • report-renderer                                  │
   │   • agent-runtime + llm-gateway                      │
   │   • webui                                            │
   └──────────────────────────────────────────────────────┘
                            │
                            │ NATS JetStream (or Kafka)
                            ▼
   ┌──────────────────────────────────────────────────────┐
   │   Worker Namespace (jdpp-workers)                    │
   │   • cpu-light pool (thread, gc-log, flamegraph)      │
   │   • memory-heavy pool (heap)                         │
   │   • jfr pool                                         │
   └──────────────────────────────────────────────────────┘

                  Region us-west-2 (additional)
   ┌──────────────────────────────────────────────────────┐
   │   Worker Namespace + local MCP tools                 │
   │   No control plane; brokered via JetStream mirror    │
   └──────────────────────────────────────────────────────┘
```

## 2. Namespaces

Three Kubernetes namespaces structure the deployment.

`jdpp-system` houses the control plane: api-gateway, orchestrator (n8n + workflow_state resumer), agent-runtime, llm-gateway, findings-store-svc, report-renderer, webui, plus the MySQL primary (or a managed equivalent) and the OpenSearch cluster. n8n itself may run as a shared corporate instance or in-cluster, depending on environment policy.

`jdpp-workers` houses Skill worker pools. Each pool is its own Deployment with a distinct node selector and HPA. Network policies restrict ingress to NATS endpoints and S3 only.

`jdpp-mcp` houses MCP tool servers. Each tool is its own Deployment with its own ServiceAccount and credential set. Network policies allow egress only to the tool's specific upstream (k8s API, Prometheus, Slack, etc.).

For multi-tenancy at strong isolation (Phase 3), regulated tenants get dedicated copies of `jdpp-workers` and `jdpp-mcp` in their own namespaces or even their own clusters.

## 3. Node Pools

The platform requires three Kubernetes node pools beyond the control plane defaults.

The **cpu-light pool** runs general-purpose nodes (e.g., 8 vCPU / 32 GB) and hosts the control plane plus cpu-light Skill workers. Standard autoscaler settings.

The **memory-heavy pool** runs high-memory nodes (e.g., 16 vCPU / 128 GB or 32 vCPU / 256 GB) tainted with `jdpp/pool=memory-heavy:NoSchedule`. Only heap-dump Skill pods (and explicit JFR-large pods) tolerate the taint. Node autoscaler scales this pool conservatively (warm minimum to absorb burst, scale-down has a long stabilization window to avoid cold starts).

The **mcp-egress pool** (Phase 3+) hosts MCP tool servers that need controlled egress to external SaaS (Slack, Jira). These nodes route through a dedicated NAT gateway with strict egress allowlists.

## 4. Heap Dump Scaling (Question 7, in detail)

Heap dump analysis is the platform's most operationally interesting load. The design assumes hprof files of 4–32 GB and a hard cap at 32 GB in MVP.

**Approach.** The heap-dump Skill streams the hprof file from S3 in segments (the HPROF format is record-oriented and streamable) and builds the dominator tree using a disk-backed structure (e.g., a memory-mapped graph with on-disk overflow at ~80% of pod memory). Top-N retainers are computed during a second streaming pass. Leak suspects use Eclipse-MAT-style heuristics. Output is streamed as Findings (top retainers first, leak suspects last).

**Pod sizing.** Heap-dump pods request `memory: 64Gi, cpu: 8` by default; scale up to `memory: 128Gi, cpu: 16` for >16 GB hprof files (sizing selected at workflow start based on object size from `s3.head`).

**Pool sizing.** Warm minimum 2 pods per region; HPA target 70% pool utilization; max replicas bounded by node pool budget. A queue-depth-based HPA (KEDA on NATS JetStream consumer pending count) drives scale-up; CPU-based HPA is a backstop.

**Concurrency control.** Each pod handles at most one heap-dump at a time (in-pod parallelism is reserved for the parsing work). The NATS consumer pull config enforces this — `MaxAckPending=1` per pod.

**Tenant quota.** Per-tenant max concurrent heap-dumps default to 2. Configurable per-tenant in the admin API. Tenants above quota queue with a documented max-wait, then either degrade to sampled analysis (smaller subset of analyses, marked `sampled=true`) or reject with retry-after.

**Failure handling.** Worker crash → the job is redelivered by NATS JetStream to a different pod, which reads the last heartbeat row from `workflow_state.skill_heartbeats` and resumes from that segment. Out-of-memory in the segmented parser → the workflow drops to sampled mode and re-runs with reduced scope, producing a partial report flagged as such.

**Large heap (>32 GB) handling.** MVP rejects with a structured error. Phase 2 introduces a "sketch-only" Skill that produces approximate top-retainers via reservoir sampling, with explicit `approximate=true` on Findings.

## 5. Other Pool Scaling

The **cpu-light pool** scales aggressively (HPA on queue depth, low stabilization). Each pod handles up to 8 concurrent activities. Cold starts are fast.

The **JFR pool** scales by queue depth + an I/O-bandwidth-aware HPA (custom metric). Pods are medium-sized (4 vCPU, 16 GB) and disk-cached for hot JFR files.

The **control plane** scales independently per service. The orchestrator (n8n + workflow_state resumer) and agent-runtime are stateless; HPA on CPU. The findings-store-svc scales horizontally for read; MySQL handles writes with read replicas. The LLM gateway scales on request rate.

## 6. Multi-Cluster Topology (Phase 3)

A single control plane in a "home region" brokers work across multiple clusters. The mechanism: the orchestrator dispatches Skill jobs to per-cluster NATS subjects. Each remote cluster runs its own worker pool subscribed to those subjects via a regional NATS leaf node. NATS/Kafka mirroring keeps trigger ingestion regional.

Data residency is enforced by tenant configuration: a tenant's investigations are pinned to a region; the orchestrator refuses to dispatch Skills outside that region. Findings store and report storage have regional replicas; cross-region read is opt-in via an admin policy.

Failover: control-plane home region failure triggers DNS-level failover to a warm standby control plane in a second region (Phase 3 SLO). MySQL replication (semi-sync to a standby in the failover region) preserves workflow state in `workflow_state`; on failover, the workflow_state resumer re-triggers in-flight investigations from the last checkpoint.

## 7. Storage Topology

MySQL runs as a managed Amazon RDS / Cloud SQL for MySQL / Aurora MySQL instance per region (or on-prem MySQL for self-hosted), with read replicas for the findings-store-svc reads and the audit query path. OpenSearch runs as a managed cluster (Amazon OpenSearch / OpenSearch Service) sized for the indexing rate from the outbox dispatcher.

Rendered reports go to S3 under `s3://jdpp-reports/<tenant>/<year>/<investigation_id>/` with lifecycle policies to expire intermediate renders after 30 days while retaining the canonical Markdown indefinitely.

## 8. Networking & Service Mesh

We use **Istio** (or Linkerd for smaller deployments) for mTLS, traffic policy, and observability between services. The mesh is mandatory for control-plane components and worker pools. MCP tool servers run inside the mesh with strict egress policies.

External ingress lands on Envoy (the api-gateway), which terminates TLS, validates OIDC, applies RBAC, and forwards to the orchestrator/findings-store-svc/agent-runtime as needed.

Egress: workers reach S3 via VPC endpoints (no internet egress). The llm-gateway reaches the LLM provider via a private link or a tenant-scoped egress NAT — its hostname allowlist is enforced at the egress proxy.

## 9. Resource Footprint Snapshot (MVP)

A baseline MVP deployment for ~50 investigations/day looks like:

Control plane: ~6 pods total, ~10 vCPU / 24 GB requested, plus a MySQL instance (~4 vCPU / 16 GB) and a 3-node OpenSearch cluster.

CPU-light pool: HPA min 2 / max 20 pods, each 2 vCPU / 4 GB.

Heap-dump pool: warm min 2 / max 8 pods, each 8 vCPU / 64 GB on memory-heavy nodes (2 dedicated nodes at minimum, 8 at peak).

JFR pool: HPA min 2 / max 10 pods, each 4 vCPU / 16 GB.

MCP tools: ~10 small pods, ~1 vCPU / 1 GB each.

At enterprise scale (Phase 3+, multi-region, 1000s of investigations/day), the heap-dump pool dominates the bill; the rest scales sub-linearly.

## 10. Deployment Pipeline

Helm charts under `deploy/helm/` are deployed by Argo CD per environment overlay. Control-plane changes use Argo Rollouts for canary/blue-green. Worker pool updates use rolling updates with PDBs that keep at least 50% of each pool available. Skill version pinning at the workflow level means a Skill image rollout does not retroactively affect in-flight investigations.

Cluster onboarding (Sam's user story US-D1) is one Helm release `jdpp-worker-pool` per cluster, plus a tenant config entry registering the cluster's worker pools as eligible task-queue destinations.

## 11. Capacity Planning Dashboard

A Grafana dashboard surfaces, per cluster and per tenant: queue depth, worker utilization, p95 Skill latency by kind, heap-dump pool free memory headroom, autoscaler decisions, cost-per-day estimate. Sam reviews this weekly. The platform team gets SLO burn-rate alerts on the control plane's own SLOs.
