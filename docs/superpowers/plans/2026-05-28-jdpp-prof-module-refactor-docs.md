# JDPP PROF-Module Refactor — Doc Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Execute the documentation refactor specified in `docs/superpowers/specs/2026-05-28-jdpp-prof-module-refactor-design.md` — restructure PRDs around PROF-01..07, add 4 architecture docs (Skills catalog, workflows, integration contracts, edge cases), add 15 Mermaid diagrams.

**Architecture:** Documentation-only change. Source content for every target file already exists verbatim or near-verbatim inside the spec (sections §5.1–§5.7). Engineer transcribes spec sections into target files, then runs link-integrity and terminology audits between phases.

**Tech Stack:** Markdown, Mermaid (`.mmd`), PowerShell for grep verification on Windows. No code, no build, no tests.

**Source-of-truth shorthand:** `SPEC` = `docs/superpowers/specs/2026-05-28-jdpp-prof-module-refactor-design.md`.

**Phase order (per SPEC §6.1, leaves-first):**

1. Phase 1 — 15 Mermaid diagrams (D-01..D-15)
2. Phase 2 — 3 architecture leaf docs (`10-jvm-skills-catalog.md`, `12-aiops-integration-contracts.md`, `13-prof-edge-cases.md`)
3. Phase 3 — 1 architecture composite doc (`11-prof-workflows.md`)
4. Phase 4 — PRD updates (`01` → `02` → `04` → `03` → `05`)
5. Phase 5 — PRD overview (`00-product-overview.md`)
6. Phase 6 — Final cross-cutting audit (SPEC §8 acceptance criteria)

**Per-phase verification gates** (run before committing the phase):

- **G-LINK:** `Select-String -Path docs\**\*.md -Pattern '\]\([^)]*\)' | …` — every relative link target exists.
- **G-TERM:** `Select-String -Path docs\**\*.md -Pattern 'agent framework|LLM proxy|model router'` — must return zero matches inside text describing JDPP itself (allowed only inside a "patterns NOT adopted" or comparison context).
- **G-CAP:** Skill / Finding / Investigation / Proposal must be capitalized when referring to the platform concept.
- **G-MMD:** Each `.mmd` file opens without syntax error in VS Code Mermaid preview (or `mmdc -i file.mmd -o /tmp/out.svg` if mermaid-cli available).

---

## Phase 1 — Diagrams (D-01..D-15)

All files live in `docs/architecture/diagrams/`. One task per diagram. Each task: create file, paste/derive content from named SPEC section, render-check, commit.

> **Naming convention reminder:** filenames are exactly as listed in SPEC §5.6 (kebab-case, `.mmd`).

### Task 1: D-01 `prof-module-architecture.mmd`

**Files:**
- Create: `docs/architecture/diagrams/prof-module-architecture.mmd`

**Source:** SPEC §5.6 row D-01; component list comes from SPEC §5.7 "02-component-responsibilities update" + existing `docs/architecture/02-component-responsibilities.md`.

- [ ] **Step 1: Create file with Mermaid flowchart**

Required nodes (boxes): `API Gateway`, `Investigation Service`, `Skill Runner`, `Agent Harness`, `MCP Tool Surface`, `Findings Store`, `Artifact Store`, `Audit Log`. Required edges:

- API Gateway → Investigation Service (trigger)
- Investigation Service → Skill Runner (artifact refs)
- Skill Runner → Findings Store (Findings only)
- Investigation Service → Agent Harness (Findings only)
- Agent Harness → MCP Tool Surface (tool calls)
- MCP Tool Surface → (external sibling adapters cluster)
- All components → Audit Log (write-only)
- Artifact Store ↔ Skill Runner (read-only by Skill Runner)

```mermaid
flowchart LR
    API[API Gateway] --> INV[Investigation Service]
    INV --> SR[Skill Runner]
    SR -->|Findings| FS[Findings Store]
    INV -->|Findings only| AH[Agent Harness]
    AH --> MCP[MCP Tool Surface]
    MCP --> SIB((Sibling Adapters<br/>ORCH/SREM/OBS/CODE/<br/>FIX/CHNG/SOP/RCA))
    AS[(Artifact Store)] -.->|read-only| SR
    API --- AL[Audit Log]
    INV --- AL
    SR --- AL
    AH --- AL
    MCP --- AL
```

- [ ] **Step 2: Verify render**

Open file in VS Code, confirm Mermaid preview renders without error.

- [ ] **Step 3: Commit**

```
git add docs/architecture/diagrams/prof-module-architecture.mmd
git commit -m "docs(arch): add D-01 prof-module-architecture diagram"
```

---

### Task 2: D-02 `prof-state-machine.mmd`

**Files:**
- Create: `docs/architecture/diagrams/prof-state-machine.mmd`

**Source:** Investigation state machine described in SPEC §5.3 W-PROF-01 (states implied by F1..F9 failure rows) and §5.3 worked example.

- [ ] **Step 1: Create file**

States: `PENDING`, `CAPTURING`, `READY_FOR_ANALYSIS` (with `Truncated=true` substate annotation), `ANALYZING`, `FINDINGS_READY`, `PROPOSING`, `PROPOSAL_READY`, `COMPLETED`, `FAILED`, `CANCELLED`.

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

- [ ] **Step 2: Render check + commit**

```
git add docs/architecture/diagrams/prof-state-machine.mmd
git commit -m "docs(arch): add D-02 prof-state-machine diagram"
```

---

### Task 3: D-03 `prof01-capture-sequence.mmd`

**Files:**
- Create: `docs/architecture/diagrams/prof01-capture-sequence.mmd`

**Source:** SPEC §5.3 W-PROF-01 worked example (happy path through F0).

- [ ] **Step 1: Create file**

Actors: `ORCH-XX`, `JDPP API`, `Investigation Svc`, `Guardrail`, `SREM-XX`, `S3`, `Skill Runner`, `Audit Log`.

```mermaid
sequenceDiagram
    participant ORCH as ORCH-XX
    participant API as JDPP API
    participant INV as Investigation Svc
    participant G as Guardrail (PROF-05)
    participant SREM as SREM-XX
    participant S3
    participant SR as Skill Runner
    participant AL as Audit Log

    ORCH->>API: POST /investigations (incident_id, kind, pod_ref)
    API->>INV: create(state=PENDING)
    INV->>G: evaluate(budget, cooldown, blast_radius)
    G-->>INV: ALLOW
    INV->>SREM: exec_request(Op-1, stream_target_uri)
    SREM->>S3: stream upload artifact
    SREM-->>INV: exec_complete(artifact_uri)
    INV->>INV: state=READY_FOR_ANALYSIS
    INV->>SR: run skills(artifact_uri)
    SR->>S3: read artifact
    SR-->>INV: Findings[]
    INV->>AL: emit audit chain
    INV-->>API: investigation_complete
    API-->>ORCH: callback(findings_ref)
```

