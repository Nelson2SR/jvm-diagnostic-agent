# 11 — PROF Workflows

**Status:** Draft. Worked example: `W-PROF-01` (full step-by-step contract + F1..F9 failure paths). Other workflows (`W-PROF-02..07`, `W-INC-01`) are framed with happy-path mermaid diagrams + decided-points + `status: stub` for the detailed contract tables.

## 1. Purpose

Defines the end-to-end workflows that the JDPP control plane executes for each PROF-XX requirement. Each workflow:

- has a single canonical happy path (diagram embedded in this doc),
- enumerates the failure paths (`F1..Fn`) and binds each one to an EC entry in [13-prof-edge-cases.md](13-prof-edge-cases.md),
- references the contracts in [12-aiops-integration-contracts.md](12-aiops-integration-contracts.md) for every cross-module hop,
- references the Skills in [10-jvm-skills-catalog.md](10-jvm-skills-catalog.md) for every artifact-analysis step,
- is implementable as a parametrized state-machine test (per SPEC §9.1 workflow row in the pattern matrix).

### 1.1 Architecture invariants reaffirmed

1. **Findings-only** — workflows pass `findings_ref` (not artifact bytes) to the agent harness and to ORCH-XX callbacks.
2. **Deterministic vs AI-driven** — capture, archiving, Skill execution, and Guardrail evaluation are deterministic; only PROF-06 proposal synthesis is AI-driven.
3. **Tool-mediated side effects** — every external hop goes through an MCP tool / sibling adapter.
4. **Stable contracts** — workflows refer to contracts by ID and version; in-workflow schema changes are not permitted without a contract-version bump.
5. **Human-in-the-loop** — W-PROF-06 ends at a comment-only PR through MVP / Post-MVP-Q1 / Post-MVP-Q2 (Q9). Production mutations require CHNG-XX approval (W-PROF-06 §F4).

## 2. Common workflow elements

### 2.1 Actors

ORCH-XX, JDPP API, Investigation Service, Guardrail (PROF-05), MCP Tool Surface, Skill Runner, Agent Harness, SREM-XX, OBS-XX, CODE-XX, FIX-XX, CHNG-XX, SOP-XX, RCA-XX, Object Store (S3), Findings Store, Audit Log.

### 2.2 Correlation IDs

- `incident_id` — assigned by ORCH-XX, propagates through every hop.
- `investigation_id` — assigned by JDPP API, one per ORCH trigger.
- `artifact_id` — assigned by SREM-XX after upload to S3.
- `finding_id` — derived from `(artifact_sha256, skill_id, skill_version, payload-hash)` per SPEC §5.2.2.
- `proposal_id` — assigned by CHNG-XX when a Proposal is approved.

### 2.3 Audit-event taxonomy

| Domain | Event prefix |
|---|---|
| API ingress | `api.req.*`, `api.resp.*` |
| Investigation lifecycle | `inv.*` |
| Guardrail | `guardrail.*` |
| SREM | `srem.exec.*` |
| Skill execution | `skill.run.*` |
| Agent harness | `harness.*` |
| CODE / FIX / CHNG | `code.*`, `fix.*`, `chng.*` |
| Cooldown / lifecycle | `cooldown.*`, `artifact.*` |

### 2.4 Idempotency keys

Per-tool-call keys are listed in each contract (C-SREM §6.3 etc.). Workflows derive keys from `(investigation_id, kind, attempt)` or `(proposal_id, action, target)` so retries collapse cleanly.

### 2.5 Timeout & retry policy

Default policy (overridable per Skill / per Op): client timeout matches the contract SLA p95 × 1.5, with exponential backoff 1s/2s/4s on retryable codes only, max 3 attempts. Per-Op overrides live in [12-aiops-integration-contracts.md](12-aiops-integration-contracts.md).

### 2.6 Investigation state machine

