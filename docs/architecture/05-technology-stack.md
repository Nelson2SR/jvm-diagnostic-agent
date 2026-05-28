# Architecture 05 — Technology Stack

This document answers question 13 of the project requirement: what technology stack to recommend, and why.

## 1. Summary Stack Table

| Concern                     | Choice                              | Rationale (one line) |
|-----------------------------|-------------------------------------|----------------------|
| Orchestration engine        | n8n (corporate-standard automation) | Reuses the company's existing automation platform; compensating patterns for long-running activities documented in `03-workflow-orchestration.md`. |
| Queue / event backbone      | NATS JetStream (MVP) → Kafka (P3)   | JetStream is simpler at MVP; Kafka earns its weight at multi-cluster scale. |
| Findings store (structured) | MySQL 8.0+ (InnoDB)                 | Corporate-standard relational DB; transactional guarantees for findings + RBAC + tenancy. |
| Findings store (search)     | OpenSearch                          | Free-text + structured search; trace already in many SRE stacks. |
| Object storage              | S3 / S3-compatible                  | Required by spec; supports MinIO/Ceph for on-prem. |
| LLM runtime                 | Pluggable gateway (Anthropic + others) | NFR-9.3 portability; provider-neutral abstraction. |
| Agent harness               | Custom thin harness + MCP client    | Avoids lock-in; minimal surface; deterministic tool dispatch. See §2.5 for harness-vs-framework distinction. |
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

### 2.1 n8n (corporate-standard orchestrator)
Discussed in `03-workflow-orchestration.md`. The company has standardized on **n8n** as its automation platform, so we adopt it as the workflow engine for this platform rather than introducing a second orchestrator. n8n's strengths are HTTP/event-driven triggers, a large library of pre-built nodes, a visual editor for operations teams, and good fit for integration-style flows (alert ingest → normalize → fan-out → notify).

n8n is *not* a durable workflow engine in the Temporal sense, so we compensate at the application layer for the four guarantees Temporal would have given us for free:

1. **Durability / checkpointing.** We persist every step's input, output, version, and idempotency key into the MySQL `workflow_state` table at activity boundaries. Resume logic on the worker reads this table to skip already-completed steps; the n8n workflow itself is short-lived per step and re-entrant.
2. **Long-running activities.** n8n nodes are not designed for 30+ minute runs. Heap-dump and JFR analysis are therefore implemented as *fire-and-poll*: an n8n node submits the Skill job to the worker pool's queue and returns; a polling node (or webhook callback from the worker) resumes the flow when the Skill emits a terminal status. Worker-side heartbeats land in MySQL; on worker crash, another worker resumes from the last heartbeat offset.
3. **Workflow versioning.** Each investigation records the n8n workflow version + Skill versions + agent prompt version in its input envelope; in-flight runs continue calling the pinned versions. New runs use the latest. n8n's built-in workflow versioning is sufficient for the editor-level history; the binding to specific versions for in-flight runs is enforced by us.
4. **Determinism of orchestrator code.** n8n nodes are not deterministic by construction. We push all non-deterministic logic (LLM calls, MCP I/O, Skill dispatch) into worker services and keep n8n nodes thin — they call worker endpoints by URL and forward typed payloads. The orchestrator itself never makes a decision; it routes.

We considered keeping Temporal alongside n8n, but operating two orchestrators violates the company tooling standard and doubles the operational surface. Argo Workflows was also considered as a Kubernetes-native alternative; it is a closer technical match to Temporal but again would be a second orchestrator.

### 2.2 NATS JetStream → Kafka
JetStream is the right starting point: a single binary, simple ops, good throughput for the MVP scale, native ack/replay, and acceptable durability. We expect to migrate to Kafka in Phase 3 when (a) multi-cluster topologies demand mirroring across regions, (b) tenant fan-out gets large, (c) long retention for replay becomes a requirement. We avoid Kafka at MVP because operational cost (ZooKeeper/KRaft, brokers, partitions tuning) is overkill for the volume we'll see. The migration path is straightforward: Temporal abstracts queue choice; only the alert-ingestion edge needs adapter changes.

### 2.3 MySQL + OpenSearch
Findings are write-once, read-many, and benefit from both structured queries (per tenant, per kind, time range) and free-text search (across summaries and evidence). **MySQL 8.0+ on InnoDB** is the corporate-standard relational database and serves as the system of record; OpenSearch is the search index, populated by an outbox pattern from MySQL. This pairing is conservative and well-understood. We avoid putting everything in a single document store (loses structured guarantees) or a single search-only store (loses transactional integrity needed for audit).

Specifics of the MySQL choice (vs the originally proposed PostgreSQL):

