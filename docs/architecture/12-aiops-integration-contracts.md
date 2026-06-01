# 12 — AIOps Integration Contracts

**Status:** Draft (all 8 contracts marked draft until aligned with sibling teams per SPEC §7.1 risk row). Worked example: `C-SREM`. Other contracts (`C-ORCH`, `C-OBS`, `C-RCA`, `C-CODE`, `C-FIX`, `C-CHNG`, `C-SOP`) are catalogued with operation rosters and marked `status: stub` pending detailed authoring.

## 1. Purpose & invariants

JDPP operates inside the AIOps platform alongside eight sibling modules. This document defines the **boundary contracts** between JDPP and each sibling: what each side promises, what schemas cross the wire, what authentication and authorization apply, and what failure modes each contract surfaces.

Contracts are the boundary objects of SPEC §9.2 — implemented as **anti-corruption layer adapters** so that sibling-side schema evolution does not leak into the JDPP domain core. Consumer-driven contract tests (Pact-style) live under `tests/contracts/` and exercise each contract against recorded responses.

### 1.1 Architecture invariants reaffirmed

1. **Findings-only** — siblings consuming JDPP output receive Findings (or Findings summaries), never raw artifact bytes. Cross-cutting export policy is §5.2.
2. **Deterministic vs AI-driven** — sibling-facing operations are deterministic. The agent harness *uses* MCP tools that wrap these contracts; it does not author requests directly.
3. **Tool-mediated side effects** — every state-changing call from JDPP goes through an MCP tool. C-SREM is the **sole executor** of pod-affecting operations.
4. **Stable contracts, evolvable implementations** — every contract carries a `schema_version`. Breaking changes follow the rules in §2.4.
5. **Human-in-the-loop** — production mutations require CHNG-XX approval. See §5.1 production-mutation gate.

## 2. Common contract elements

### 2.1 Transport matrix

| Transport | Used by |
|---|---|
| REST (HTTPS, JSON) | C-ORCH (callbacks), C-RCA, C-FIX, C-CHNG |
| mTLS REST (SPIFFE identities, Envoy gateway) | C-SREM |
| MCP-over-HTTP | C-OBS, C-CODE, C-SOP (read paths exposed to the agent harness) |
| Kafka / NATS | Not used at MVP (no event-stream consumer contracts in scope) |

### 2.2 Authentication model

- **Service identity:** SPIFFE/SVID mTLS between JDPP and each sibling. JDPP presents `spiffe://aiops/svc/jdpp`.
- **End-user identity:** OIDC JWT propagated in `X-AIOps-User-Token`, asserting the originating ORCH-XX trigger's user subject.
- **Replay protection:** every state-changing request signed via `X-JDPP-Sig` over `(method, path, body_sha256, ts)`; `ts` skew ≤ 60 s.

### 2.3 Authorization model

- Scopes are owned by the sibling module (sibling is the policy enforcement point).
- JDPP carries minimum scopes per contract; user token carries action scopes (`incident:respond`, `incident:mutate:prod`, …).
- Contracts that touch tenant data (artifacts, source code) carry per-tenant scopes.

### 2.4 Versioning rules

- Schema version is carried in URL major (`/v2/...`) plus body field `schema_version`.
- Breaking changes require: new major path, two-quarter overlap with the predecessor, `Sunset:` header per RFC 8594 on the deprecated path.
- Consumers MUST tolerate unknown response fields (forward-compat).
- JDPP-emitted Findings carry `schema_version` independently of any transport version.

### 2.5 Idempotency model

State-changing operations carry an `Idempotency-Key` (HTTP header) and a corresponding key derivation table in each contract. Sibling MUST collapse duplicate requests with the same key within a key TTL (default 24 h).

### 2.6 Error envelope

All non-2xx responses share:

```json
{
  "code": "MACHINE_STABLE_IDENTIFIER",
  "message": "human-readable",
  "retryable": true,
  "details": { "...": "..." }
}
```

Per-contract error-code tables override only `code` semantics and HTTP status mapping.

### 2.7 Observability requirements

- W3C `traceparent` / `tracestate` propagated on every call.
- Span naming: `jdpp.contract.<C-ID>.<Op>`.
- Each contract enumerates the JDPP-side audit events it emits.

### 2.8 PII / data-handling classes

| Class | Examples | Handling |
|---|---|---|
| Public | metric names, JDK version strings | no restrictions |
| Internal | tenant IDs, namespace names, pod names | encrypted in transit; logged |
| Confidential | command templates, artifact URIs, source references | encrypted; access-logged; not in summaries |
| Restricted | end-user identity tokens, signed approvals | never logged in payload form; only subject + scope |