- [ ] **Step 2: Render check + commit**

```
git add docs/architecture/diagrams/prof01-capture-sequence.mmd
git commit -m "docs(arch): add D-03 prof01-capture-sequence diagram"
```

---

### Tasks 4–9: D-04..D-09 (workflow sequence diagrams)

For each diagram in the table below, repeat the same three steps used in Task 3:

1. Create file with the listed actors and a sequenceDiagram body derived from the named SPEC section.
2. Render-check.
3. Commit with `docs(arch): add D-XX <name> diagram`.

| Task | File | SPEC source | Required actors |
|---|---|---|---|
| 4 | `prof02-thread-analysis.mmd` | SPEC §5.3 W-PROF-02 | JDPP API, Investigation Svc, Skill Runner, THR-01..05 Skills, Findings Store, Audit Log |
| 5 | `prof03-heap-analysis.mmd` | SPEC §5.3 W-PROF-03 | Investigation Svc, Skill Runner, MAT analyzer, HEAP-01..04 + HEAP-10 + GC-01..03 Skills, Findings Store |
| 6 | `prof04-flamegraph.mmd` | SPEC §5.3 W-PROF-04 | Investigation Svc, Skill Runner, JFR parser, async-profiler parser, FLM-01..02 + JFR-01..03 Skills, Findings Store |
| 7 | `prof05-guardrail.mmd` (**flowchart**, not sequence) | SPEC §5.3 W-PROF-05 + §5.7.2 NFR-G-01..07 | Decision nodes: budget? cooldown? concurrency cap? blast radius? force flag? → ALLOW / DENY / WARN |
| 8 | `prof06-remediation.mmd` | SPEC §5.3 W-PROF-06 + Q9 decision (comment-only PRs through MVP) | Investigation Svc, Agent Harness, CODE-XX, FIX-XX, CHNG-XX, optional SREM-XX (greyed: post-MVP-Q3) |
| 9 | `prof07-archiving.mmd` (**flowchart**) | SPEC §5.3 W-PROF-07 | SREM upload → S3 → retention policy → redaction policy → lifecycle (cold tier / TTL) |

**Per task — concrete starter for D-07 (guardrail flowchart):**

```mermaid
flowchart TD
    START([capture requested]) --> Q1{tenant budget<br/>available?}
    Q1 -- no --> DENY1[DENY: budget exceeded] --> END_D([end])
    Q1 -- yes --> Q2{pod cooldown<br/>elapsed?}
    Q2 -- no --> DENY2[DENY: cooldown active] --> END_D
    Q2 -- yes --> Q3{cluster concurrency<br/>< cap?}
    Q3 -- no --> DENY3[DENY: concurrency cap] --> END_D
    Q3 -- yes --> Q4{sole healthy<br/>replica?}
    Q4 -- yes --> Q5{force=true<br/>+ approved CHNG?}
    Q5 -- no --> DENY4[DENY: blast radius] --> END_D
    Q5 -- yes --> ALLOW
    Q4 -- no --> ALLOW([ALLOW]) --> END_A([end])
```

**Per task — concrete starter for D-08 (PROF-06 sequence):**

```mermaid
sequenceDiagram
    participant INV as Investigation Svc
    participant AH as Agent Harness
    participant CODE as CODE-XX
    participant FIX as FIX-XX
    participant CHNG as CHNG-XX
    participant SREM as SREM-XX

    INV->>AH: Findings ready
    AH->>CODE: locate_source(frame[])
    CODE-->>AH: source_refs[]
    AH->>AH: synthesize Proposal
    AH->>FIX: open comment-only PR (MVP/Q1/Q2)
    FIX-->>AH: pr_url
    Note over CHNG,SREM: post-MVP-Q3 only
    AH-->>CHNG: submit Proposal (Q3+)
    CHNG-->>SREM: exec on approval (Q3+)
```

**Per task — concrete starter for D-09 (archiving flowchart):**

```mermaid
flowchart LR
    POD[Source pod] --> SREM[SREM-XX capture]
    SREM -->|stream upload| S3[(S3 hot tier)]
    S3 -->|redaction policy| RED{contains PII?}
    RED -- yes --> SCRUB[redact / drop fields] --> S3R[(S3 redacted)]
    RED -- no --> S3R
    S3R -->|TTL 30d| COLD[(S3 cold tier)]
    COLD -->|TTL 365d| DEL([delete])
```

- [ ] Task 4 file created, rendered, committed
- [ ] Task 5 file created, rendered, committed
- [ ] Task 6 file created, rendered, committed
- [ ] Task 7 file created, rendered, committed
- [ ] Task 8 file created, rendered, committed
- [ ] Task 9 file created, rendered, committed

---

### Task 10: D-10 `inc01-full-investigation.mmd`

**Files:**
- Create: `docs/architecture/diagrams/inc01-full-investigation.mmd`

**Source:** SPEC §5.3 W-INC-01 composite (the cross-cutting orchestration: ORCH → JDPP → SREM → Skills → Agent → CODE → FIX → ORCH callback).

- [ ] **Step 1: Create file**

Combine the happy paths of W-PROF-01, W-PROF-02 or W-PROF-03 (pick W-PROF-03 — heap leak — as the example), and W-PROF-06 in a single sequenceDiagram. Show the optional RCA-XX entry at the top (per Q6: allow-but-warn) with a `delegation_depth=1` note.

- [ ] **Step 2: Render check + commit**

```
git add docs/architecture/diagrams/inc01-full-investigation.mmd
git commit -m "docs(arch): add D-10 inc01-full-investigation diagram"
```

---

### Task 11: D-11 `aiops-integration-overview.mmd`

**Files:**
- Create: `docs/architecture/diagrams/aiops-integration-overview.mmd`

**Source:** SPEC §5.5 contract list (C-ORCH, C-SREM, C-OBS, C-RCA, C-CODE, C-FIX, C-CHNG, C-SOP).

- [ ] **Step 1: Create file**

JDPP at center; one edge per contract, labeled with contract ID.