- **Evidence payloads** use MySQL `JSON` columns with generated columns + secondary indexes for the few keys we filter on (`finding_kind`, `severity`, `confidence_band`). Rich nested filtering is delegated to OpenSearch.
- **Idempotent upserts** by `finding_id` use `INSERT … ON DUPLICATE KEY UPDATE` (semantically equivalent to Postgres `ON CONFLICT DO UPDATE`).
- **Outbox-to-OpenSearch** runs as a polling dispatcher service against an `outbox_events` table; for higher-throughput deployments we can swap polling for Debezium CDC over the binlog (`binlog_format=ROW`, `binlog_row_image=FULL`).
- **Row-level security** is not native in MySQL the way it is in Postgres. We enforce tenant scope at the `findings-store-svc` layer (every query is rewritten with a tenant predicate), plus database-level defense in depth via per-tenant database users with `WHERE tenant_id = …` views.
- **Audit log table** is append-only, partitioned by `(tenant_id, year-month)` using MySQL native partitioning.

We rejected this swap for Postgres-only features (range types, full Postgres-flavor JSONB operators, mature RLS). The trade-offs above are acceptable given the corporate constraint.

### 2.4 LLM Runtime (Pluggable)
The platform requires LLM portability. We implement a small "LLM gateway" service in front of the agent runtime that supports multiple providers (Anthropic, Bedrock-hosted models, on-prem inference for regulated tenants). The gateway enforces per-tenant budgets, hostnames, audit logging, and provider-specific request shaping. The agent runtime speaks one provider-neutral protocol to the gateway.

### 2.5 Agent Harness (custom thin harness — *not* an agent framework like LangChain)
We deliberately do not adopt a heavy agent framework. In industry terminology, what we build at this layer is an **agent harness** — the minimal scaffold around an LLM (a loop that calls the model, parses its structured output, dispatches the tool calls it requests, feeds results back). This is the right category for our use case; a full **agent framework** (LangChain, LangGraph, AutoGen, CrewAI, Semantic Kernel) is the wrong category. The agent's responsibility is narrow: take Findings + a plan template, produce a structured Plan or a structured Report. The MCP client + a small reasoning loop with strict tool gating is enough.

**LangChain (and LangGraph, AutoGen, CrewAI, Semantic Kernel) are explicitly rejected as the agent framework**, for the following reasons specific to this platform:

- **Findings-only invariant.** Our most important architectural constraint is that the agent must never see raw artifact bytes — only structured Findings. LangChain's default abstractions (loaders, retrievers, tool wrappers) encourage handing arbitrary blobs to the LLM. Enforcing the invariant would mean overriding most of LangChain's surface area; cheaper to skip it.
- **Tool dispatch.** We dispatch tools through the **MCP protocol**, not LangChain's `Tool` abstraction. MCP gives us standardized auth, audit, rate-limiting, and the `mutates_production` flag at the protocol layer — properties we want enforced *outside* the agent's reasoning loop.
- **Determinism and replay.** Each LLM call is recorded with model version, prompt version, temperature, seed, retrieved finding IDs, and token counts so a decision can be audited and replayed. LangChain's callback model can produce this, but the framework's own abstractions (chains, agents, memory) add layers we'd have to instrument around.
- **Workflow.** The orchestration of multi-step investigations is the **n8n** layer's job, not the agent's. LangGraph would compete with n8n; we don't need a second orchestrator inside the agent process.

So the framework picture for this platform is:

- **Orchestration framework:** n8n (workflow definition + execution).
- **Tool framework:** MCP (Model Context Protocol) — the protocol the agent uses to call typed, authorized external tools.
- **Skill framework:** gRPC + protobuf — the contract between the orchestrator and Skill workers; no LLM framework here at all.
- **Agent harness:** thin custom code in Go or Python that (a) loads the prompt, (b) calls the LLM gateway, (c) parses structured output, (d) dispatches MCP tool calls when the agent requests them, (e) emits the structured Plan/Report. Roughly a few hundred lines, not a framework. The service that hosts this harness is the **agent runtime** (the deployable unit).
- **LLM access:** an internal **LLM gateway** service (provider-neutral) that the agent harness calls. The gateway, not LangChain, is where multi-provider routing, retries, and budget controls live.

If a future feature genuinely benefits from a library — for example, a Python tool-calling helper for a single MCP server — we can adopt it locally without making the framework load-bearing for the platform.

#### 2.5.1 Terminology — agent harness vs agent framework

Industry usage of these terms is inconsistent, so this section pins the vocabulary used throughout the architecture docs.

