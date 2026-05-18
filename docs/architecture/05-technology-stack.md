# Architecture 05 — Technology Stack

This document answers question 13 of the project requirement: what technology stack to recommend, and why.

## 1. Summary Stack Table

| Concern                     | Choice                              | Rationale (one line) |
|-----------------------------|-------------------------------------|----------------------|
| Orchestration engine        | Temporal                            | Durable workflows, typed activities, mature operations. |
| Queue / event backbone      | NATS JetStream (MVP) → Kafka (P3)   | JetStream is simpler at MVP; Kafka earns its weight at multi-cluster scale. |
| Findings store (structured) | PostgreSQL                          | Rock-solid for normalized findings + RBAC + tenancy. |
| Findings store (search)     | OpenSearch                          | Free-text + structured search; trace already in many SRE stacks. |
| Object storage              | S3 / S3-compatible                  | Required by spec; supports MinIO/Ceph for on-prem. |
| LLM runtime                 | Pluggable gateway (Anthropic + others) | NFR-9.3 portability; provider-neutral abstraction. |
| Agent framework             | Custom thin runtime + MCP client    | Avoids lock-in; minimal surface; deterministic tool dispatch. |
| Skills implementation       | Java (heap/JFR), Go (others)        | Best-fit per artifact format. |
| MCP tools implementation    | Go (default), Python where libraries demand | Small, fast, easy to deploy. |
| API gateway                 | Envoy + ext_authz                   | OIDC, mTLS, request shaping; battle-tested. |
| Web UI                      | React (TypeScript) + Vite           | Standard, fast, ecosystem-friendly. |
| Reports                     | Markdown source → WeasyPrint/Chromium PDF | Reuse MD output; predictable PDFs. |
| Observability — metrics     | Prometheus + Thanos/Mimir           | Standard SRE stack; long-term storage. |
| Observability — traces      | OpenTelemetry + Tempo               | Vendor-neutral; SDKs everywhere. |
| Observability — logs        | OpenTelemetry logs + Loki/ELK       | Tenant-aware shipping. |
| Identity                    | OIDC (corporate IdP) + SPIFFE/SPIRE | Human auth + workload identity. |
| Deployment                  | Kubernetes + Helm + Argo CD         | Required by spec; GitOps. |
| Build                       | Bazel                               | Polyglot incremental builds at scale. |
| Container runtime           | Standard (containerd) on EKS/GKE/AKS or self-managed | Cloud-neutral. |
| Secrets                     | External Secrets Operator + cloud KMS | Avoid plaintext secrets in cluster. |
| Policy                      | OPA / Gatekeeper                    | Tenant policies + admission control. |

## 2. Per-Choice Rationale

### 2.1 Temporal
Discussed in `03-workflow-orchestration.md`. Temporal's durable workflows give us idempotency, retries, versioning, and a UI for inspecting in-flight investigations. The alternatives (Argo Workflows, Airflow, bespoke) lose on long-running conversational flows or on operational maturity.

### 2.2 NATS JetStream → Kafka
JetStream is the right starting point: a single binary, simple ops, good throughput for the MVP scale, native ack/replay, and acceptable durability. We expect to migrate to Kafka in Phase 3 when (a) multi-cluster topologies demand mirroring across regions, (b) tenant fan-out gets large, (c) long retention for replay becomes a requirement. We avoid Kafka at MVP because operational cost (ZooKeeper/KRaft, brokers, partitions tuning) is overkill for the volume we'll see. The migration path is straightforward: Temporal abstracts queue choice; only the alert-ingestion edge needs adapter changes.

### 2.3 PostgreSQL + OpenSearch
Findings are write-once, read-many, and benefit from both structured queries (per tenant, per kind, time range) and free-text search (across summaries and evidence). Postgres is the system of record; OpenSearch is the search index, populated by an outbox pattern from Postgres. This pairing is conservative and well-understood. We avoid putting everything in a single document store (loses structured guarantees) or a single search-only store (loses transactional integrity needed for audit).

### 2.4 LLM Runtime (Pluggable)
The platform requires LLM portability. We implement a small "LLM gateway" service in front of the agent runtime that supports multiple providers (Anthropic, Bedrock-hosted models, on-prem inference for regulated tenants). The gateway enforces per-tenant budgets, hostnames, audit logging, and provider-specific request shaping. The agent runtime speaks one provider-neutral protocol to the gateway.

### 2.5 Agent Framework (Custom Thin Runtime)
We deliberately do not adopt a heavy agent framework. The agent's responsibility is narrow: take Findings + a plan template, produce a structured Plan or a structured Report. The MCP client + a small reasoning loop with strict tool gating is enough. Heavy frameworks (LangChain-style) introduce abstraction that we'd have to fight to enforce the findings-only invariant.