```mermaid
flowchart TB
    JDPP((JDPP))
    ORCH[ORCH-XX] ---|C-ORCH| JDPP
    SREM[SREM-XX] ---|C-SREM| JDPP
    OBS[OBS-XX] ---|C-OBS| JDPP
    RCA[RCA-XX] ---|C-RCA| JDPP
    CODE[CODE-XX] ---|C-CODE| JDPP
    FIX[FIX-XX] ---|C-FIX| JDPP
    CHNG[CHNG-XX] ---|C-CHNG| JDPP
    SOP[SOP-XX] ---|C-SOP| JDPP
```

- [ ] **Step 2: Render check + commit**

```
git add docs/architecture/diagrams/aiops-integration-overview.mmd
git commit -m "docs(arch): add D-11 aiops-integration-overview diagram"
```

---

### Tasks 12–14: D-12, D-13, D-14 (per-contract sequences)

Repeat the Task 3 three-step pattern.

| Task | File | SPEC source | Lifecycle |
|---|---|---|---|
| 12 | `c-srem-exec.mmd` | SPEC §5.5.4 C-SREM Op-1..Op-5 | Op-1 `exec_request` → SREM uploads to S3 → JDPP pulls; show Q2 decision (SREM-managed upload) |
| 13 | `c-code-pr-flow.mmd` | SPEC §5.5 C-CODE | frame → `locate_source` → source_ref → comment-only PR (Q4/Q9) |
| 14 | `c-chng-approval.mmd` | SPEC §5.5 C-CHNG | Proposal submit → approval gate → SREM cross-check (Q5: no staging fast-path) |

- [ ] Task 12 file created, rendered, committed
- [ ] Task 13 file created, rendered, committed
- [ ] Task 14 file created, rendered, committed

---

### Task 15: D-15 `findings-data-model.mmd`

**Files:**
- Create: `docs/architecture/diagrams/findings-data-model.mmd`

**Source:** SPEC §5.2 Skills catalog, especially Findings envelope and HEAP-02 worked example.

- [ ] **Step 1: Create file**

```mermaid
classDiagram
    class Finding {
      +string id
      +string skill_id
      +string skill_version
      +int schema_version
      +Severity severity
      +Confidence confidence
      +string[] quality_flag
      +EvidenceRef[] evidence
      +map payload
    }
    class EvidenceRef {
      +string artifact_uri
      +string locator
      +string kind
    }
    class Severity {
      <<enum>>
      LOW
      MEDIUM
      HIGH
      CRITICAL
    }
    class Confidence {
      <<enum>>
      LOW
      MEDIUM
      HIGH
    }
    class ThreadDeadlockPayload
    class ClassloaderLeakPayload
    class GcStormPayload
    Finding "1" --> "*" EvidenceRef
    Finding <|-- ThreadDeadlockPayload
    Finding <|-- ClassloaderLeakPayload
    Finding <|-- GcStormPayload
```

- [ ] **Step 2: Render check + commit**

```
git add docs/architecture/diagrams/findings-data-model.mmd
git commit -m "docs(arch): add D-15 findings-data-model diagram"
```

---

### Phase 1 verification gate

- [ ] All 15 `.mmd` files exist:

```powershell
$expected = @(
  'prof-module-architecture','prof-state-machine','prof01-capture-sequence',
  'prof02-thread-analysis','prof03-heap-analysis','prof04-flamegraph',
  'prof05-guardrail','prof06-remediation','prof07-archiving','inc01-full-investigation',
  'aiops-integration-overview','c-srem-exec','c-code-pr-flow','c-chng-approval',
  'findings-data-model'
)
$expected | ForEach-Object {
  $p = "docs/architecture/diagrams/$_.mmd"
  if (-not (Test-Path $p)) { "MISSING: $p" } else { "OK: $p" }
}
```
Expected: 15 lines, all `OK:`.

- [ ] Update `docs/architecture/diagrams/README.md`: add a one-line entry per new diagram pointing to its embedding doc (SPEC §5.6 final note).

- [ ] Commit:

```
git add docs/architecture/diagrams/README.md
git commit -m "docs(arch): index new diagrams D-01..D-15 in diagrams/README"
```

---

## Phase 2 — Architecture leaf docs

Each task: create the file by transcribing the matching SPEC section into the target file, with section headers and tables intact. Verify links to diagrams (Phase 1) and to sibling docs.

### Task 16: `10-jvm-skills-catalog.md`

**Files:**
- Create: `docs/architecture/10-jvm-skills-catalog.md`

**Source:** SPEC §5.2 (Skills catalog) — including §5.2.1 doc outline, §5.2.2 Skill template, §5.2.3 the 32-Skill table (THR-01..10, HEAP-01..10, JFR-01..06, FLM-01..04, GC-01..04, XC-01..03), §5.2.4 HEAP-02 worked example.

- [ ] **Step 1: Transcribe outline + template**

Copy SPEC §5.2.1 (doc outline) as the file's `## 1. Outline` section. Copy SPEC §5.2.2 (Skill template) as `## 2. Skill template`.

- [ ] **Step 2: Transcribe Findings envelope + embed D-15**

Use the envelope description from SPEC §5.2 §2.2. Embed `diagrams/findings-data-model.mmd`:

```markdown
![Findings data model](diagrams/findings-data-model.mmd)
```

- [ ] **Step 3: Transcribe full catalog table**

Copy SPEC §5.2.3 (the 32-row table) verbatim into `## 3. Catalog`. Each row already carries: ID, name, MVP flag, category, FP guards, fixture corpus ref.

- [ ] **Step 4: Transcribe HEAP-02 worked example**

Copy SPEC §5.2.4 HEAP-02 entry verbatim into `## 4. Detailed Skill entries` as the first sub-section. Add stub sub-sections (per template) for each remaining MVP Skill (THR-01..05, HEAP-01/03/04/10, GC-01..03, FLM-01..02, JFR-01..03, XC-01). Each stub must include all template fields filled from the catalog row — no `TBD`.

- [ ] **Step 5: Cross-links**

Append `## 5. Cross-references`: link to `12-aiops-integration-contracts.md` (export policy), `13-prof-edge-cases.md` (FP guards → EC entries), `06-data-model-apis.md` (Finding schema).

- [ ] **Step 6: Embed D-01**

```markdown
![JDPP module architecture](diagrams/prof-module-architecture.mmd)
```

in `## 1. Outline`.

- [ ] **Step 7: Verify**

```powershell
Select-String -Path docs\architecture\10-jvm-skills-catalog.md -Pattern 'TBD|TODO|fill in'
```
Expected: no matches.

```powershell
Select-String -Path docs\architecture\10-jvm-skills-catalog.md -Pattern '(THR|HEAP|JFR|FLM|GC|XC)-\d{2}' | Group-Object Line | Measure-Object
```
Expected count: at least 32 distinct Skill IDs referenced.