Each contract declares its highest PII class.

## 3. Integration overview

Embedded diagram (`docs/architecture/diagrams/aiops-integration-overview.mmd`, D-11):

```mermaid
flowchart TB
    ORCH[ORCH-XX<br/>workflow orchestrator] ---|C-ORCH| JDPP((JDPP))
    SREM[SREM-XX<br/>sole executor] ---|C-SREM| JDPP
    OBS[OBS-XX<br/>observability MCP] ---|C-OBS read-only| JDPP
    RCA[RCA-XX<br/>RCA agent] ---|C-RCA| JDPP
    CODE[CODE-XX<br/>code intel MCP] ---|C-CODE| JDPP
    FIX[FIX-XX<br/>auto-fixer] ---|C-FIX| JDPP
    CHNG[CHNG-XX<br/>change mgmt gate] ---|C-CHNG| JDPP
    SOP[SOP-XX<br/>SOP knowledge base] ---|C-SOP| JDPP
```

## 4. Per-contract template

```
ID:                C-<MOD>
Sibling module:    <name + owning team>
Direction:         IN | OUT | BIDIRECTIONAL
Purpose:           <one sentence>
Transport:         <REST | MCP-over-HTTP | Kafka | NATS> + endpoint/topic
Schema version:    <current>
PII class:         <Public | Internal | Confidential | Restricted>

Authentication:    <mechanism, identity asserted>
Authorization:     <scopes / policies required>

Operations:        (one row per RPC / message)
  Op-N  <name>     <method+path or topic>     <idempotency key>

Per-operation detail (one block per Op):
  Request schema  (table or JSON Schema link)
  Response schema (table or JSON Schema link)
  Error codes     (table)
  SLA             (p50, p95, timeout, retry policy)
  Audit events    (emitted by JDPP)

Failure modes:    (links to EC-I-NN entries)
Backward-compat:  (deprecation rules, supported version skew)
Sequence diagram: <filename>.mmd
Open questions:   <list>
```

## 5. Contract landscape

| ID | Module | Direction | Used by PROF | Purpose | Transport | Status |
|---|---|---|---|---|---|---|
| `C-ORCH` | ORCH-XX (n8n) | BIDIRECTIONAL | PROF-01, PROF-07 | Trigger investigations; deliver outcomes | REST (in), REST callback (out) | stub |
| `C-SREM` | SRE-Manager | OUT | PROF-01 | Authorized `kubectl exec` / pod-mutating commands | mTLS REST (proxied MCP) | **worked** (§6) |
| `C-OBS` | Observability MCP | OUT | PROF-02/03/04/06 | Query metrics/logs/traces (read-only) | MCP-over-HTTP | stub |
| `C-RCA` | RCA Agent | IN | all PROF | Invoke JDPP as a sub-investigation; consume Findings | REST + Findings export | stub (Q6 decided — `delegation_depth>1` warn-and-proceed) |
| `C-CODE` | Code Intel MCP | OUT | PROF-06 | Resolve frame → source location; PR creation | MCP-over-HTTP | stub (Q4 decided — tenant source access; library-upgrade fallback) |
| `C-FIX` | Auto-fixer | OUT | PROF-06 | Submit remediation proposal candidates | REST | stub (Q9 decided — comment-only PRs through MVP/Q1/Q2) |
| `C-CHNG` | Change Management | OUT | PROF-06 | Approval gate for production-affecting proposals | REST | stub (Q5 decided — staging always requires approval) |
| `C-SOP` | SOP Knowledge Base | OUT | all PROF | RAG retrieval of grounded operational knowledge | MCP-over-HTTP | stub |

**Total: 8 contracts.** Status counts at this revision: 1 worked, 4 decided-but-stub, 3 stub.

## 6. Worked contract — C-SREM

| | |
|---|---|
| Sibling module | SREM-XX, owned by the SRE Platform team |
| Direction | OUT |
| Purpose | The only authorized executor of pod-mutating or pod-attached commands on behalf of JDPP. Implements PROF-01 capture and (post-MVP-Q3) PROF-06 infrastructure proposals. |
| Transport | mTLS REST (Envoy gateway, SPIFFE/SVID identities). An MCP-over-HTTP wrapper exposes selected ops to the agent harness. |
| Schema version | v2 (current); v1 deprecated, sunset 2026-Q3 |
| PII class | Confidential (commands reference pod names, namespaces, image SHAs; JDPP never inspects payload bodies) |

### 6.1 Authentication

