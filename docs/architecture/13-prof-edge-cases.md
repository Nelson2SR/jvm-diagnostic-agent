# 13 — PROF Edge-Case Catalog

**Status:** Draft. Worked example: `EC-C-04`. All other entries are catalogued (one-line summaries) and marked `status: stub` pending detailed authoring. Authoring order is driven by phase needs (capture-time ECs first, then artifact-integrity, then guardrail).

## 1. Purpose

Enumerates failure scenarios across the PROF-XX lifecycle and binds each to:

- The workflow failure path (`W-PROF-0X §F#`) that triggers it.
- The deterministic handling rule (state-machine outcome + audit chain + user-facing message).
- A test-fixture path under `tests/fixtures/edge_cases/` that *is* the spec for that scenario (per `CLAUDE.md` §4 and SPEC §9.1).

This catalog is the single source of truth for edge-case behavior. Skills, workflows, and contracts reference EC IDs rather than re-describing scenarios inline.

### 1.1 Architecture invariants reaffirmed

Edge-case handling preserves the five invariants from `CLAUDE.md` § Project-Specific Guidelines:

1. **Findings-only** — even partial / truncated / invalid artifacts surface as `quality_flag`-tagged Findings or `CaptureFailedX` Findings. The agent harness never inspects raw bytes.
2. **Deterministic vs AI-driven** — every EC entry specifies a deterministic detection rule. The harness reacts to the resulting Finding; it does not classify the failure itself.
3. **Tool-mediated side effects** — recovery actions (cooldown apply, escalation signal) flow through MCP tools.
4. **Stable contracts** — EC handling references `quality_flag`, `state`, and audit-event names that are versioned alongside the Finding envelope.
5. **Human-in-the-loop** — no automatic mutation is taken in response to an EC. Recovery is observability + cooldown only.

## 2. Categories

| Prefix | Category | Owner module | Workflow link |
|---|---|---|---|
| `EC-A` | Artifact integrity | Skill Runner (XC-01) | W-PROF-02/03/04 pre-analysis gate |
| `EC-C` | Capture-time | Investigation Svc + SremAdapter | W-PROF-01 §F1..F9 |
| `EC-N` | Analysis-time | Skill Runner | W-PROF-02/03/04 |
| `EC-G` | Agent-harness | Agent Harness | W-PROF-06 |
| `EC-I` | Integration | per-sibling ACL adapter | W-INC-01, W-PROF-06 |
| `EC-R` | Guardrail | Guardrail (PROF-05) | W-PROF-05 |
| `EC-T` | Tenancy / authorization | API Gateway + SremAdapter | all |

## 3. Per-edge-case template

```
ID:               EC-<cat>-NN
Title:            <short>
Severity:         BLOCKER | DEGRADED | NOMINAL-WITH-FLAG
Maps to PROF:     PROF-0X
Workflows:        W-PROF-0X §F#

Trigger:          <precise conditions>
Detection:        <how JDPP recognizes it; signal source>
Handling:         <deterministic response; state, audit, user message>
User-facing:      <Slack / report copy>
Telemetry:        <metric name(s), log fields, audit event(s)>
Findings impact:  <suppressed | partial | full | quality flag>
Test fixture:     <path under tests/fixtures/edge_cases/...>
Owner module:     <JDPP component>
```

## 4. Edge-case roster (39 entries)

> Status legend: **worked** = template-complete; **stub** = one-line summary only, pending authoring; **decided** = decision recorded in SPEC Q-rows but template not yet expanded.

### 4.1 Artifact integrity (EC-A)

| ID | Title | Severity | PROF | Workflow | Status |
|---|---|---|---|---|---|
| EC-A-01 | Corrupted hprof (truncated, bad magic, bad record length) | BLOCKER | PROF-03 | W-PROF-03 pre-analysis | stub |
| EC-A-02 | Truncated thread dump (cut mid-stack) | DEGRADED | PROF-02 | W-PROF-02 pre-analysis | stub |
| EC-A-03 | Mixed-encoding thread dump (UTF-8 / UTF-16 BOM) | DEGRADED | PROF-02 | W-PROF-02 pre-analysis | stub |
| EC-A-04 | JFR chunk corruption / unknown event class | DEGRADED | PROF-04 | W-PROF-04 pre-analysis | decided (Q-spec §7.2 — unknown event class is admitted with `quality_flag: jfr_unknown_event`; corruption rejected) |
| EC-A-05 | GC log with rotated / missing prefix (JDK ≥9 unified-log gaps) | DEGRADED | PROF-03 | W-PROF-03 | stub |
| EC-A-06 | Hprof from JDK 8 vs 21 — parser variant selection (XC-03 gating) | NOMINAL-WITH-FLAG | PROF-03 | W-PROF-03 pre-analysis | stub |
| EC-A-07 | Heap dump > 32 GB MVP cap | BLOCKER | PROF-03 / PROF-05 | W-PROF-01 §F2 (guardrail) | stub |