Embedded diagram (`docs/architecture/diagrams/prof-state-machine.mmd`, D-02):

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CAPTURING : capture authorized
    PENDING --> FAILED : F1 auth denied / F2 budget exceeded
    CAPTURING --> READY_FOR_ANALYSIS : artifact uploaded
    CAPTURING --> READY_FOR_ANALYSIS : F6 truncated (flag=truncated)
    CAPTURING --> FAILED : F3 timeout / F7 OOMKilled / F4 SREM error
    CAPTURING --> CANCELLED : F5 kill-switch
    READY_FOR_ANALYSIS --> ANALYZING
    ANALYZING --> FINDINGS_READY
    ANALYZING --> FAILED : F8 skill crash
    FINDINGS_READY --> PROPOSING : PROF-06 invoked
    FINDINGS_READY --> COMPLETED : no proposal requested
    PROPOSING --> PROPOSAL_READY
    PROPOSING --> FAILED : F9 CODE/CHNG unreachable
    PROPOSAL_READY --> COMPLETED
    FAILED --> [*]
    CANCELLED --> [*]
    COMPLETED --> [*]
```

Q3 decision (truncated artifacts): no distinct `PARTIAL` state. Truncated captures land in `READY_FOR_ANALYSIS` with `quality_flag: truncated` propagated into every Finding.

## 3. Per-workflow template

```
ID:                W-PROF-0X
Trigger:           <who/what initiates; precondition>
Goal:              <terminal state that counts as success>
Actors:            <ordered list>
Preconditions:     <auth, tenant, quota, target pod healthy enough to profile>
Postconditions:    <Findings persisted, artifacts archived, audit complete>

Happy-path sequence (mermaid `sequenceDiagram`)

Step-by-step contract (per edge): Tool/API, idempotency key, audit event, timeout, retry

Failure paths (F1..Fn): trigger → handling → terminal state → user-visible message,
  each linked to an EC entry in 13-prof-edge-cases.md.

Findings emitted, Artifacts produced, SLA budget, Open questions.
```

## 4. Workflow roster

| ID | Title | Status | Diagram |
|---|---|---|---|
| `W-PROF-01` | Triggered profiling capture | **worked** (§5) | D-03 |
| `W-PROF-02` | Thread dump intelligence | stub (§6) | D-04 |
| `W-PROF-03` | Heap dump leak detection | stub (§7) | D-05 |
| `W-PROF-04` | Flame graph generation & parsing | stub (§8) | D-06 |
| `W-PROF-05` | Guardrail enforcement (cross-cutting) | stub (§9) | D-07 |
| `W-PROF-06` | Remediation proposal | stub (§10) | D-08 |
| `W-PROF-07` | Artifact archiving (cross-cutting) | stub (§11) | D-09 |
| `W-INC-01` | Composite incident investigation | stub (§12) | D-10 |

**Roster total: 8 workflows.** 1 worked, 7 stub.

## 5. Worked workflow — W-PROF-01 (Triggered profiling capture)

### 5.1 Trigger

ORCH-XX posts to `POST /v1/investigations` with:

```json
{
  "incident_id": "uuid",
  "target": { "cluster": "...", "namespace": "...", "pod": "...", "container": "..." },
  "profile_kind": "thread | heap | jfr | flamegraph",
  "requester": "<user-token-subject>"
}
```

### 5.2 Goal

Profiling artifact captured, validated, archived (PROF-07), Finding-eligible, audit-complete. No production mutation outside the SREM-XX-authorized path.

### 5.3 Actors

ORCH-XX, JDPP API, Investigation Service, MCP tool `profile_capture`, SREM-XX, Target Pod (JVM), Object Store, Findings Store, Audit Log.

### 5.4 Preconditions

- Tenant has profiling entitlement for target namespace (RBAC check).
- Target pod `Running`, JVM version detectable.
- PROF-05 guardrail check passes (W-PROF-05 §9).

### 5.5 Postconditions

- Artifact present in Object Store with manifest (`sha256`, `jvm_version`, `capture_kind`, `duration_ms`).
- `artifact_id` registered in Findings Store with state `READY_FOR_ANALYSIS`.
- Audit chain: `inv.created` → `guardrail.evaluated` → `srem.exec.requested` → `srem.exec.completed` → `artifact.archived`.

### 5.6 Happy-path sequence

Embedded (`docs/architecture/diagrams/prof01-capture-sequence.mmd`, D-03):

```mermaid
sequenceDiagram
    autonumber
    participant ORCH as ORCH-XX (n8n)
    participant API as JDPP API
    participant INV as Investigation Svc
    participant GR as Guardrail (W-PROF-05)
    participant MCP as MCP tool: profile_capture
    participant SREM as SREM-XX
    participant POD as Target Pod (JVM)
    participant OBJ as Object Store
    participant FS as Findings Store
    participant AUD as Audit Log

    ORCH->>API: POST /v1/investigations
    API->>INV: create(incident_id, target, kind)
    INV->>AUD: inv.created
    INV->>GR: evaluate(target, kind, duration)
    GR-->>INV: ALLOW (budget=30s, overhead_cap=5%)
    INV->>AUD: guardrail.evaluated
    INV->>MCP: profile_capture(target, kind, 30s)
    MCP->>SREM: exec_request(podRef, cmd=async-profiler/jmap/jstack)
    SREM->>AUD: srem.exec.requested
    SREM->>POD: kubectl exec (signed, audited)
    POD-->>SREM: stdout stream (artifact bytes)
    SREM->>OBJ: stream upload (chunked)
    SREM-->>MCP: {artifact_uri, sha256, bytes}
    SREM->>AUD: srem.exec.completed
    MCP->>FS: register_artifact(artifact_uri, manifest)
    FS-->>MCP: artifact_id, state=READY_FOR_ANALYSIS
    MCP->>AUD: artifact.archived
    MCP-->>INV: {artifact_id}
    INV-->>API: 202 Accepted {investigation_id, artifact_id}
    API-->>ORCH: 202 Accepted