- **Agent harness** — minimal scaffolding around an LLM: a loop that calls the model, parses its structured output, dispatches the tool calls it requests, feeds results back, repeats until terminal. Typically a few hundred lines, owned by the application. Sometimes called an **agent loop** or **agentic loop**. This is what we build.
- **Agent runtime** — the deployable service (pod, binary) that hosts the agent harness. Used in this doc when referring to the service rather than the code pattern.
- **Agent framework** — heavier libraries that own the loop and ship abstractions for chains, memory, retrievers, output parsers, tool registries, and provider integrations. LangChain, LangGraph, AutoGen, CrewAI, Semantic Kernel, Haystack. We do not use one.
- **LLM gateway** — provider-neutral service in front of LLM providers; enforces per-tenant budgets, allowlists, audit logging. Distinct from the harness.
- **Workflow orchestrator** — engine that runs multi-step flows across services (n8n in this platform). Not an agent; orchestrates the agent + Skills + delivery as workflow steps.

#### 2.5.2 Harness vs framework — comparison

| Dimension | Our agent harness | LangChain (and similar agent frameworks) |
|---|---|---|
| Category | Minimal bespoke harness | Full LLM application framework |
| Code size | A few hundred lines we own | Tens of thousands of lines + ecosystem |
| Tool dispatch | **MCP protocol** (open standard; external auth, audit, rate-limit) | Internal `Tool` / `StructuredTool` abstraction |
| Memory / state | None — stateless; state lives in MySQL `workflow_state` | Multiple memory types built in (Buffer, Summary, Vector, etc.) |
| Prompt management | Versioned prompt files + LLM gateway | `PromptTemplate`, LangChain Hub |
| Output validation | Strict structured output (Plan / Report objects) + post-hoc citation check against Finding IDs | `OutputParser` you compose; not enforced by default |
| Replay / audit | First-class via LLM gateway logging (model version, seed, retrieved finding IDs, token counts) | Via `CallbackHandler` — you build it |
| Provider routing | LLM gateway (provider-neutral) | LangChain provider abstractions (`ChatAnthropic`, `ChatOpenAI`, etc.) |
| Determinism enforcement | Harness routes structured outputs only; determinism enforced by Skills + citation check | Not the framework's job; you layer it on |
| Document loaders / retrievers / chains | None — out of scope for a JVM diagnostic agent | Hundreds of integrations; the framework's biggest asset for RAG use cases |
| Upgrade exposure | Changes only when we change it | LangChain has had frequent breaking changes across 0.0.x → 0.1 → 0.2 → 0.3 |
| When this is the right choice | Narrow, opinionated agent with strict invariants (findings-only, MCP-mediated, audit-heavy) | Broad RAG / chatbot / multi-agent products that reuse many framework pieces |

A harness gives you a loop; a framework gives you a worldview. For this platform we want the worldview to be ours (findings-only, MCP-mediated, citation-checked, replayable) and the loop to be small enough to read in one sitting. A framework's worldview — loaders that hand blobs to the LLM, an internal tool registry, framework-owned memory — actively fights the constraints in §02 and §08.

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

We rejected **MongoDB / Elasticsearch as system of record** for findings. We want transactional guarantees on the audit-relevant write path. MySQL is system-of-record; OpenSearch is index.

We rejected **a single-language monolith**. The Skill workloads are too heterogeneous; forcing them all into Go would lose us mature JVM analysis libraries, and forcing them all into Java would inflate memory/CPU for trivial Skills.

We rejected **introducing a second orchestrator alongside n8n** (Temporal, Argo Workflows, Airflow). The corporate standard is n8n, and operating two workflow engines doubles the operational surface, splits the on-call runbook, and confuses the audit trail. The compensating patterns in §2.1 close the gap with what Temporal would have given us, at the cost of a few hundred lines of `workflow_state` and heartbeat code we own and test.

We rejected **LangChain / LangGraph / AutoGen as the agent framework** — rationale in §2.5. The short version: our findings-only invariant, MCP-based tool dispatch, and n8n-based orchestration leave a framework with very little to do, and the parts it *would* do (raw-artifact loaders, in-framework tool registry, in-framework agent graph) actively work against the architecture.

## 4. Versioning of the Stack

We pin major versions per component and review quarterly. Database upgrades (MySQL, OpenSearch) follow the corporate DBA team's managed-service cadence where possible; on-prem deployments ship with documented LTS versions (MySQL 8.0 LTS). The LLM gateway abstracts model version changes; agent prompt + model version is recorded per investigation.

## 5. Future Stack Bets

If the LLM cost model continues to fall, more conversational follow-up becomes affordable, which may push us to richer interactive features. If on-prem demand grows, we may add a "compact stack" deployment profile that swaps MySQL+OpenSearch for SQLite+Tantivy for small-footprint deployments — but only after Phase 3 stability. If GPU-backed local inference matures, the LLM gateway gains a "local model" backend for regulated tenants. If n8n's limitations start to bite on long-running investigations at scale, the workflow layer is intentionally thin and can be swapped (Temporal, Argo) without changing the worker or agent contracts.