- [ ] **Step 8: Commit**

```
git add docs/architecture/10-jvm-skills-catalog.md
git commit -m "docs(arch): add 10-jvm-skills-catalog (32 Skills, HEAP-02 worked)"
```

---

### Task 17: `12-aiops-integration-contracts.md`

**Files:**
- Create: `docs/architecture/12-aiops-integration-contracts.md`

**Source:** SPEC §5.5 (Integration contracts) — outline §5.5.1, per-contract template §5.5.2, contracts list §5.5.3, C-SREM worked example §5.5.4 (Op-1..Op-5, JSON schemas, error codes, SLA), cross-cutting policies §5.5.5 (mutation gate, Findings export, loop-prevention).

- [ ] **Step 1: Transcribe outline + template + contract list**

Copy §5.5.1, §5.5.2, §5.5.3 into the file's `## 1. Outline`, `## 2. Per-contract template`, `## 3. Contract roster`.

- [ ] **Step 2: Embed D-11**

```markdown
![AIOps integration overview](diagrams/aiops-integration-overview.mmd)
```
in `## 3. Contract roster`.

- [ ] **Step 3: Transcribe C-SREM worked example**

Copy SPEC §5.5.4 verbatim into `## 4.C-SREM` including all five Operations (Op-1 exec_request, Op-2 status, Op-3 cancel, Op-4 stream failover, Op-5 mutation), JSON schemas, error code table, SLA. Apply Q2 decision: Op-1 response uses SREM-uploaded `stream_target_uri`; JDPP pulls from S3 by `artifact.uri`. Apply Q5 decision: Op-5 always requires `proposal_id` validated against CHNG-XX regardless of env.

- [ ] **Step 4: Stub remaining 7 contracts**

Per template, add `## 4.C-ORCH`, `## 4.C-OBS`, `## 4.C-RCA`, `## 4.C-CODE`, `## 4.C-FIX`, `## 4.C-CHNG`, `## 4.C-SOP`. Each filled per SPEC §5.5.3 row: auth (mTLS + JWT), authz (per-contract scopes from spec), schema (JSON envelope), error codes (typed enum), SLA (p95/p99 from spec), audit (chain ID propagation). No `TBD`.

  - C-RCA must include the Q6 decision verbatim: "allow but warn; `delegation_depth` tracked; warning telemetry emitted; no hard reject."
  - C-CODE must include Q4 decision: tenant source access; proposal-only output; no-source frames → library-upgrade recommendation.
  - C-CHNG must include Q9 decision: PROF-06 surfaces comment-only PRs through MVP/Q1/Q2; auto-mutation deferred to Q3.

- [ ] **Step 5: Transcribe cross-cutting policies + embed D-12/D-13/D-14**

Copy SPEC §5.5.5 (mutation gate, Findings export, loop-prevention §5.5.5.3 amended per Q6) into `## 5. Cross-cutting policies`. Embed `c-srem-exec.mmd` in C-SREM section, `c-code-pr-flow.mmd` in C-CODE section, `c-chng-approval.mmd` in C-CHNG section.

- [ ] **Step 6: Verify**

```powershell
# every contract section exists
'C-ORCH','C-SREM','C-OBS','C-RCA','C-CODE','C-FIX','C-CHNG','C-SOP' | ForEach-Object {
  $h = "## 4.$_"
  if (-not (Select-String -Path docs\architecture\12-aiops-integration-contracts.md -Pattern ([regex]::Escape($h)))) { "MISSING: $_" } else { "OK: $_" }
}
```
Expected: 8 `OK:` lines.

- [ ] **Step 7: Commit**

```
git add docs/architecture/12-aiops-integration-contracts.md
git commit -m "docs(arch): add 12-aiops-integration-contracts (8 contracts, C-SREM worked)"
```

---

### Task 18: `13-prof-edge-cases.md`

**Files:**
- Create: `docs/architecture/13-prof-edge-cases.md`

**Source:** SPEC §5.4 — outline §5.4.1, per-EC template §5.4.2, EC roster §5.4.3 (39 entries across EC-A/C/N/G/I/R/T), EC-C-04 (OOMKilled) worked example §5.4.4.

- [ ] **Step 1: Transcribe outline + template + roster table**

Copy §5.4.1, §5.4.2 into `## 1. Outline`, `## 2. Per-EC template`. Copy §5.4.3 (the 39-row table) into `## 3. Roster`. Each row already carries: ID, name, owner workflow F#, fixture path.

- [ ] **Step 2: Transcribe EC-C-04 worked example**

Copy SPEC §5.4.4 verbatim into `## 4. Detailed entries` as the first sub-section.

- [ ] **Step 3: Stub remaining 38 entries**

Per template, add a sub-section per EC. Fill from roster row — preconditions, detection signal, handling rule, owner workflow + F#, audit fields, fixture path. No `TBD`.

For Q3 decision: `EC-A-04` (Truncated artifact) must record that handling rule = "tag `READY_FOR_ANALYSIS` with `Truncated=true`; downstream Findings carry `quality_flag: truncated`; XC-01 admits the artifact." For Q2: `EC-C-05` (disk pressure) must record "owned by SREM-XX, not JDPP; JDPP receives `STREAM_TARGET_FULL` error code on Op-1."

- [ ] **Step 4: Verify**

```powershell
# every EC category present
'EC-A','EC-C','EC-N','EC-G','EC-I','EC-R','EC-T' | ForEach-Object {
  $cnt = (Select-String -Path docs\architecture\13-prof-edge-cases.md -Pattern "$_-\d{2}" -AllMatches | Measure-Object).Count
  "$_ : $cnt references"
}
```
Expected: each category > 0; total EC IDs ≥ 39.

- [ ] **Step 5: Commit**

```
git add docs/architecture/13-prof-edge-cases.md
git commit -m "docs(arch): add 13-prof-edge-cases (39 ECs, EC-C-04 worked)"
```

---

### Phase 2 verification gate

- [ ] Three files exist:

```powershell
'10-jvm-skills-catalog','12-aiops-integration-contracts','13-prof-edge-cases' | ForEach-Object {
  $p = "docs/architecture/$_.md"
  if (-not (Test-Path $p)) { "MISSING: $p" } else { "OK: $p" }
}
```

- [ ] **G-TERM audit:**

```powershell
Select-String -Path docs\architecture\1[023]*.md -Pattern 'agent framework|LLM proxy|model router'
```
Expected: no matches (or only inside "patterns NOT adopted" comparison context).

- [ ] **G-LINK audit:**

