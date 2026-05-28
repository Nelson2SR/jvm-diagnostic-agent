# Architecture 08 — Observability, Security & Tenancy

This document covers the observability, security, and multi-tenancy aspects of the architecture. It maps NFRs 5, 6, 7 from `docs/prds/02-non-functional-requirements.md` onto concrete designs.

## 1. Observability

### 1.1 Metrics
Every JDPP service exposes Prometheus metrics on `/metrics`. The required taxonomy includes investigation counters (`jdpp_investigations_started_total{trigger,tenant}`, `jdpp_investigations_completed_total{status,tenant}`), Skill latency histograms (`jdpp_skill_duration_seconds{skill,kind}`), queue depths (`jdpp_queue_depth{queue}`), worker utilization (`jdpp_worker_busy_ratio{pool}`), LLM cost (`jdpp_llm_tokens_total{direction,model,tenant}` and `jdpp_llm_cost_usd_total`), MCP tool latency and errors (`jdpp_mcp_tool_call_seconds{tool}`, `jdpp_mcp_tool_errors_total{tool,reason}`), and agent step counts (`jdpp_agent_steps_total{kind}`).

These metrics roll up into the platform's own SLO dashboards and into the Capacity Planning dashboard described in `07-deployment-topology.md`.

### 1.2 Tracing
Every investigation gets a root span. The trace propagates via W3C TraceContext through the API gateway, orchestrator, agent-runtime, Skill workers, and MCP tools. Each Skill execution has a span; each LLM call has a span (with model + token counts as attributes, no payloads); each MCP tool call has a span. Traces flow to Tempo (or Jaeger) and are searchable from the JDPP investigation UI ("show me this investigation's trace").

We use OpenTelemetry SDKs everywhere. The agent-runtime's LLM gateway span attributes intentionally exclude prompt and response bodies — the audit log records what was sent at a structured level without leaking sensitive context into the trace store.

### 1.3 Logs
Structured JSON logs at INFO by default. Each log line carries `investigation_id`, `tenant_id`, `service`, `trace_id`, `span_id`. Logs ship via OpenTelemetry logs to the tenant's configured log sink (Loki by default, or the customer's ELK).

Per-tenant log volume is capped; over-quota events become metric-only with a sampled-log fallback. No raw artifact content appears in logs; Skills explicitly avoid logging stack traces from analyzed dumps (a class of accidental data leak we proactively prevent).

### 1.4 Dashboards
Built-in Grafana dashboards (JSON-as-code in `ops/grafana/`):

- **Control plane health** — service-level SLOs, error rates, latency.
- **Analyzer fleet** — per-Skill queue depth, latency, error rate, success rate.
- **Tenant view** — per-tenant investigation rate, success rate, MTTH, top finding kinds.
- **Cost per tenant** — LLM cost, compute amortization, total cost.
- **Pattern matches** — top pattern-library matches; agent-pattern alignment.
- **Capacity** — heap-dump pool memory headroom, autoscaler decisions.