- Service identity: SPIFFE ID `spiffe://aiops/svc/jdpp` presents mTLS client cert; Envoy validates against the SREM trust bundle.
- End-user identity: OIDC JWT propagated in `X-AIOps-User-Token` (subject of the originating ORCH trigger). SREM enforces policy under this user identity.
- Replay protection: every request signed with `X-JDPP-Sig` over `(method, path, body_sha256, ts)`; `ts` skew ≤ 60 s.

### 6.2 Authorization

- JDPP service must hold scope `srem:exec:profile:*` to call profiling ops.
- User token must hold `incident:respond` on the target tenant + namespace.
- For Op-5 (`pod_lifecycle_request`), user must additionally hold `incident:mutate:prod` and JDPP must supply a CHNG-XX-approved `proposal_id`.
- SREM is the **policy enforcement point**; JDPP requests, SREM allows or denies.

### 6.3 Operations

| ID | Op | Method/Path | Idempotency key |
|---|---|---|---|
| Op-1 | `exec_request` (run sandboxed signed command in a pod) | `POST /v2/exec` | `sha256(investigation_id + kind + attempt)` |
| Op-2 | `exec_status` (poll long-running exec) | `GET /v2/exec/{exec_id}` | n/a (read) |
| Op-3 | `exec_cancel` (cooperative termination) | `POST /v2/exec/{exec_id}/cancel` | `exec_id` |
| Op-4 | `artifact_stream_url` (signed URL for streaming output to Object Store) | `POST /v2/exec/{exec_id}/stream` | `exec_id` |
| Op-5 | `pod_lifecycle_request` (rollout restart, replica scale) — PROF-06 use only, requires prior CHNG approval | `POST /v2/lifecycle` | `sha256(proposal_id + action + target)` |

### 6.4 Op-1 — `exec_request` v2

**Request schema.**

```json
{
  "schema_version": "2.0",
  "investigation_id": "uuid",
  "target": {
    "cluster": "string",
    "namespace": "string",
    "pod": "string",
    "container": "string"
  },
  "command_template": "async-profiler.v1 | jmap.heap.v1 | jstack.v1 | jfr.start.v1",
  "command_args": {
    "duration_ms": 30000,
    "event": "cpu|wall|alloc|lock",
    "output": "stream"
  },
  "budget_ms": 60000,
  "overhead_cap_pct": 5,
  "stream_target_uri": "s3://jdpp-artifacts/<tenant>/<inv>/<kind>",
  "trace_context": { "traceparent": "...", "tracestate": "..." }
}
```

Notes:

- `command_template` is a **named, signed template** registered with SREM; JDPP cannot send a raw shell command. The agent harness does not author the template — the MCP tool layer chooses from a fixed allowlist.
- `overhead_cap_pct` is enforced by SREM via cgroup observation; if exceeded, SREM emits Op-3 cancel internally.
- `stream_target_uri` is populated by JDPP. **SREM-XX uploads directly to S3** (Q2 decision); JDPP later pulls from S3 by `artifact.uri`. No direct JDPP→pod streaming.

**Response (success).**

```json
{
  "exec_id": "uuid",
  "state": "RUNNING|COMPLETED|FAILED|CANCELED|DENIED",
  "started_at": "rfc3339",
  "stream_url": "https://...",
  "artifact": {
    "uri": "s3://...",
    "sha256": "hex",
    "bytes": 12345678,
    "truncated": false,
    "exit_code": 0
  }
}
```

When `truncated: true`, downstream Skills tag emitted Findings with `quality_flag: truncated` (Q3 decision; see EC-C-03).

**Error codes.**

| Code | HTTP | Retryable | Meaning |
|---|---|---|---|
| `AUTH_DENIED` | 403 | no | SPIFFE or OIDC scope insufficient |
| `POLICY_DENIED` | 403 | no | Allowed scopes but policy (cooldown, blast-radius, env=prod-locked) blocks |
| `TARGET_NOT_FOUND` | 404 | no | Pod gone before exec |
| `TEMPLATE_UNKNOWN` | 400 | no | `command_template` not in registry |
| `BUDGET_REJECTED` | 409 | no | `budget_ms` or `overhead_cap_pct` outside allowed range |
| `IN_FLIGHT` | 409 | no | Same idempotency key already running; returns existing `exec_id` |
| `TARGET_UNHEALTHY` | 409 | no | Pod CrashLoopBackOff / Pending |
| `SREM_BUSY` | 503 | yes | SREM rate-limited; client may retry with backoff |
| `INTERNAL` | 500 | yes | Transient infra |

**SLA.**