```powershell
Select-String -Path docs\architecture\1[023]*.md -Pattern '\]\(diagrams/[^)]+\)' -AllMatches | ForEach-Object {
  $_.Matches | ForEach-Object {
    $target = ($_.Value -replace '^\]\(','' -replace '\)$','')
    $abs = Join-Path 'docs/architecture' $target
    if (-not (Test-Path $abs)) { "BROKEN: $target in $($_.Path)" }
  }
}
```
Expected: no broken links.

---

## Phase 3 — Architecture workflow doc

### Task 19: `11-prof-workflows.md`

**Files:**
- Create: `docs/architecture/11-prof-workflows.md`

**Source:** SPEC §5.3 — outline §5.3.1, per-workflow template §5.3.2, W-PROF-01 worked example §5.3.3 (incl. F1..F9 failure paths), §5.3 remaining workflow descriptions (W-PROF-02..07, W-PROF-05 as cross-cutting, W-INC-01 composite).

- [ ] **Step 1: Transcribe outline + template**

Copy §5.3.1, §5.3.2 into `## 1. Outline`, `## 2. Per-workflow template`.

- [ ] **Step 2: Transcribe state machine + embed D-02**

`## 2.6 Investigation state machine` — describe states from D-02; embed `diagrams/prof-state-machine.mmd`.

- [ ] **Step 3: Transcribe W-PROF-01 worked example**

Copy SPEC §5.3.3 verbatim into `## 3. W-PROF-01 — Capture orchestration`. Include trigger, preconditions, happy-path steps, F1..F9 failure table, audit fields. Embed `diagrams/prof01-capture-sequence.mmd`.

- [ ] **Step 4: Fill remaining workflows per template**

`## 4.` W-PROF-02 (embed D-04), `## 5.` W-PROF-03 (embed D-05), `## 6.` W-PROF-04 (embed D-06), `## 7.` W-PROF-05 (embed D-07; mark **cross-cutting** — applies to W-PROF-01/02/03/04), `## 8.` W-PROF-06 (embed D-08; Q9 decision: comment-only PRs through MVP/Q1/Q2), `## 9.` W-PROF-07 (embed D-09; Q2 decision: SREM-managed S3 upload), `## 10.` W-INC-01 composite (embed D-10).

Each workflow's failure-path table must list at least F1..F5 entries (failure ID, trigger, terminal state, recovery rule). No `TBD`. Each F# row must reference the matching EC ID in `13-prof-edge-cases.md`.

- [ ] **Step 5: Cross-link map**

Append `## 11. Cross-references`: per workflow, link out to PROF-XX section in `prds/01-functional-requirements.md` (to be created in Phase 4 — forward reference acceptable; use anchor predicted from §5.1.1 outline), to contract IDs in `12-aiops-integration-contracts.md`, and to EC IDs in `13-prof-edge-cases.md`.

- [ ] **Step 6: Verify**

```powershell
# every workflow + embedded diagram present
'W-PROF-01','W-PROF-02','W-PROF-03','W-PROF-04','W-PROF-05','W-PROF-06','W-PROF-07','W-INC-01' | ForEach-Object {
  $cnt = (Select-String -Path docs\architecture\11-prof-workflows.md -Pattern $_ -AllMatches | Measure-Object).Count
  "$_ : $cnt mentions"
}
'prof-state-machine','prof01-capture-sequence','prof02-thread-analysis','prof03-heap-analysis','prof04-flamegraph','prof05-guardrail','prof06-remediation','prof07-archiving','inc01-full-investigation' | ForEach-Object {
  if (-not (Select-String -Path docs\architecture\11-prof-workflows.md -Pattern $_)) { "MISSING EMBED: $_" } else { "OK: $_" }
}
```
Expected: 8 workflow IDs ≥ 1 mention each; 9 diagram embeds all `OK:`.

- [ ] **Step 7: Commit**

```
git add docs/architecture/11-prof-workflows.md
git commit -m "docs(arch): add 11-prof-workflows (W-PROF-01..07 + W-INC-01)"
```

---

## Phase 4 — PRD updates

PRDs are edited in dependency order: `01` (depends on 10/11/12/13) → `02` (depends on 11/13/D-07) → `04` (depends on 10/11/13) → `03` (depends on PROF-XX IDs from 01) → `05` (depends on 10/11 MVP tags).

### Task 20: `01-functional-requirements.md` — restructure

**Files:**
- Modify: `docs/prds/01-functional-requirements.md` (full restructure preserving content)

**Source:** SPEC §5.1 — new outline §5.1.1, PROF-XX template §5.1.2, PROF-02 worked example §5.1.3.

- [ ] **Step 1: Snapshot existing FR IDs**

```powershell
Select-String -Path docs\prds\01-functional-requirements.md -Pattern '^### FR-\d|FR-\d+\.\d+' -AllMatches | ForEach-Object { $_.Matches.Value } | Sort-Object -Unique > .scratch\old-fr-ids.txt
```

This list feeds Appendix A traceability matrix.

- [ ] **Step 2: Replace outline with §5.1.1 structure**

New top-level sections (preserve existing prose by moving into the matching new section):
1. Overview & ID conventions
2. PROF-01 — Automated Profiler Orchestration
3. PROF-02 — Thread Dump Intelligence
4. PROF-03 — Memory Leak Detection
5. PROF-04 — Flame Graph Generation & Parsing
6. PROF-05 — Profiling Safety Guardrails
7. PROF-06 — Automated Remediation Proposals
8. PROF-07 — Diagnostic Artifact Archiving
9. FR-IN Ingestion & Artifact Intake
10. FR-AG Agent Harness & Reasoning Loop
11. FR-MC MCP Tool Surface
12. FR-RP Reporting & Delivery
13. FR-MT Multi-Tenancy, RBAC, Audit
14. FR-EX Extensibility
15. FR-OB Observability of JDPP itself
- Appendix A — Traceability matrix
- Appendix B — Glossary

- [ ] **Step 3: Author each PROF-XX section per §5.1.2 template**

For each PROF-01..07 section, include subsections: `.1 Intent`, `.2 Scope`, `.3 Sub-requirements` (table with ID/Requirement/Priority/Acceptance), `.4 Inputs & outputs`, `.5 Dependencies`, `.6 Non-goals`, `.7 Open questions` (use "None — see SPEC §7.2" since spec is decision-complete).

For PROF-02 (Task 20 Step 4), copy SPEC §5.1.3 worked example verbatim. For PROF-01/03/04/05/06/07, fill from SPEC §5.2 (Skills referenced), §5.3 (workflow link), §5.5 (contracts), §5.4 (ECs). Pull sub-requirement text from existing PRD 01 prose where the old FR-x.y mapped onto this PROF-XX.

