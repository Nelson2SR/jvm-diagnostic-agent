# Architecture 06 — Data Model & API Design

This document answers question 8 of the project requirement ("how should findings/results be normalized?") and the API-design subsection of the additional requirements. It defines the Finding schema, the Skill contract, the MCP tool contract, the report object, and the external API surface.

## 1. The Finding Schema

Findings are the platform's most important shared object. They are produced by Skills, consumed by the Agent and the report renderer, persisted in MySQL, indexed in OpenSearch, and referenced by hypotheses in audit logs.

A Finding has the following shape (illustrative JSON, normative proto in `proto/findings/v1/finding.proto`):

```json
{
  "finding_id": "f_01HF...K8",
  "schema_version": "1.0",
  "investigation_id": "inv_01HF...3T",
  "tenant_id": "tnt_payments_prod",
  "kind": "thread_deadlock",
  "severity": "high",
  "confidence": 0.95,
  "summary": "Two-thread deadlock between worker-142 and worker-207 on monitors 0x7f3a... and 0x7f3a...",
  "evidence": {
    "schema": "thread_deadlock/v1",
    "threads": [
      { "tid": "0x7f3a01", "name": "worker-142", "state": "BLOCKED", "owns": ["0x7f3a..."], "waits_on": "0x7f3b..." },
      { "tid": "0x7f3a02", "name": "worker-207", "state": "BLOCKED", "owns": ["0x7f3b..."], "waits_on": "0x7f3a..." }
    ],
    "stack_excerpts": [ { "tid": "0x7f3a01", "frames": ["com.acme.OrderService.process(OrderService.java:142)", "..."] } ]
  },
  "related_findings": ["f_01HF...J9"],
  "artifact_refs": [
    { "uri": "s3://acme-jvm-artifacts/incident-9182/thread-dump-001.txt", "content_hash": "sha256:..." }
  ],
  "tags": {
    "service": "order-service",
    "cluster": "us-east-2-prod",
    "namespace": "payments",
    "deploy_sha": "a1b2c3d"
  },
  "timestamps": {
    "captured_at": "2026-05-17T03:14:09Z",
    "analyzed_at": "2026-05-17T03:15:22Z"
  },
  "skill": { "name": "thread-dump", "version": "1.4.2" }
}
```

Several design points are worth calling out. **`finding_id` is content-derived** — specifically `hash(skill_version, artifact_content_hash, kind, evidence_key)` — so re-running a Skill yields the same ID. This makes idempotency trivial. **`kind` is a controlled vocabulary** — each kind has a documented evidence schema in `schemas/finding/<kind>.schema.json`. New kinds are additive. **`severity` and `confidence` are Skill-assigned**, not Agent-assigned; the agent may *rank* but does not *re-score*. **`tags` is open-ended** but the documented tags (service, cluster, namespace, deploy_sha) are indexed for fast filtering. **Evidence is structured first**, prose-summarized second — the agent reads the structure; humans read the summary.

## 2. Finding Kinds (initial catalog)

Initial kinds shipping in MVP include `thread_deadlock`, `thread_blocked_cluster`, `lock_contention_hotspot`, `thread_state_distribution`, `heap_dominator_top_retainer`, `heap_leak_suspect`, `heap_classloader_retention`, `heap_duplicate_strings`, `jfr_cpu_hot_method`, `jfr_allocation_hot_site`, `jfr_safepoint_stall`, `jfr_lock_contention`, `gc_pause_anomaly`, `gc_throughput_low`, `gc_humongous_allocations`, `gc_concurrent_mode_failure`, `flamegraph_hot_path`, `flamegraph_diff_regression`, `correlation_cross_artifact`.

Each kind ships with: an evidence sub-schema, a documented severity rubric, a confidence-derivation rule, fixture examples, and a renderer template for the report.

## 3. Skill Contract

Skills are gRPC services defined in `proto/skill/v1/skill.proto`. The contract has three RPCs:

```
service Skill {
  rpc Manifest(ManifestRequest) returns (ManifestResponse);
  rpc Execute(ExecuteRequest) returns (stream FindingEnvelope);
  rpc Health(HealthRequest) returns (HealthResponse);
}
```

`Manifest` returns the Skill's name, version, supported artifact kinds, resource class, default timeout, and a JSON schema for its `config` field. The orchestrator queries Manifest at worker registration to populate the skill catalog.

`Execute` is the workhorse. The orchestrator calls Execute with an `artifact_ref` (URI + content_hash), an `investigation_id`, a `tenant_id`, and an optional `config`. The Skill streams `FindingEnvelope` messages — each one a Finding plus optional heartbeat/progress metadata. Streaming allows partial-result delivery for long analyses (a heap-dump Skill can stream histograms early while continuing to compute the dominator tree).

`Health` is used by Kubernetes probes and by the orchestrator to mark workers ready.

Skills are *idempotent*: calling Execute twice with the same input yields the same Findings (same `finding_id`s). Skills *do not retain state across calls*. Skills run as NATS JetStream consumers (one consumer per pool) and additionally expose the same gRPC interface for direct invocation (testing, replay).

### 3.1 Skill Manifest example

```yaml
name: heap-dump
version: 1.4.2
supported_artifacts: [hprof]
resource_class: memory-heavy
node_selector: { jdpp/pool: memory-heavy }
default_timeout: 45m
config_schema: file://config.schema.json
finding_kinds_emitted:
  - heap_dominator_top_retainer
  - heap_leak_suspect
  - heap_classloader_retention
  - heap_duplicate_strings
```

## 4. MCP Tool Contract

Each MCP tool is an MCP server exposing one or more typed tools. Per the MCP spec, each tool has a JSON schema for input and output. Additionally, JDPP layers on:

- An `authorization_policy` document declaring which roles can invoke the tool and under what tenant scope.
- A `mutates_production` boolean. If true, the tool requires an `approval_token` in every call. The token is minted by a separate approval workflow (Slack-button-driven) and carries the approver identity + a one-time use marker.
- A `rate_limit` document declaring per-tenant and global call rates.
- An `audit_metadata_schema` declaring what the tool will write into the audit log.

MCP tool implementations are owned by the platform team. Tool credentials live in cloud KMS / Vault, projected via External Secrets. A tool process holds at most the credentials it needs for its tool — no tool process holds cross-tool credentials.

### 4.1 Tool catalog (initial)

| Tool                 | Read/Write | mutates_production | MVP? |
|----------------------|------------|--------------------|------|
| `s3.list`            | R          | no                 | yes  |
| `s3.head`            | R          | no                 | yes  |
| `s3.stream_read`     | R          | no                 | yes  |
| `k8s.list_pods`      | R          | no                 | yes  |
| `k8s.get_pod`        | R          | no                 | yes  |
| `k8s.get_events`     | R          | no                 | yes  |
| `k8s.get_logs`       | R          | no                 | yes  |
| `k8s.trigger_capture`| W          | yes                | P3   |
| `prom.query`         | R          | no                 | yes  |
| `prom.query_range`   | R          | no                 | yes  |
| `grafana.resolve`    | R          | no                 | yes  |
| `grafana.snapshot`   | R          | no                 | P2   |
| `slack.post`         | W          | no                 | yes  |
| `slack.thread_reply` | W          | no                 | yes  |
| `slack.approval`     | W          | no                 | yes  |
| `jira.create`        | W          | no                 | P2   |
| `jira.transition`    | W          | no                 | P2   |
| `profiler.trigger`   | W          | yes                | P3   |

## 5. Report Object

The Report is the Agent's final structured output, the input to the report renderer.