### 4.2 Capture-time (EC-C)

| ID | Title | Severity | PROF | Workflow | Status |
|---|---|---|---|---|---|
| EC-C-01 | Pod restart during capture | DEGRADED | PROF-01 | W-PROF-01 §F3 | stub |
| EC-C-02 | Profiler crash (JNI / SEGV) | BLOCKER | PROF-01 | W-PROF-01 §F4 | stub |
| EC-C-03 | Capture timeout / SIGTERM (truncated artifact) | NOMINAL-WITH-FLAG | PROF-01 | W-PROF-01 §F6 | decided (Q3 — `quality_flag: truncated` on `READY_FOR_ANALYSIS`) |
| EC-C-04 | OOMKilled mid-capture | BLOCKER | PROF-01 / PROF-05 | W-PROF-01 §F7 | **worked** (§5) |
| EC-C-05 | Disk pressure on pod (cannot stage local hprof) | BLOCKER | PROF-01 | W-PROF-01 §F3 | decided (Q2 — owned by SREM-XX, not JDPP; surfaces to JDPP as `POLICY_DENIED` / `TARGET_UNHEALTHY`) |
| EC-C-06 | Network partition during streaming upload | DEGRADED | PROF-07 | W-PROF-01 §F5 | stub |
| EC-C-07 | Concurrent capture deduplication | NOMINAL-WITH-FLAG | PROF-01 | W-PROF-01 §F8 | stub |
| EC-C-08 | Target JVM unsupported version (e.g., JDK 7) | BLOCKER | PROF-01 | W-PROF-01 §F9 | stub |
| EC-C-09 | GraalVM native image target (no JVM agent attach) | BLOCKER | PROF-01 | W-PROF-01 §F9 | stub (post-MVP — see PRD 05 Future) |
| EC-C-10 | PID 1 sidecar capture (signal handling differs) | DEGRADED | PROF-01 | W-PROF-01 §F4 | stub |

### 4.3 Analysis-time (EC-N)

| ID | Title | Severity | PROF | Workflow | Status |
|---|---|---|---|---|---|
| EC-N-01 | MAT OOM during dominator-tree computation | DEGRADED | PROF-03 | W-PROF-03 | stub |
| EC-N-02 | Skill timeout (per-Skill budget exceeded) | DEGRADED | PROF-02/03/04 | W-PROF-0X | stub |
| EC-N-03 | Skill panic / unhandled exception | DEGRADED | PROF-02/03/04 | W-PROF-0X | stub |
| EC-N-04 | Empty Findings from valid artifact (legitimate "healthy" result) | NOMINAL-WITH-FLAG | all | W-PROF-0X | stub |
| EC-N-05 | Multi-snapshot diff with mismatched JVM versions | DEGRADED | PROF-02 | W-PROF-02 | stub |
| EC-N-06 | Flamegraph empty / single dominant idle frame | NOMINAL-WITH-FLAG | PROF-04 | W-PROF-04 | stub |

### 4.4 Agent-harness (EC-G)

| ID | Title | Severity | PROF | Workflow | Status |
|---|---|---|---|---|---|
| EC-G-01 | LLM gateway timeout | DEGRADED | PROF-06 | W-PROF-06 | stub |
| EC-G-02 | Tool-call schema violation by harness (rejected by MCP) | DEGRADED | PROF-06 | W-PROF-06 | stub |
| EC-G-03 | Hallucinated Finding reference (Finding ID not in store) → rejected | DEGRADED | PROF-06 | W-PROF-06 | stub |
| EC-G-04 | Loop budget exhausted (max steps reached) | DEGRADED | PROF-06 | W-PROF-06 | stub |
| EC-G-05 | Confidence below delivery threshold | NOMINAL-WITH-FLAG | PROF-06 | W-PROF-06 | stub |

### 4.5 Integration (EC-I)

| ID | Title | Severity | PROF | Workflow | Status |
|---|---|---|---|---|---|
| EC-I-01 | ORCH callback URL unreachable (queue + retry) | DEGRADED | all | W-INC-01 | stub |
| EC-I-02 | SREM unavailable / circuit-broken | BLOCKER | PROF-01 | W-PROF-01 §F1 | stub |
| EC-I-03 | OBS-XX query failure (degraded enrichment) | NOMINAL-WITH-FLAG | PROF-02/03/04/06 | W-PROF-0X | stub |
| EC-I-04 | CODE-XX cannot locate source for hot method | NOMINAL-WITH-FLAG | PROF-06 | W-PROF-06 | decided (Q4 — proposal records library-upgrade recommendation) |
| EC-I-05 | FIX-XX rejects proposal (policy / language unsupported) | DEGRADED | PROF-06 | W-PROF-06 | stub |
| EC-I-06 | CHNG-XX approval denied (terminal state for any mutation) | BLOCKER | PROF-06 | W-PROF-06 | stub |
| EC-I-07 | Slack delivery failed (fallback to email per FR-RP) | DEGRADED | all | W-INC-01 | stub |