### 1.5 Self-Diagnostics
A daily "platform health digest" runs as a scheduled workflow. It produces a Report (using JDPP's own reporting machinery) covering: SLO compliance, top failure modes in the last 24 hours, LLM-cost trend, capacity outlook for the next 7 days, and any tenants approaching quota. The platform team consumes its own product daily.

## 2. Security

### 2.1 Trust Boundaries
The platform has six trust boundaries: customer artifact storage (S3), the JDPP control plane, the JDPP worker pools, the MCP tool servers, the LLM gateway → external LLM provider, and the customer's identity provider.

Each boundary is enforced by: network policies, distinct ServiceAccounts, distinct credentials (no shared secrets across boundaries), and explicit egress allowlists.

### 2.2 Authentication
Humans authenticate via OIDC against the customer's IdP (Okta, Azure AD, Google). The API gateway validates ID tokens via Envoy's OIDC filter and projects user identity into request metadata. Services trust the gateway via mTLS; they do not re-validate tokens.

Service-to-service authentication uses workload identity (SPIFFE/SPIRE or cloud-native equivalents). Each service has a SPIFFE ID; service mesh enforces mTLS with SPIFFE-derived certificates. There are no static service tokens at rest.

### 2.3 Authorization
RBAC enforced at two points: the API gateway (coarse: which endpoints can the role hit), and the orchestrator/MCP boundary (fine: which actions can the role take on which tenant). Roles map per `docs/prds/03-user-personas-stories.md` and `FR-8.2`.

MCP tools enforce per-tool authorization. The orchestrator passes a request-scoped principal to each MCP tool call; the tool's authorization policy validates that the principal is allowed to call this tool on this tenant. Tools with `mutates_production=true` additionally require an `approval_token` minted by the approval workflow.

### 2.4 Credential Management
All credentials live in the platform's secret manager (cloud KMS / Vault). External Secrets Operator projects them into MCP tool pods as ephemeral, short-TTL credentials where possible. Each MCP tool pod sees only the credentials needed for its tool. Cross-tool credential sharing is prohibited and enforced by IAM policy at the cloud provider.

### 2.5 Network Security
The control plane lives behind the api-gateway; no other ingress. Worker pods have *no* internet egress except via the S3 VPC endpoint. MCP tool pods have egress only to their specific upstream, enforced by NetworkPolicy + egress NAT allowlists. The LLM gateway has egress only to allowlisted LLM-provider endpoints (per-tenant configurable).

### 2.6 Data Protection
**At rest.** MySQL (via InnoDB tablespace encryption or managed-service KMS integration), OpenSearch, and S3 are encrypted at rest with customer-managed KMS keys (per-tenant where required). Rendered reports in S3 are encrypted with the same KMS key as the tenant's findings.

**In transit.** TLS 1.3 everywhere. Mesh mTLS between services. TLS to external providers (LLM, Slack, Jira).

**In memory.** Skills processing PII-bearing artifacts run on dedicated nodes (Phase 3) for regulated tenants. Workers explicitly zero in-memory buffers between analyses.

### 2.7 DLP & Redaction
Findings text and report narrative pass through a redaction layer before LLM ingestion or external delivery. The layer applies a tenant-configurable rule set (default rules cover common secret patterns: AWS keys, private key headers, JDBC URLs with embedded credentials, well-known token shapes). Redaction is logged; findings retain a pointer to the unredacted original for authorized investigators.

The agent prompt context never includes raw artifact bytes; this is the strongest DLP guarantee, since the most sensitive data (full stack frames, complete strings) lives inside artifacts and is therefore excluded by construction.

### 2.8 Audit Log
An append-only audit log records every agent decision, every MCP tool call, every approval, every report delivery, every admin action. Records carry the principal, the trace ID, the investigation ID, the tenant, the action, and a structured outcome. The log is partitioned by tenant + month, replicated to cold storage per tenant compliance policy, and queryable via the admin API.

Audit log integrity uses periodic hash-chained snapshots; tampering with historical records is detectable on a subsequent integrity check.

### 2.9 LLM Safety
The agent's reasoning context is bounded by a per-investigation token budget (default 64k input tokens). The LLM gateway enforces this. Prompt-injection defenses: the agent treats Finding content as untrusted (Findings can be derived from attacker-controlled artifact strings); system-level instructions are separated from Finding payloads in the prompt structure; tool-use is validated against the tool schema, never accepted as free-form.

Outputs are validated structurally — hypotheses must reference Finding IDs; recommendations must declare horizon and approval flag — and rejected back to the agent for retry if they violate the structure.

### 2.10 Approval Workflow
Tools with `mutates_production=true` cannot be called without an `approval_token`. The token is minted by a small approval workflow: the agent proposes the action; the platform posts a Slack approval card to a configured approver group; an approver clicks approve (the click is itself authenticated via Slack's OAuth and re-verified against OIDC); the approval service mints a one-time-use, scope-bound token; the orchestrator carries that token into the next tool invocation. The token, the approver identity, and the timestamp are recorded in the audit log.

## 3. Multi-Tenancy

### 3.1 Tenant Model
A tenant is the platform's primary isolation unit. Tenants typically correspond to business units, product lines, or — for SaaS deployments — customer organizations. Tenant identity flows through every request as a typed `tenant_id` in request metadata, validated at the gateway and re-validated at every persistence/MCP boundary.

### 3.2 Logical Isolation
Findings, reports, audit records, and MCP credentials are scoped to a tenant. The findings-store-svc enforces tenant scope on every read; queries that omit a tenant filter are rejected. Because MySQL does not have native row-level security like Postgres, defense in depth is provided by (a) per-tenant database users that only have access through `WHERE tenant_id = …` views, and (b) integration tests that reject any query missing a tenant predicate. OpenSearch indexes are per-tenant; cross-tenant queries are impossible by construction.

Worker pools are shared by default; the orchestrator partitions queues by tenant only when needed for quota management. Network policies prohibit Skill workers from reaching cross-tenant resources.

### 3.3 Strong (Physical) Isolation
Regulated tenants can opt into dedicated node pools, dedicated worker pools, a dedicated MCP tool fleet, and a dedicated LLM gateway. This is Phase 3 functionality. The architecture is designed for it from the start: all per-component configuration accepts a tenant-affinity selector.

### 3.4 Quotas & Limits
Per-tenant quotas: max concurrent investigations, max concurrent heap-dump investigations, max scheduled-analysis cadence, max storage GB for rendered reports, max LLM tokens per day, max MCP tool call rate. Defaults are set by Sam; per-tenant overrides via the admin API. Over-quota requests queue with a documented max-wait or reject with a clear retry hint.

### 3.5 Tenant Lifecycle
Onboarding: an admin creates a tenant via the admin API, attaches an IdP claim mapping (which OIDC group maps to which tenant role), and configures the artifact source (S3 bucket prefix + KMS key reference). Optionally configures MCP tool credentials per tenant.

Offboarding / erasure: an admin initiates erasure; the platform marks the tenant `erasure-pending`, rejects new investigations, completes in-flight investigations (or aborts them per policy), and runs a deletion workflow that removes findings, reports, audit derivatives, and search-index entries within the configured timeframe (default 30 days). A deletion attestation is produced as the final artifact.

## 4. Compliance Considerations

The architecture is designed to support SOC 2 Type II readiness from MVP. Specifically: audit logs cover all administrative and platform-level actions, access controls are role-based and externally federated, secrets are managed centrally with rotation, deployment is GitOps-driven for change traceability, data is encrypted at rest and in transit, and tenant isolation is verifiable by NetworkPolicy + IAM review.

ISO 27001 readiness layers on top with documented operational procedures (runbooks under `ops/runbooks/`) and regular access reviews.

Data residency (NFR-6.2) is enforced by region-pinned tenants from Phase 3 onward; MVP runs single-region with a documented residency posture.