| Metric | Value |
|---|---|
| p50 latency (accepted → RUNNING) | ≤ 500 ms |
| p95 latency (accepted → RUNNING) | ≤ 2 s |
| Client timeout | 5 s for accept; capture body handled async via Op-2 |
| Retry policy | On `SREM_BUSY` / `INTERNAL` only; exponential backoff 1s/2s/4s, max 3 attempts; idempotency key reused |

**Audit events (emitted by JDPP).**

- `srem.exec.requested` — at send
- `srem.exec.accepted` — on `RUNNING`
- `srem.exec.completed` — on `COMPLETED`
- `srem.exec.denied` — on `AUTH_DENIED` | `POLICY_DENIED`
- `srem.exec.failed` — on terminal failure

(SREM emits its own audit chain independently; cross-reference via `exec_id`.)

### 6.5 Op-2 `exec_status` — stub

Read-only poll. Returns the same state envelope as Op-1. Idempotent by definition. Detailed schema authoring pending.

### 6.6 Op-3 `exec_cancel` — stub

Cooperative cancel. Required to satisfy NFR-G-07 (kill-switch SLO ≤ 2 s p95). Returns final state after the cooperative termination handshake. Detailed schema authoring pending.

### 6.7 Op-4 `artifact_stream_url` — stub

Issues a signed URL for SREM-XX to stream capture output to the JDPP-owned S3 bucket. Detailed schema authoring pending. Resumable upload is SREM's internal concern (Q2 decision).

### 6.8 Op-5 `pod_lifecycle_request` — special handling

Op-5 is the only path by which JDPP causes a production mutation. Required fields:

- `proposal_id` referencing a CHNG-XX-approved proposal whose status is `APPROVED` and whose `target` matches the request.
- User identity that approved (subject + scope).

SREM verifies the approval directly with CHNG-XX (does not trust JDPP-supplied status) and rechecks scope `incident:mutate:prod` on the user. Per Q5, this verification has **no environment fast-path**; staging requires approval too.

Op-5 is **not exercised by PROF-06 through MVP / Post-MVP-Q1 / Post-MVP-Q2** (Q9 decision — PROF-06 outputs comment-only PRs through this period). Detailed Op-5 schema authoring pending alongside the post-MVP-Q3 auto-mutation rollout.

### 6.9 Failure modes

Cross-references to [13-prof-edge-cases.md](13-prof-edge-cases.md):

- `EC-I-02` SREM unavailable / circuit-broken
- `EC-T-01` RBAC denial at API (not at SREM)
- `EC-R-01..05` guardrail denials → surface as `POLICY_DENIED`
- `EC-C-02 / EC-C-04 / EC-C-06` capture-side failures

### 6.10 Backward compatibility

- v2 supports v1 `command_template` names as aliases until 2026-Q3.
- Breaking changes require a new major path (`/v3/...`), two-quarter overlap, `Sunset:` header.
- JDPP MUST tolerate unknown response fields.

### 6.11 Sequence diagram

`docs/architecture/diagrams/c-srem-exec.mmd` (D-12). Op-1 lifecycle including SREM-owned S3 upload (Q2).

### 6.12 Open questions

None at this revision — all C-SREM design points are decided (Q2 / Q3 / Q5 / Q9 in SPEC §7.2).

## 7. Stub contracts

Each stub below lists its operations and any decided design points, pending detailed template expansion.

### 7.1 C-ORCH — Workflow Orchestrator (stub)

- **Direction:** BIDIRECTIONAL. ORCH-XX → JDPP triggers (`POST /v1/investigations`); JDPP → ORCH-XX callbacks (`POST <callback_url>`).
- **Ops:** `trigger_investigation`, `callback_findings_ready`, `callback_proposal_ready`, `callback_failed`.
- **Sequence diagram:** D-10 `inc01-full-investigation.mmd`.
- **Failure modes:** EC-I-01 (callback unreachable).

### 7.2 C-OBS — Observability MCP (stub, read-only)

- **Direction:** OUT.
- **Transport:** MCP-over-HTTP. **Read-only by contract** (preserves Findings-only invariant; OBS-XX cannot mutate JDPP state).
- **Ops:** `query_metrics`, `query_logs`, `query_traces` (each scoped to a time window + tenant).
- **Failure modes:** EC-I-03 (degraded enrichment → Finding flagged `EnrichmentMissing`).

### 7.3 C-RCA — RCA Agent (stub, IN)