- [ ] **Step 4: Author PROF-02 worked example**

Copy SPEC §5.1.3 ("3. PROF-02 — Thread Dump Intelligence") verbatim into the PROF-02 section.

- [ ] **Step 5: Author Appendix A traceability matrix**

Table columns: `PROF-XX.a | Legacy FR-x.y (from old-fr-ids.txt) | Acceptance test ref`. Every old FR-x.y must appear in column 2. Every PROF-XX.a sub-requirement must appear in column 1.

- [ ] **Step 6: Author Appendix B glossary**

Pull terminology from CLAUDE.md §"Terminology": agent harness, agent framework (defined to disambiguate from harness), workflow orchestrator, MCP, Skill, Finding, LLM gateway, Investigation, Proposal, Evidence, Guardrail. One paragraph per term.

- [ ] **Step 7: Verify**

```powershell
# every PROF-XX present
1..7 | ForEach-Object {
  $id = "PROF-0$_"
  if (-not (Select-String -Path docs\prds\01-functional-requirements.md -Pattern "## .* $id ")) { "MISSING: $id" } else { "OK: $id" }
}

# every old FR id is referenced in the new file (Appendix A)
Get-Content .scratch\old-fr-ids.txt | ForEach-Object {
  if (-not (Select-String -Path docs\prds\01-functional-requirements.md -Pattern ([regex]::Escape($_)))) { "ORPHAN: $_" }
}
```
Expected: 7 `OK:` lines; no `ORPHAN:` lines.

- [ ] **Step 8: Commit**

```
git add docs/prds/01-functional-requirements.md
git commit -m "docs(prds): restructure 01 around PROF-01..07 with traceability"
```

---

### Task 21: `02-non-functional-requirements.md` — append PROF-05 NFRs

**Files:**
- Modify: `docs/prds/02-non-functional-requirements.md`

**Source:** SPEC §5.7.2.

- [ ] **Step 1: Append section "PROF-05 Profiling Safety Guardrails"**

Add the 7 NFRs verbatim from SPEC §5.7.2:
- NFR-G-01 (durations: thread 5 s, jstack-loop 30 s, JFR 30 s default / 60 s ceiling, async-profiler 30 s, heap-dump bounded by 32 GB MVP cap) — per Q1, single 30 s cap.
- NFR-G-02 (CPU 5% default, 10% emergency).
- NFR-G-03 (cooldown 5 min, doubled after OOM-mid-capture).
- NFR-G-04 (cluster concurrency cap, MVP default 5).
- NFR-G-05 (tenant budget N/day).
- NFR-G-06 (blast radius).
- NFR-G-07 (kill-switch SLO 2 s p95).

- [ ] **Step 2: Cross-link**

Each NFR-G-* cross-links to:
- `../architecture/11-prof-workflows.md` §7 (W-PROF-05)
- `../architecture/13-prof-edge-cases.md` §EC-R-* (matching edge case row)

- [ ] **Step 3: Embed D-07**

```markdown
![PROF-05 guardrail decision tree](../architecture/diagrams/prof05-guardrail.mmd)
```

- [ ] **Step 4: Verify**

```powershell
1..7 | ForEach-Object {
  $id = "NFR-G-0$_"
  if (-not (Select-String -Path docs\prds\02-non-functional-requirements.md -Pattern $id)) { "MISSING: $id" } else { "OK: $id" }
}
```
Expected: 7 `OK:` lines.

- [ ] **Step 5: Commit**

```
git add docs/prds/02-non-functional-requirements.md
git commit -m "docs(prds): add PROF-05 guardrail NFRs (NFR-G-01..07)"
```

---

### Task 22: `04-mvp-scope.md` — re-anchor to PROF-XX

**Files:**
- Modify: `docs/prds/04-mvp-scope.md`

**Source:** SPEC §5.7.4.

- [ ] **Step 1: Replace in-scope / out-of-scope tables with PROF-XX-anchored tables**

Rows reference Skill IDs (CAT-NN) from `10-jvm-skills-catalog.md` and workflow IDs (W-PROF-0X) from `11-prof-workflows.md`. Out-of-scope must explicitly list: OpenJ9 javacore (Q7), multi-snapshot auto-run (Q8), PROF-06 auto-mutation (Q9), staging-env CHNG fast-path (Q5).

- [ ] **Step 2: Replace 12-week plan with PROF-XX-anchored plan**

Verbatim from SPEC §5.7.4:
- W1–2: foundations + C-ORCH + C-SREM + D-01/D-02
- W3–5: PROF-01 + PROF-07 + W-PROF-01 + EC-A-*/EC-C-* fixtures
- W6–8: PROF-02 MVP Skills (THR-01..05) + W-PROF-02
- W9–10: PROF-03 MVP Skills (HEAP-01..04, HEAP-10, GC-01..03) + W-PROF-03
- W11: PROF-04 MVP Skills (FLM-01..02, JFR-01..03) + W-PROF-04
- W12: PROF-06 narrow MVP (comment-only PR) + hardening

- [ ] **Step 3: Keep 3 archetype demos**

Deadlock / memory leak / GC storm — map each to the Findings it must produce (link to specific Skill IDs in `10-jvm-skills-catalog.md`).

- [ ] **Step 4: Verify**

```powershell
# 17 MVP Skill IDs present
$mvp = 'THR-01','THR-02','THR-03','THR-04','THR-05','HEAP-01','HEAP-02','HEAP-03','HEAP-04','HEAP-10','GC-01','GC-02','GC-03','FLM-01','FLM-02','JFR-01','JFR-02','JFR-03','XC-01'
$mvp | ForEach-Object {
  if (-not (Select-String -Path docs\prds\04-mvp-scope.md -Pattern $_)) { "MISSING: $_" } else { "OK: $_" }
}
```
Expected: all `OK:`.

- [ ] **Step 5: Commit**

```
git add docs/prds/04-mvp-scope.md
git commit -m "docs(prds): re-anchor 04 MVP scope to PROF-XX + Skill IDs"
```

---

### Task 23: `03-user-personas-stories.md` — append PROF stories

**Files:**
- Modify: `docs/prds/03-user-personas-stories.md`

**Source:** SPEC §5.7.3.

- [ ] **Step 1: Append three stories**

(a) "SRE triggers JDPP through n8n on PagerDuty alert" → links W-INC-01.
(b) "Developer consumes PROF-06 PR suggestion in code review" → links C-CODE + C-CHNG; note comment-only-PR Q9.
(c) "Platform admin reviews PROF-05 denial logs" → links C-CHNG + audit path.