```

### 5.7 Step-by-step contract

| # | Edge | Tool/API | Idempotency key | Audit | Timeout | Retry |
|---|---|---|---|---|---|---|
| 1 | ORCH → API | `POST /v1/investigations` v1 | `sha256(incident_id+target+kind+requester)` | `api.req` | 5 s | none (sync) |
| 2 | INV → GR | local call | n/a | `guardrail.evaluated` | 200 ms | none |
| 3 | INV → MCP | `profile_capture` v1 | `inv_id+kind` | `mcp.call` | 60 s | 1 retry on transient SREM 5xx |
| 4 | MCP → SREM | `srem.exec_request` v2 (mTLS) | `inv_id+kind+attempt` | `srem.exec.requested` | per kind: thread 5 s, heap 120 s, jfr 60 s | none — SREM owns retries |
| 5 | SREM → POD | `kubectl exec` (SREM-signed) | — | `srem.exec.pod` | per kind | jitter-backoff 2× |
| 6 | SREM → OBJ | S3 multipart streaming (SREM-owned per Q2) | `inv_id+kind+attempt` | `obj.put` | 120 s | 3× on 5xx |
| 7 | MCP → FS | `register_artifact` v1 | `sha256(artifact)` | `artifact.archived` | 5 s | 3× idempotent |

### 5.8 Failure paths

| ID | Trigger | Handling | Terminal state | User-visible | EC link |
|---|---|---|---|---|---|
| F1 | Guardrail DENY (over budget / blast-radius / cooldown) | Skip MCP call; record reason | `ABORTED` / `FAILED` | "Profiling denied: `<reason>`" via ORCH callback | EC-R-01..05 |
| F2 | SREM auth denial (RBAC, signed-cmd mismatch) | No retry; surface as policy error | `FAILED` | "Authorization denied by SREM" | EC-T-01 |
| F3 | Target pod evicted / restarted during capture | Detect via SREM signal; mark artifact `PARTIAL`; XC-01 validates | `FAILED` if unparseable, else `ANALYZING` with `quality_flag: truncated` | "Pod restarted during capture; partial artifact may yield limited Findings" | EC-C-01 |
| F4 | Profiler agent crashes inside pod (JNI/SEGV) | SREM returns non-zero + tail stderr; no Findings; PROF-05 raises cooldown | `FAILED` | "Profiler crashed; cooldown applied" | EC-C-02 |
| F5 | Object Store 5xx persistent | Retry exhausted; orphan cleanup job scheduled | `FAILED` | "Artifact upload failed; will not retry" | EC-C-06 |
| F6 | Capture exceeds budget (Q1 = 30 s for thread, configured for others) | SREM SIGTERMs profiler; artifact truncated | `READY_FOR_ANALYSIS` with `quality_flag: truncated` (Q3) | "Truncated capture; analysis may be limited" | EC-C-03 |
| F7 | OOMKilled mid-capture | Cgroup signal; treated as F3 + bumped severity; emit `CaptureFailedOOM` Finding | `FAILED` | "Target was OOMKilled during capture" | EC-C-04 |
| F8 | Concurrent investigation for same pod already capturing | Dedup via idempotency key on step 1; return existing `investigation_id` | n/a | "Deduplicated to existing investigation" | EC-C-07 |
| F9 | JVM version unsupported (e.g., JDK 7) | Fail-fast at INV; do not call SREM | `FAILED` | "JDK 7 not supported" | EC-C-08 |

### 5.9 Findings emitted

None by this workflow directly (capture-only). XC-01 (artifact validation) is invoked by the next workflow.

### 5.10 Artifacts produced

One artifact of `profile_kind`; manifest in Findings Store.

### 5.11 SLA budget (p95)

| Segment | Budget |
|---|---|
| Trigger → Guardrail decision | 500 ms |
| Guardrail → SREM auth | 2 s |
| SREM → capture complete (thread) | 5 s |
| SREM → capture complete (heap, 32 GB cap) | 90 s |
| SREM → capture complete (jfr 30 s) | 35 s |
| Capture complete → archive complete | 30 s |
| **Total p95 thread** | **≤ 40 s** |
| **Total p95 heap (32 GB)** | **≤ 2 min** |

### 5.12 Resolved design points

- Q2 — SREM-XX executes capture and uploads directly to S3 (`stream_target_uri` populated by JDPP, written by SREM). JDPP pulls from S3 by `artifact.uri`. No direct JDPP→pod streaming.
- Q3 — Truncated artifacts (F6) tagged `quality_flag: truncated` on `READY_FOR_ANALYSIS`. No distinct `PARTIAL` state.

## 6. W-PROF-02 — Thread dump intelligence (stub)

- **Trigger:** artifact of `kind=thread_dump` is `READY_FOR_ANALYSIS`.
- **Happy path:** Skill Runner fan-out across `THR-01..THR-05` (MVP) in parallel. See D-04.
- **Diagram:** [diagrams/prof02-thread-analysis.mmd](diagrams/prof02-thread-analysis.mmd)
- **Failure paths (stub):** F1 XC-01 reject (EC-A-02), F2 Skill timeout (EC-N-02), F3 Skill panic (EC-N-03), F4 empty findings (EC-N-04), F5 mismatched JVM in multi-snapshot (EC-N-05).
- **Q8 reminder:** multi-snapshot Skills (THR-06/07, XC-02) are not auto-invoked; explicit MCP tool call required.

## 7. W-PROF-03 — Heap dump leak detection (stub)

- **Trigger:** artifact of `kind=hprof` is `READY_FOR_ANALYSIS`.
- **Happy path:** MAT parses dominator tree → fan-out across `HEAP-01..04`, `HEAP-10`, `GC-01..03`. See D-05.
- **Diagram:** [diagrams/prof03-heap-analysis.mmd](diagrams/prof03-heap-analysis.mmd)
- **Failure paths (stub):** F1 XC-01 reject (EC-A-01 / EC-A-06), F2 MAT OOM during dominator computation (EC-N-01), F3 Heap >32 GB MVP cap (EC-R-05 / EC-A-07), F4 Skill panic (EC-N-03).

## 8. W-PROF-04 — Flame graph generation & parsing (stub)

- **Trigger:** artifact of `kind=jfr | collapsed_stacks` is `READY_FOR_ANALYSIS`.
- **Happy path:** parser variant selection (XC-03) → JFR / async-profiler parse → `FLM-01..02` + `JFR-01..03`. See D-06.
- **Diagram:** [diagrams/prof04-flamegraph.mmd](diagrams/prof04-flamegraph.mmd)
- **Failure paths (stub):** F1 JFR chunk corruption (EC-A-04), F2 empty/single-idle-frame flamegraph (EC-N-06), F3 Skill timeout (EC-N-02).

## 9. W-PROF-05 — Guardrail enforcement (cross-cutting, stub)

Applies as a synchronous precondition to W-PROF-01 (capture) and as an asynchronous policy check to W-PROF-06 (any mutation proposal).

- **Diagram:** [diagrams/prof05-guardrail.mmd](diagrams/prof05-guardrail.mmd) (decision tree, D-07)
- **NFR origin:** [02-non-functional-requirements.md](../prds/02-non-functional-requirements.md) §NFR-G-01..07
- **Decision inputs:** tenant budget (NFR-G-05), per-pod cooldown (NFR-G-03), cluster concurrency cap (NFR-G-04), blast-radius rule (NFR-G-06), force-override + approved CHNG (NFR-G-06 escape hatch).
- **Outcomes:** `ALLOW`, `ALLOW + WARN`, `DENY` (with reason code).
- **Failure paths (stub):** F1 budget exceeded (EC-R-03), F2 cooldown active (EC-R-01), F3 concurrency cap (EC-R-02), F4 blast-radius DENY (EC-R-04), F5 heap-size cap (EC-R-05).

## 10. W-PROF-06 — Remediation proposal (stub)

- **Trigger:** `FINDINGS_READY` + caller requests proposal.
- **Happy path (MVP / Post-MVP-Q1 / Post-MVP-Q2 per Q9):** Findings → Agent Harness → CODE-XX `locate_source` → Proposal synthesis → FIX-XX comment-only PR. **No Op-5 mutation through this period.** See D-08.
- **Diagram:** [diagrams/prof06-remediation.mmd](diagrams/prof06-remediation.mmd)
- **Q4 fallback:** when CODE-XX has no source for a frame, the Proposal records a library-upgrade recommendation rather than a code patch (EC-I-04).
- **Failure paths (stub):** F1 LLM gateway timeout (EC-G-01), F2 tool-call schema violation (EC-G-02), F3 hallucinated Finding ref (EC-G-03), F4 CHNG denial (EC-I-06; Q3+ only), F5 FIX rejects (EC-I-05).

## 11. W-PROF-07 — Artifact archiving (cross-cutting, stub)

- **Trigger:** SREM-XX-uploaded artifact in S3 (per Q2).
- **Happy path:** SREM stream upload → redaction policy → S3 hot tier → 30-day TTL → S3 cold tier → 365-day TTL → delete. See D-09.
- **Diagram:** [diagrams/prof07-archiving.mmd](diagrams/prof07-archiving.mmd)
- **Q2 reminder:** disk pressure on the pod (EC-C-05) is owned by SREM-XX, not JDPP; JDPP receives a typed error on Op-1 and proceeds without local staging.
- **Failure paths (stub):** F1 S3 5xx persistent (EC-C-06), F2 redaction policy mismatch (catalog-pending EC), F3 cross-tenant artifact reference (EC-T-02).

## 12. W-INC-01 — Composite incident investigation (stub)

Top-level orchestration tying W-PROF-01 + W-PROF-03 + W-PROF-06 happy paths into a single PagerDuty-triggered narrative.

- **Trigger:** ORCH-XX receives PagerDuty alert and triggers JDPP with `delegation_depth=0`. Alternate entry: RCA-XX delegates with `delegation_depth=1` (Q6 — allow but warn; telemetry `jdpp_delegation_depth_exceeded_total`).
- **Happy path:** ORCH → JDPP API → Investigation (W-PROF-01) → Findings (W-PROF-03 heap path) → Proposal (W-PROF-06 comment-only PR) → ORCH callback → PagerDuty enrichment. See D-10.
- **Diagram:** [diagrams/inc01-full-investigation.mmd](diagrams/inc01-full-investigation.mmd)
- **Failure paths (stub):** F1 ORCH callback unreachable (EC-I-01), F2 SREM unavailable (EC-I-02), F3 OBS query failure → `EnrichmentMissing` flag (EC-I-03), F4 Slack delivery fallback to email (EC-I-07).

## 13. Cross-references

Per workflow, links to:

- PRD requirement section in [../prds/01-functional-requirements.md](../prds/01-functional-requirements.md) (forward — created in Phase 4): `PROF-01 §2`, `PROF-02 §3`, `PROF-03 §4`, `PROF-04 §5`, `PROF-05 §6`, `PROF-06 §7`, `PROF-07 §8`.
- Contracts in [12-aiops-integration-contracts.md](12-aiops-integration-contracts.md): `C-ORCH`, `C-SREM`, `C-OBS`, `C-CODE`, `C-FIX`, `C-CHNG`, `C-RCA`.
- Edge cases in [13-prof-edge-cases.md](13-prof-edge-cases.md): per-F-row links in §5.8 and per-workflow stub failure lists above.
- Skills in [10-jvm-skills-catalog.md](10-jvm-skills-catalog.md): per-workflow Skill IDs (THR-01..05 for W-PROF-02; HEAP-01..04 / HEAP-10 / GC-01..03 for W-PROF-03; FLM-01..02 / JFR-01..03 for W-PROF-04; XC-01 / XC-03 as gating across W-PROF-02/03/04).