- **Direction:** IN.
- **Ops:** `invoke_subinvestigation` (RCA-XX → JDPP), `findings_export` (JDPP → RCA-XX).
- **Q6 decided:** `delegation_depth>1` → warn-and-proceed. Telemetry counter `jdpp_delegation_depth_exceeded_total`.
- **Loop-prevention:** see §5.3.

### 7.4 C-CODE — Code Intel MCP (stub)

- **Direction:** OUT.
- **Transport:** MCP-over-HTTP.
- **Ops:** `locate_source` (frame[] → file:line[]), `open_pr` (comment-only through MVP/Q1/Q2 per Q9).
- **Q4 decided:** CODE-XX has tenant source access. When source is unavailable, the Proposal records a library-upgrade recommendation rather than a code patch.
- **Sequence diagram:** D-13 `c-code-pr-flow.mmd`.
- **Failure modes:** EC-I-04 (no source — fallback to lib upgrade).

### 7.5 C-FIX — Auto-fixer (stub)

- **Direction:** OUT.
- **Ops:** `submit_proposal` (FIX-XX consumes Proposals from PROF-06).
- **Q9 decided:** comment-only PRs through MVP / Q1 / Q2. Auto-mutation deferred to Q3.
- **Failure modes:** EC-I-05 (policy / language unsupported).

### 7.6 C-CHNG — Change Management (stub)

- **Direction:** OUT.
- **Ops:** `submit_proposal`, `approval_status`, `verify_approval` (called by SREM-XX during Op-5 cross-check).
- **Q5 decided:** staging always requires approval. No env-conditional fast-path.
- **Sequence diagram:** D-14 `c-chng-approval.mmd`.
- **Failure modes:** EC-I-06 (approval denied → terminal).

### 7.7 C-SOP — SOP Knowledge Base (stub)

- **Direction:** OUT.
- **Transport:** MCP-over-HTTP.
- **Ops:** `retrieve` (RAG grounding for Proposal synthesis), `feedback` (post-resolution back-feed; post-MVP-Q3 per PRD 05).
- **PII:** anonymization required before back-feed.

## 8. Cross-contract policies

### 8.1 Production-mutation gate

Any state-changing call from JDPP to a production-affecting system MUST traverse all three of:

1. **CHNG-XX approval** — recorded `proposal_id` with status `APPROVED`.
2. **SREM-XX execution** — JDPP cannot side-channel `kubectl` / git / cloud APIs.
3. **Audit log** — paired events `chng.approved` + `srem.exec.requested` with matching `proposal_id`.

Enforced by SREM-XX rechecking with CHNG-XX (does not trust JDPP's claim). Violations are infrastructure incidents.

Q9 reminder: until post-MVP-Q3, PROF-06 produces comment-only PRs only — Op-5 of C-SREM is not exercised by PROF-06 during this period.

### 8.2 Findings export policy

| Finding category | RCA-XX | ORCH-XX | FIX-XX | SOP-XX (back-feed) |
|---|---|---|---|---|
| Thread (THR-*) | yes | summary only | yes (for PROF-06) | post-resolution, anonymized |
| Heap (HEAP-*) | yes | summary only | yes (for PROF-06) | post-resolution, anonymized |
| Capture-failure (`CaptureFailedOOM`, …) | yes | yes (escalation) | no | no |
| Guardrail-denied (PROF-05) | no | yes | no | no |

### 8.3 Loop-prevention

- JDPP may be invoked by RCA-XX. Cross-invocation back into RCA-XX from inside an investigation is **allowed but warned** (Q6).
- `incident_id` carries a `delegation_depth` field. When `delegation_depth > 1`, JDPP logs a `harness.delegation.depth_exceeded` warning event and proceeds. Telemetry counter `jdpp_delegation_depth_exceeded_total` is emitted.
- Idempotency keys derived from `incident_id` collapse duplicate triggers regardless of depth.

## Appendix A — JSON Schema files index

To be added as detailed schemas are authored. C-SREM v2 Op-1 schema is canonical; other contracts pending.

## Appendix B — Sequence diagrams index

| Diagram | Contract |
|---|---|
| D-11 [aiops-integration-overview.mmd](diagrams/aiops-integration-overview.mmd) | overview (this doc §3) |
| D-12 [c-srem-exec.mmd](diagrams/c-srem-exec.mmd) | C-SREM Op-1 |
| D-13 [c-code-pr-flow.mmd](diagrams/c-code-pr-flow.mmd) | C-CODE |
| D-14 [c-chng-approval.mmd](diagrams/c-chng-approval.mmd) | C-CHNG |
| D-10 [inc01-full-investigation.mmd](diagrams/inc01-full-investigation.mmd) | C-ORCH composite |