```json
{
  "report_id": "rpt_01HF...A1",
  "investigation_id": "inv_01HF...3T",
  "executive_summary": "...300 words max...",
  "narrative": "...markdown body...",
  "hypotheses": [
    {
      "rank": 1,
      "title": "Connection-pool exhaustion causing thread deadlock",
      "confidence": 0.82,
      "supporting_findings": ["f_01HF...K8", "f_01HF...J9"],
      "counter_evidence": ["f_01HF...M2"],
      "explanation": "..."
    }
  ],
  "recommendations": [
    {
      "horizon": "immediate",
      "title": "Bounce affected pods",
      "requires_human_approval": true,
      "justified_by": ["f_01HF...K8"]
    }
  ],
  "artifact_refs": [ "s3://..." ],
  "llm_metadata": { "model": "...", "tokens_in": 23456, "tokens_out": 1844, "calls": 3 }
}
```

The renderer turns this into Markdown / HTML / PDF. Every hypothesis must reference at least one Finding ID; the renderer rejects reports that violate this (a backstop on the findings-only invariant).

## 6. External API Surface

The platform exposes three categories of API.

### 6.1 Trigger API (`/v1/investigations`)
- `POST /v1/investigations` — submit an investigation. Body: `{ artifact_source: {s3_prefix | s3_objects[]}, trigger: {kind, source_id, metadata}, tenant, requested_skills?: [...], options }`. Returns `{ investigation_id, status_url }`. Async by default.
- `GET /v1/investigations/{id}` — status + summary.
- `GET /v1/investigations/{id}/report` — report (MD/HTML/PDF via Accept negotiation).
- `POST /v1/investigations/{id}/followup` — conversational follow-up; body `{ question }`; returns a follow-up object that links into the investigation.

### 6.2 Findings API (`/v1/findings`)
- `GET /v1/findings/{id}` — fetch one Finding.
- `GET /v1/findings?tenant=&kind=&service=&since=&until=&q=` — search.
- `GET /v1/investigations/{id}/findings` — findings for an investigation.

### 6.3 Admin API (`/v1/admin`)
- Tenant CRUD, quota config, MCP tool credential management (via External Secrets references), Skill catalog readback.

All APIs are gRPC + Connect-go (so the Web UI can call them directly without an extra gateway), behind the Envoy gateway. OpenAPI is generated from proto.

### 6.4 Alertmanager Webhook
`POST /v1/webhooks/alertmanager` — accepts the Alertmanager v2 payload, maps `alertname` + labels to a trigger profile (which Skills + which artifact source), and creates an investigation.

## 7. Persistence

Findings persist in **MySQL 8.0+ (InnoDB)** as the system of record. Evidence payloads use MySQL `JSON` columns with generated columns + indexes on the few keys we filter on (`finding_kind`, `severity`, `confidence_band`); richer nested filtering is delegated to OpenSearch. An `outbox_events` table feeds the OpenSearch index for full-text + structured query, via a polling outbox dispatcher service (upgradeable to Debezium CDC over the MySQL binlog at higher throughput) for clean failure semantics.

Reports persist as both their structured form (MySQL `reports` table) and their rendered artifacts (Markdown/HTML/PDF in S3 under a `jdpp-reports/` prefix, with signed URLs in the UI).

The audit log is a separate append-only MySQL table partitioned by `(tenant_id, year_month)` using MySQL native partitioning, replicated to durable cold storage per the tenant's compliance policy.

Workflow execution state for the n8n orchestrator (per-step inputs, outputs, idempotency keys, heartbeat offsets) lives in a `workflow_state` table in the same MySQL instance, scoped by `investigation_id` and `tenant_id`. This is the application-layer durability backbone described in `03-workflow-orchestration.md`.

## 8. Schema Evolution Rules

The Finding schema and Skill/MCP contracts follow buf-style breaking-change detection. Additive changes (new optional fields, new kinds, new tools) are always allowed and never require a major bump. Renames, type changes, removed fields, or kind-semantic changes require a major bump and a versioned coexistence period; consumers handle both versions during the migration window. Reports always record the schema versions of the Findings they cite, so old reports remain renderable forever.