Tag each story with the PROF-XX it exercises. Keep all existing personas.

- [ ] **Step 2: Verify**

```powershell
'W-INC-01','C-CODE','C-CHNG','PROF-05','PROF-06' | ForEach-Object {
  if (-not (Select-String -Path docs\prds\03-user-personas-stories.md -Pattern $_)) { "MISSING: $_" } else { "OK: $_" }
}
```
Expected: all `OK:`.

- [ ] **Step 3: Commit**

```
git add docs/prds/03-user-personas-stories.md
git commit -m "docs(prds): append PROF-XX cross-module user stories"
```

---

### Task 24: `05-enterprise-roadmap.md` — map post-MVP catalog

**Files:**
- Modify: `docs/prds/05-enterprise-roadmap.md`

**Source:** SPEC §5.7.5.

- [ ] **Step 1: Update roadmap with quarterly mapping**

Verbatim from SPEC §5.7.5:
- Q1 post-MVP: THR-06/07, HEAP-05/06/07, JFR-04/06, FLM-03, GC-04, XC-02.
- Q2 post-MVP: THR-08/09, HEAP-08/09, JFR-05, FLM-04; OpenJ9 javacore parser (Q7); multi-cluster federation.
- Q3 post-MVP: Auto-mutation PROF-06 (Q9); SOP-XX back-feed.
- Future: GraalVM native-image; proactive profiling; cross-tenant fleet anomaly.

- [ ] **Step 2: Verify**

```powershell
'THR-06','THR-07','HEAP-05','HEAP-06','HEAP-07','HEAP-08','HEAP-09','JFR-04','JFR-05','JFR-06','FLM-03','FLM-04','GC-04','XC-02','XC-03','OpenJ9','GraalVM' | ForEach-Object {
  if (-not (Select-String -Path docs\prds\05-enterprise-roadmap.md -Pattern $_)) { "MISSING: $_" } else { "OK: $_" }
}
```
Expected: all `OK:`.

- [ ] **Step 3: Commit**

```
git add docs/prds/05-enterprise-roadmap.md
git commit -m "docs(prds): map post-MVP Skills + roadmap quarters in 05"
```

---

### Phase 4 verification gate

- [ ] **G-LINK across PRDs:**

```powershell
Select-String -Path docs\prds\*.md -Pattern '\]\(\.\./architecture/[^)]+\)' -AllMatches | ForEach-Object {
  $_.Matches | ForEach-Object {
    $rel = ($_.Value -replace '^\]\(','' -replace '\)$','')
    $abs = Join-Path 'docs/prds' $rel
    if (-not (Test-Path $abs)) { "BROKEN: $rel in $($_.Path)" }
  }
}
```
Expected: no broken links.

- [ ] **PROF-XX consistency:**

```powershell
1..7 | ForEach-Object {
  $id = "PROF-0$_"
  Get-ChildItem docs\prds -Filter '*.md' | ForEach-Object {
    $hit = Select-String -Path $_.FullName -Pattern $id -SimpleMatch
    if (-not $hit) { "NOT REFERENCED: $id in $($_.Name)" }
  }
}
```
Expected: PROF-01..07 referenced in at least PRD 01, 04.

---

## Phase 5 — PRD overview

### Task 25: `00-product-overview.md`

**Files:**
- Modify: `docs/prds/00-product-overview.md`

**Source:** SPEC §5.7.1.

- [ ] **Step 1: Insert "AIOps platform context" section after vision**

Embed D-11:

```markdown
![AIOps integration overview](../architecture/diagrams/aiops-integration-overview.mmd)
```

Restate the four CLAUDE.md architecture invariants (Findings-only, deterministic-vs-AI boundary, tool-mediated side effects, human-in-the-loop). Cite SPEC §1.3.

- [ ] **Step 2: Update doc-map**

Add table rows for the 4 new architecture docs (`10`/`11`/`12`/`13`) and reference the 15 new diagrams folder.

- [ ] **Step 3: Verify**

- MTTH / cost / coverage success metrics unchanged.

```powershell
# success metrics intact
'MTTH','cost','coverage' | ForEach-Object {
  if (-not (Select-String -Path docs\prds\00-product-overview.md -Pattern $_ -SimpleMatch)) { "MISSING METRIC: $_" }
}
# new doc map entries
'10-jvm-skills-catalog','11-prof-workflows','12-aiops-integration-contracts','13-prof-edge-cases' | ForEach-Object {
  if (-not (Select-String -Path docs\prds\00-product-overview.md -Pattern $_)) { "MISSING DOC MAP: $_" }
}
```
Expected: no `MISSING` lines.

- [ ] **Step 4: Commit**

```
git add docs/prds/00-product-overview.md
git commit -m "docs(prds): add AIOps platform context + new doc map to 00"
```

---

## Phase 6 — Final acceptance audit

Run the full SPEC §8 acceptance checklist against the repository. This phase is the gate before declaring the refactor complete.

### Task 26: SPEC §8 acceptance checklist

- [ ] **A-1: PROF-01..07 are primary section IDs in `01-functional-requirements.md`**

```powershell
1..7 | ForEach-Object {
  $id = "PROF-0$_"
  $line = Select-String -Path docs\prds\01-functional-requirements.md -Pattern "^## .* $id" | Select-Object -First 1
  if (-not $line) { "FAIL: $id not a top-level section" } else { "OK: $id" }
}
```

- [ ] **A-2: every old FR-x.y mapped in Appendix A**

Compare `.scratch/old-fr-ids.txt` against Appendix A traceability matrix (already done in Task 20 Step 7).

- [ ] **A-3: PROF-02 section matches worked-example depth (SPEC §5.1.3)**

Manual review.

- [ ] **A-4: 32 Skills present in `10-jvm-skills-catalog.md`**

```powershell
$skills = (Select-String -Path docs\architecture\10-jvm-skills-catalog.md -Pattern '(THR|HEAP|JFR|FLM|GC|XC)-\d{2}' -AllMatches).Matches.Value | Sort-Object -Unique
"Found $($skills.Count) distinct Skill IDs"
```
Expected: 32.

- [ ] **A-5: HEAP-02 entry matches worked-example depth (SPEC §5.2.4)**

Manual review.

- [ ] **A-6: 10 workflows in `11-prof-workflows.md` follow per-workflow template**