### 4.6 Guardrail (EC-R)

| ID | Title | Severity | PROF | Workflow | Status |
|---|---|---|---|---|---|
| EC-R-01 | Per-pod profiling cooldown | DEGRADED | PROF-05 | W-PROF-05 | stub |
| EC-R-02 | Cluster-wide concurrency cap | DEGRADED | PROF-05 | W-PROF-05 | stub |
| EC-R-03 | Tenant budget exceeded | DEGRADED | PROF-05 | W-PROF-05 | stub |
| EC-R-04 | Blast-radius rule (pod is sole healthy replica) | BLOCKER | PROF-05 | W-PROF-05 | stub |
| EC-R-05 | Heap dump on pod above heap-size cap (32 GB MVP) | BLOCKER | PROF-05 | W-PROF-05 | stub |

### 4.7 Tenancy / authorization (EC-T)

| ID | Title | Severity | PROF | Workflow | Status |
|---|---|---|---|---|---|
| EC-T-01 | RBAC denial at API (not at SREM) | BLOCKER | all | W-PROF-01 §F1 | stub |
| EC-T-02 | Cross-tenant artifact id reference | BLOCKER | all | W-PROF-02/03/04 | stub |
| EC-T-03 | Expired OIDC token mid-investigation | DEGRADED | all | W-INC-01 | stub |

**Roster total: 39 entries.** Status counts at this revision: 1 worked, 4 decided-but-stub, 34 stub.

## 5. Worked example — EC-C-04 (OOMKilled mid-capture)

| | |
|---|---|
| Severity | BLOCKER |
| Maps to PROF | PROF-01, PROF-05 |
| Workflows | W-PROF-01 §F7 |

### 5.1 Trigger

Target container receives `SIGKILL` from kubelet OOMKiller while the profiler is attached or while a heap dump is being written.

### 5.2 Detection

1. SREM-XX observes process exit code `137` + `reason=OOMKilled` from kubelet status.
2. Streaming upload to Object Store stops without `EOF` marker; SREM emits audit event `srem.exec.terminated.oom`.
3. Investigation Service receives `terminated` signal from MCP `profile_capture` call.

### 5.3 Handling

1. Abort current upload; mark artifact `INVALID_OOM`.
2. State machine: `CAPTURING` → `FAILED`.
3. Apply PROF-05 cooldown: same pod, same `profile_kind` blocked for `2 × default_cooldown` (tunable per NFR-G-03).
4. Emit `incident.escalation_signal` to ORCH-XX (the OOM itself is diagnostic — the pod was already in distress).
5. **Do NOT delete** partial artifact bytes already in Object Store. Flag for forensic review, retain per PROF-07 default retention.
6. Audit chain: `srem.exec.requested` → `srem.exec.terminated.oom` → `inv.failed.oom` → `cooldown.applied`.

### 5.4 User-facing

> Slack: "Investigation `<id>` failed — target pod `<ns/pod>` was OOMKilled during profiling. Cooldown applied. Escalating signal to incident channel." + link to partial-artifact retention record.

### 5.5 Telemetry

- Metric: `jdpp_capture_terminated_total{reason="oom_killed", profile_kind=...}` (counter)
- Log fields: `incident_id, investigation_id, pod, container, exit_code=137, bytes_uploaded`
- Audit events: `srem.exec.terminated.oom`, `inv.failed.oom`, `cooldown.applied`

### 5.6 Findings impact

No Findings from this artifact (XC-01 will reject as `INVALID_OOM`). The OOM itself becomes a Finding of type `CaptureFailedOOM` emitted by the Investigation Service (severity `HIGH`, confidence `1.0`) and forwarded to ORCH-XX as input to broader incident triage.

### 5.7 Test fixture

`tests/fixtures/edge_cases/ec_c_04_oomkilled/` — synthetic SREM trace + truncated hprof prefix + expected state-transition log.

### 5.8 Owner module

Investigation Service + SremAdapter (per SPEC §9.2 bounded contexts).

## Appendix A — fixture corpus mapping

To be populated as each EC entry is moved from `stub` to `worked`. Each entry's `Test fixture` row is the source of truth; this appendix is the inverted index.

| Fixture path | EC IDs |
|---|---|
| `tests/fixtures/edge_cases/ec_c_04_oomkilled/` | EC-C-04 |
| _…_ | _pending_ |

## Cross-references

- Workflows: [11-prof-workflows.md](11-prof-workflows.md)
- Skill FP guards that escalate to EC entries: [10-jvm-skills-catalog.md](10-jvm-skills-catalog.md)
- Guardrail policy origin: [02-non-functional-requirements.md](../prds/02-non-functional-requirements.md) §NFR-G-*
- Contract failure-mode references: [12-aiops-integration-contracts.md](12-aiops-integration-contracts.md)