### 2.6 Skills Languages
Heap dump and JFR analyzers are best implemented in the JVM ecosystem — there are mature libraries (Eclipse MAT API, the JFR parser shipped with the JDK) and the runtime is naturally suited to large in-memory graph traversal. We use Java 21 + virtual threads + ZGC for these Skills, on high-memory pods.

Thread dump, GC log, and flamegraph Skills are well-served by Go: small, fast, easy to deploy as static binaries, low memory overhead. The Skill contract is gRPC, so language choice per Skill is invisible to the orchestrator.

### 2.7 MCP Tools Languages
Default to Go for fast, small servers. Use Python where the underlying SDK is Python-first (e.g., some Grafana/k8s SDK ergonomics). The MCP protocol is language-neutral.

### 2.8 API Gateway (Envoy + ext_authz)
Envoy gives us OIDC authentication via a sidecar/ext_authz pattern, mTLS for service-to-service, rate limiting, and request shaping. We avoid a heavier "API platform" product at MVP. As we scale we may add a higher-level gateway product (e.g., Kong, Tyk) but Envoy alone is sufficient and aligns with the Istio direction we'd take anyway.

### 2.9 Web UI
A small React app for investigators (browsing reports, searching findings, triggering manual analyses) and admins (tenant config, capacity views). The UI is read-mostly; the API gateway exposes a gRPC-web / connect-go layer to it.

### 2.10 Report Rendering
Reports begin as a Markdown source produced by the report-renderer service from the Agent's structured output. HTML is the same Markdown rendered with a JDPP CSS theme; PDF is the HTML rendered through Chromium (headless) or WeasyPrint depending on layout complexity. Embedded SVG flamegraphs survive PDF export. We avoid letting the agent write raw HTML — Markdown keeps output predictable and styleable.

### 2.11 Observability
A Prometheus-centric stack matches both customers' environments and the platform's introspection needs (we *are* an SRE tool; we eat our own dog food). OTel traces flow into Tempo (or Jaeger). Logs flow into Loki (or the customer's ELK). All three are abstracted enough that swapping is feasible.

### 2.12 Identity
Humans authenticate via the org's OIDC provider. Workload identity uses SPIFFE/SPIRE for cluster-portable identities, or the cloud-native equivalent (IRSA on EKS, Workload Identity on GKE). MCP tools authorize calls based on workload identity + tenant scope.

### 2.13 Kubernetes & GitOps
Required by spec. Helm + Argo CD for GitOps. Per-environment overlays via Helm values files or Kustomize where needed. Mandatory progressive rollouts for control-plane components (Argo Rollouts).

### 2.14 Secrets & Policy
Secrets live in cloud KMS / Vault and are projected via the External Secrets Operator. OPA / Gatekeeper enforces admission-level policies (e.g., worker pods must use the right node selectors, must run with seccomp profiles, must not have host network).

## 3. Choices We Explicitly Rejected (and Why)

We rejected **building on top of an APM** (Datadog/New Relic). They give us telemetry collection but not the deterministic-analyzer + agent + MCP separation; the platform would become a feature inside someone else's product.

We rejected **MongoDB / Elasticsearch as system of record** for findings. We want transactional guarantees on the audit-relevant write path. Postgres is system-of-record; OpenSearch is index.

We rejected **a single-language monolith**. The Skill workloads are too heterogeneous; forcing them all into Go would lose us mature JVM analysis libraries, and forcing them all into Java would inflate memory/CPU for trivial Skills.

We rejected **a heavy agent framework** (LangChain, AutoGen). The agent's surface area is intentionally small; a framework would tempt drift away from the findings-only invariant.

We rejected **a managed workflow service** as the primary orchestrator. Vendor lock-in conflicts with our multi-cloud / on-prem deployments. Temporal-Cloud is a fine choice for hosted offerings, but the core platform stays vendor-neutral.

## 4. Versioning of the Stack

We pin major versions per component and review quarterly. Database upgrades (Postgres, OpenSearch) follow the cloud provider's managed-service cadence where possible; on-prem deployments ship with documented LTS versions. The LLM gateway abstracts model version changes; agent prompt + model version is recorded per investigation.

## 5. Future Stack Bets

If the LLM cost model continues to fall, more conversational follow-up becomes affordable, which may push us to richer interactive features. If on-prem demand grows, we may add a "compact stack" deployment profile that swaps Postgres+OpenSearch for SQLite+Tantivy for small-footprint deployments — but only after Phase 3 stability. If GPU-backed local inference matures, the LLM gateway gains a "local model" backend for regulated tenants.