```powershell
'W-PROF-01','W-PROF-02','W-PROF-03','W-PROF-04','W-PROF-05','W-PROF-06','W-PROF-07','W-INC-01' | ForEach-Object {
  if (-not (Select-String -Path docs\architecture\11-prof-workflows.md -Pattern $_)) { "MISSING: $_" } else { "OK: $_" }
}
```
Expected: all `OK:`.

- [ ] **A-7: W-PROF-01 matches worked-example depth (SPEC §5.3.3)**

Manual review.

- [ ] **A-8: 8 contracts in `12-aiops-integration-contracts.md` follow per-contract template**

Already verified in Task 17 Step 6.

- [ ] **A-9: C-SREM matches worked-example depth (SPEC §5.5.4)**

Manual review.

- [ ] **A-10: 39 edge cases in `13-prof-edge-cases.md`**

```powershell
$ecs = (Select-String -Path docs\architecture\13-prof-edge-cases.md -Pattern 'EC-[ACNGIRT]-\d{2}' -AllMatches).Matches.Value | Sort-Object -Unique
"Found $($ecs.Count) distinct EC IDs"
```
Expected: ≥ 39.

- [ ] **A-11: EC-C-04 matches worked-example depth (SPEC §5.4.4)**

Manual review.

- [ ] **A-12: 15 diagrams exist and are embedded**

```powershell
$diagrams = @(
  'prof-module-architecture','prof-state-machine','prof01-capture-sequence',
  'prof02-thread-analysis','prof03-heap-analysis','prof04-flamegraph',
  'prof05-guardrail','prof06-remediation','prof07-archiving','inc01-full-investigation',
  'aiops-integration-overview','c-srem-exec','c-code-pr-flow','c-chng-approval',
  'findings-data-model'
)
$diagrams | ForEach-Object {
  $file = "docs/architecture/diagrams/$_.mmd"
  if (-not (Test-Path $file)) { "MISSING FILE: $_"; return }
  $embedded = Select-String -Path docs\**\*.md -Pattern $_ | Where-Object { $_.Path -notlike '*specs*' -and $_.Path -notlike '*plans*' }
  if (-not $embedded) { "NOT EMBEDDED: $_" } else { "OK: $_" }
}
```
Expected: 15 `OK:` lines.

- [ ] **A-13: architecture invariants restated in PRD 00 + each new arch doc §1**

```powershell
'Findings-only','tool-mediated','human-in-the-loop','deterministic' | ForEach-Object {
  $term = $_
  'docs\prds\00-product-overview.md','docs\architecture\10-jvm-skills-catalog.md','docs\architecture\11-prof-workflows.md','docs\architecture\12-aiops-integration-contracts.md','docs\architecture\13-prof-edge-cases.md' | ForEach-Object {
    if (-not (Select-String -Path $_ -Pattern $term -SimpleMatch)) { "MISSING: '$term' in $_" }
  }
}
```
Expected: no `MISSING:` lines.

- [ ] **A-14: cross-link map §5.8 holds (no broken links)**

```powershell
Select-String -Path docs\**\*.md -Pattern '\]\([^)]+\.md[^)]*\)' -AllMatches | ForEach-Object {
  $src = $_.Path
  $_.Matches | ForEach-Object {
    $rel = ($_.Value -replace '^\]\(','' -replace '\)$','' -replace '#.*$','')
    if (-not $rel) { return }
    $dir = Split-Path $src -Parent
    $abs = Join-Path $dir $rel
    if (-not (Test-Path $abs)) { "BROKEN: $rel in $src" }
  }
}
```
Expected: no `BROKEN:` lines.

- [ ] **A-15: no existing PRD section deleted**

```powershell
git diff --stat main -- docs/prds/00-product-overview.md docs/prds/02-non-functional-requirements.md docs/prds/03-user-personas-stories.md docs/prds/05-enterprise-roadmap.md
```
Expected: net positive line-count for 00/02/03/05 (additive only). For 01 and 04, restructure is allowed.

- [ ] **A-16: terminology audit**

```powershell
Select-String -Path docs\prds\*.md, docs\architecture\*.md -Pattern 'agent framework|LLM proxy|model router' -AllMatches | Where-Object { $_.Line -notmatch 'NOT adopted|comparison|rather than|instead of' }
```
Expected: no matches.

```powershell
# Skill/Finding capitalization check — flag lowercase usage in concept context
Select-String -Path docs\prds\*.md, docs\architecture\*.md -Pattern '\b(a |the |each |all )(skill|finding)\b' -CaseSensitive
```
Expected: zero matches (or review each manually).

- [ ] **Final commit**

```
git add -A
git commit --allow-empty -m "docs: PROF module refactor complete (SPEC §8 acceptance checklist green)"
```

---

## Self-review notes (writing-plans skill output)

**Spec coverage:** Every section of SPEC §4 (file plan), §5.1–§5.7 (detailed designs), §5.8 (cross-link map), §6 (rollout order), §7.2 (resolved decisions), and §8 (acceptance criteria) is mapped to at least one Task. Phase order matches §6.1 leaves-first. All 9 resolved decisions (Q1–Q9) propagate into specific Tasks (Q1→Task 21 NFR-G-01; Q2→Tasks 17/18 C-SREM Op-1 + EC-C-05; Q3→Tasks 2/18/19 truncated state; Q4→Task 17 C-CODE; Q5→Tasks 14/17 C-CHNG; Q6→Tasks 11/17 C-RCA loop-prevention; Q7→Task 22/24 OpenJ9 out-of-scope; Q8→Task 22 multi-snapshot out-of-scope; Q9→Tasks 8/17/22 PROF-06 comment-only).

**Placeholder scan:** No `TBD` / `TODO` / "fill in later" remain. Every step shows either concrete content, a precise SPEC section to transcribe from, or a runnable verification command.

**Type consistency:** Skill ID format `(THR|HEAP|JFR|FLM|GC|XC)-\d{2}`, workflow ID format `W-PROF-0\d` and `W-INC-0\d`, EC ID format `EC-[ACNGIRT]-\d{2}`, contract ID format `C-[A-Z]+`, diagram ID format `D-\d{2}` are used consistently across all tasks. Filenames in Task 1–15 exactly match SPEC §5.6 column "File (new)".

---

## Execution Handoff

**Plan complete and saved to `docs/superpowers/plans/2026-05-28-jdpp-prof-module-refactor-docs.md`. Two execution options:**

**1. Subagent-Driven (recommended)** — dispatch a fresh subagent per Phase (not per Task; doc transcription tasks are highly correlated within a phase), with review between phases.

**2. Inline Execution** — execute Tasks in this session using `executing-plans`, with checkpoints at each phase verification gate.

**Which approach?**
