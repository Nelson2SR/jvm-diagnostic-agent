# JDPP PROF-XX Module Refactor — Design Spec

**Date:** 2026-05-28
**Status:** Approved (brainstorm); pending implementation plan
**Scope:** Documentation refactor (PRDs + architecture). No code changes.

---

## 1. Context & motivation

### 1.1 Upstream input — AIOps PROF-XX requirements

The parent AIOps platform high-level design assigns the JVM Diagnostic & Profiling Platform (JDPP) the following requirements:

| ID | Title | Priority |
|---|---|---|
| PROF-01 | Automated Profiler Orchestration — trigger `async-profiler`, `jmap`, `jstack` on K8s pods via SREM-XX | High |
| PROF-02 | Thread Dump Intelligence — deadlocks, thread-pool exhaustion, blocked states, human-readable summary | High |
| PROF-03 | Memory Leak Detection — heap histogram top consumers, leak vs normal GC patterns | High |
| PROF-04 | Flame Graph Generation & Parsing — CPU/Wall-clock, LLM identifies hot methods | High |
| PROF-05 | Profiling Safety Guardrails — max 30 s profiling duration, CPU overhead thresholds | High |
| PROF-06 | Automated Remediation Proposals — correlate to code fixes via CODE-XX or infra changes | Medium |
| PROF-07 | Diagnostic Artifact Archiving — stream/store hprof + txt to object store | Medium |

JDPP must also integrate with these sibling AIOps modules:

- **ORCH-XX** — n8n workflow orchestrator (triggers JDPP)
- **SREM-XX** — SRE-Manager backend; **only authorized executor of pod mutations**
- **OBS-XX** — Observability MCP (metric/log/trace enrichment)
- **RCA-XX** — RCA Agent (may delegate to JDPP)
- **CODE-XX** — Code Intel MCP (frame→source, PR creation)
- **FIX-XX** — Auto-fixer (consumes PROF-06 proposals)
- **CHNG-XX** — Change Management (approval gate for production mutations)
- **SOP-XX** — SOP Knowledge Base (RAG grounding)

### 1.2 Why the refactor

Current `docs/prds/` already covers the technical surface comprehensively under `FR-1.x..FR-9.x` IDs, but:

1. There is no traceability from JDPP requirements back to PROF-01..07 (cross-team conversations need this).
2. AIOps integration context (ORCH/SREM/OBS/CODE/FIX/CHNG/SOP) is implicit, not contracted.
3. PROF-05 (Safety Guardrails) and PROF-07 (Archiving) have no first-class home in current PRDs.
4. The deterministic Skills catalog — the most valuable engineering artifact — is described only in narrative form, not as a structured catalog with detection algorithms, Finding schemas, and FP guards.
5. Cross-module workflows (PROF-01 capture, PROF-06 remediation) and their failure paths are not enumerated.

### 1.3 Architecture invariants preserved

Per `CLAUDE.md` § Project-Specific Guidelines, the following load-bearing invariants are reaffirmed throughout this refactor:

1. **Findings-only invariant** — the agent never sees raw artifact bytes. Only structured Findings.
2. **Deterministic vs AI-driven boundary** — evidence is deterministic (Skills); interpretation is AI-driven (agent harness).
3. **Tool-mediated side effects** — every external interaction goes through an MCP tool with explicit authorization.
4. **Stable contracts, evolvable implementations** — Skill contract, MCP tool contract, and Findings schema are versioned and backward-compatible.
5. **Human-in-the-loop for production mutations** — nothing destructive runs without an explicit approval recorded in the audit log.

### 1.4 Terminology — industry-standard terms

Per `CLAUDE.md`, this refactor uses the following terms strictly:

- **Agent harness** — the minimal scaffold around an LLM (loop + structured output parsing + tool dispatch). "Agent runtime" acceptable for the service that hosts it.
- **Agent framework** — heavier libraries that own the loop (LangChain, LangGraph, AutoGen, CrewAI, Semantic Kernel). Distinct from "agent harness."
- **Workflow orchestrator** — engine that runs multi-step flows across services (n8n, Temporal, Argo). Not "agent."
- **MCP (Model Context Protocol)** — protocol for typed, authorized, audited tool calls.
- **Skill** — deterministic analyzer that produces Findings (capitalized as platform concept).
- **Finding** — boundary object between deterministic and AI-driven layers (capitalized as platform concept).
- **LLM gateway** — provider-neutral service in front of LLM providers. Not "LLM proxy."

---

## 2. Goals & non-goals

### Goals

- Make PROF-01..07 the primary identifiers in `01-functional-requirements.md`, with FR-X.y siblings for platform requirements that don't map.
- Add a structured Skills catalog (`10-jvm-skills-catalog.md`) covering ~32 deterministic detection patterns for thread, heap, JFR, flame graph, and GC log artifacts.
- Document end-to-end workflows per PROF-XX with sequence diagrams, failure paths, and SLA budgets.
- Document AIOps integration contracts for all 8 sibling modules.
- Catalog ≥39 failure scenarios with handling rules and test-fixture references.
- Add 15 new Mermaid diagrams, retain all existing diagrams.
- Preserve all existing FR-x.y IDs through a bidirectional traceability matrix (no broken inbound links).

### Non-goals

- No code changes in this refactor.
- No changes to the existing Kubernetes / event-driven / multi-cluster / security-boundary architecture diagrams.
- No changes to MTTH / cost / coverage success metrics in PRD 00.
- No new product features beyond what PROF-01..07 already require.

---

## 3. Approach selected

Based on clarifying-question answers during brainstorm:

| Question | Selected approach |
|---|---|
| Scope of refactor | **B** — PRDs + targeted architecture additions. PRDs stay requirements-focused; architecture stays design-focused. |
| PROF-XX vs FR-x.y identifiers | **A** — PROF-XX as primary IDs in PRD 01; FR-X.y siblings for platform requirements (ingestion, multi-tenancy, etc.). Bidirectional traceability matrix. |
| Skills catalog depth | **B** — Comprehensive industry catalog (~32 patterns), each marked MVP / post-MVP. |
| AIOps integration contract depth | **A** — Full contract spec per sibling module (auth, authz, schema, errors, SLA, audit, failure modes). |

---

## 4. File-level plan

### PRDs modified

| File | Change |
|---|---|
| `docs/prds/00-product-overview.md` | Add "AIOps platform context" subsection with D-11 overview diagram. Update doc map. |
| `docs/prds/01-functional-requirements.md` | Restructured around PROF-01..07 as top-level sections. Platform-level FR-X sections follow. Bidirectional traceability matrix. |
| `docs/prds/02-non-functional-requirements.md` | Add PROF-05 Safety Guardrails NFRs (NFR-G-01..07). |
| `docs/prds/03-user-personas-stories.md` | Append stories for PROF-01/06/07 cross-module flows. |
| `docs/prds/04-mvp-scope.md` | Re-anchor 12-week plan to PROF-XX deliverables; tag catalog entries MVP / post-MVP. |
| `docs/prds/05-enterprise-roadmap.md` | Map post-MVP catalog entries + integration deepening onto roadmap quarters. |

### Architecture docs added

| File | Purpose |
|---|---|
| `docs/architecture/10-jvm-skills-catalog.md` | The ~32-pattern Skills catalog. |
| `docs/architecture/11-prof-workflows.md` | End-to-end workflows per PROF-XX with sequence diagrams. |
| `docs/architecture/12-aiops-integration-contracts.md` | Full contracts per sibling module. |
| `docs/architecture/13-prof-edge-cases.md` | Failure scenario catalog with handling rules. |

### Diagrams added (`docs/architecture/diagrams/`)

15 new Mermaid files (D-01 through D-15). See § 5.6.

**Total: 6 PRDs modified, 4 architecture docs added, 15 diagrams added.**

---

## 5. Detailed designs

### 5.1 `01-functional-requirements.md` restructure

#### 5.1.1 New top-level outline

```
1. Overview & ID conventions
   1.1 PROF-XX = upstream AIOps requirements (primary)
   1.2 FR-X.y = JDPP platform requirements (supplementary)
   1.3 Traceability matrix (PROF-XX ↔ legacy FR-x.y ↔ acceptance test)

2. PROF-01 — Automated Profiler Orchestration
3. PROF-02 — Thread Dump Intelligence
4. PROF-03 — Memory Leak Detection
5. PROF-04 — Flame Graph Generation & Parsing
6. PROF-05 — Profiling Safety Guardrails
7. PROF-06 — Automated Remediation Proposals
8. PROF-07 — Diagnostic Artifact Archiving

9.  FR-IN  Ingestion & Artifact Intake (non-PROF triggers: user upload, on-demand)
10. FR-AG  Agent Harness & Reasoning Loop
11. FR-MC  MCP Tool Surface (catalog of tools exposed to the harness)
12. FR-RP  Reporting & Delivery (Slack, web report, ORCH callback)
13. FR-MT  Multi-Tenancy, RBAC, Audit
14. FR-EX  Extensibility (new Skills, new MCP tools, plugin contract)
15. FR-OB  Observability of JDPP itself

Appendix A — Traceability matrix (full)
Appendix B — Glossary
```

#### 5.1.2 PROF-XX section template

```
N. PROF-0X — <Title>
   N.1 Intent (1 paragraph; links to AIOps PDF requirement)
   N.2 Scope: in / out
   N.3 Sub-requirements
       PROF-0X.a  <atomic requirement>  Priority: MUST | SHOULD | MAY
                  Acceptance: <verifiable criterion>
       PROF-0X.b  ...
   N.4 Inputs & outputs
       - Triggering signal (who calls JDPP)
       - Required artifacts / parameters
       - Emitted Findings (link to schema in 10-jvm-skills-catalog.md)
       - Side effects (which MCP tools, which sibling modules)
   N.5 Dependencies
       - Sibling AIOps modules (link to 12-aiops-integration-contracts.md)
       - Internal Skills (link to 10-jvm-skills-catalog.md)
   N.6 Non-goals
   N.7 Open questions
```

#### 5.1.3 Worked example — PROF-02

**3. PROF-02 — Thread Dump Intelligence**

**3.1 Intent.** Convert raw thread dumps (jstack output, JFR thread snapshots, kernel-level stack samples) into deterministic Findings that identify deadlocks, thread-pool exhaustion, lock contention hotspots, and abnormal thread-state distributions. Implements AIOps PROF-02.

**3.2 Scope.**
- In: HotSpot/OpenJ9 text thread dumps, JFR `jdk.ThreadDump` events, multi-snapshot diffs (≥2 dumps).
- Out: Native (non-JVM) thread dumps; kernel `perf` traces (handled by SREM-XX).

**3.3 Sub-requirements.**

| ID | Requirement | Priority | Acceptance |
|---|---|---|---|
| PROF-02.a | Parse HotSpot thread dump text format (JDK 8 → 21) into a normalized `ThreadSnapshot` structure. | MUST | Round-trip parse on fixture corpus of ≥50 dumps with zero loss of thread name, state, stack frames, lock info. |
| PROF-02.b | Detect deadlocks (cycle in lock-wait graph). | MUST | 100% recall on fixture set of 12 synthetic deadlocks; 0 false positives on 100 healthy dumps. |
| PROF-02.c | Detect thread-pool exhaustion (≥N threads in same pool BLOCKED/WAITING on same resource, configurable threshold). | MUST | Emits `ThreadPoolExhaustion` Finding with pool name, member count, blocker resource. |
| PROF-02.d | Cluster BLOCKED threads by lock identity and top-of-stack frame; report top-K contention hotspots. | MUST | Cluster output is stable across reordering of threads. |
| PROF-02.e | Detect thread starvation (eligible runnable threads ≫ available cores over multi-snapshot window). | SHOULD | Requires ≥2 snapshots ≥1 s apart. |
| PROF-02.f | Detect safepoint stall participation (large fraction of threads in `at safepoint` state). | SHOULD | |
| PROF-02.g | Detect GC threads dominating thread mix. | SHOULD | |
| PROF-02.h | Detect parked/livelock patterns (high churn between RUNNABLE↔TIMED_WAITING with no progress). | MAY | Post-MVP. |
| PROF-02.i | Emit a single human-readable summary string per Finding suitable for Slack delivery. | MUST | ≤280 chars; deterministic given same input. |

**3.4 Inputs & outputs.**
- **Trigger:** invoked by Agent Harness via MCP tool `analyze_thread_dump` (FR-MC.4); or directly from ingestion pipeline (FR-IN.3).
- **Inputs:** `artifact_id` referencing a thread dump in object store; optional `prior_artifact_id` for diff.
- **Findings emitted:** `Deadlock`, `ThreadPoolExhaustion`, `LockContentionHotspot`, `ThreadStarvation`, `SafepointStall`, `GCThreadDominance`, `LivelockSuspected` — full schema in `docs/architecture/10-jvm-skills-catalog.md` § Thread.
- **Side effects:** none (read-only analyzer).

**3.5 Dependencies.**
- Sibling modules: none direct (pure analyzer). PROF-01 typically supplies the input artifact.
- Internal Skills: `THR-01..THR-10` (see `10-jvm-skills-catalog.md`).

**3.6 Non-goals.**
- Proposing remediation (PROF-06 owns that, fed from these Findings).
- Triggering thread dump capture (PROF-01 owns that).

**3.7 Resolved design points (see §7.2).**
- OpenJ9 `javacore` format is post-MVP.
- Multi-snapshot Skills (PROF-02.e and similar) run **only on explicit request** via MCP tool call; not auto-invoked when ≥2 dumps exist.

#### 5.1.4 Traceability matrix (excerpt; full matrix in PRD 01 Appendix A)

| PROF-XX | Legacy FR-x.y absorbed | New FR-X.y siblings | Acceptance test ref |
|---|---|---|---|
| PROF-01 | FR-4.7, FR-5.1, FR-5.2 | FR-MC.3 | `tests/acceptance/prof01_*` |
| PROF-02 | FR-2.1, FR-6.2 | FR-MC.4 | `tests/acceptance/prof02_*` |
| PROF-03 | FR-2.2, FR-2.3 | FR-MC.5 | `tests/acceptance/prof03_*` |
| PROF-04 | FR-2.5, FR-2.6 | FR-MC.6 | `tests/acceptance/prof04_*` |
| PROF-05 | FR-3.4 (partial), FR-8.x (partial) | FR-MC.* preconditions | `tests/acceptance/prof05_*` |
| PROF-06 | FR-7.x (partial) | FR-MC.7, FR-MC.8 | `tests/acceptance/prof06_*` |
| PROF-07 | FR-1.x (partial), FR-6.x (partial) | FR-IN.1, FR-MT.4 | `tests/acceptance/prof07_*` |

---

### 5.2 `10-jvm-skills-catalog.md` (Skills catalog)

#### 5.2.1 Document structure

```
1. Purpose & invariants
2. Common contracts
   2.1 Skill contract
   2.2 Finding schema (envelope + per-type payload)
   2.3 Severity scale (INFO | LOW | MEDIUM | HIGH | CRITICAL)
   2.4 Confidence scale (0.0–1.0)
   2.5 Evidence references (artifact_id + byte/line ranges; never raw bytes)
   2.6 False-positive guards (general rules)
3. Catalog index
4. Thread Skills           (THR-01 .. THR-10)
5. Heap Skills             (HEAP-01 .. HEAP-10)
6. JFR Skills              (JFR-01 .. JFR-06)
7. Flame Graph Skills      (FLM-01 .. FLM-04)
8. GC Log Skills           (GC-01 .. GC-04)
9. Cross-cutting Skills    (XC-01 .. XC-03)
10. Extensibility — how to add a new Skill
Appendix A — Finding type registry
Appendix B — Fixture corpus index
```

#### 5.2.2 Per-Skill template

```
ID:                 <CAT-NN>
Name:               <human readable>
Category:           Thread | Heap | JFR | FlameGraph | GCLog | CrossCutting
MVP tier:           MVP | Post-MVP-Q1 | Post-MVP-Q2 | Future
Maps to PROF:       PROF-0X (primary), [PROF-0Y secondary]
Severity ceiling:   one of INFO..CRITICAL

Input artifact:     <type, format versions supported>
Preconditions:      <e.g., "≥2 snapshots ≥1s apart", "JDK ≥11">

Detection algorithm:
  <Deterministic rule, expressed in pseudocode or bullet steps.
   No ML, no LLM. Must be reproducible bit-for-bit given same input.>

Finding type emitted:    <FindingType identifier>
Finding payload fields:
  - field_name : type        description
  - ...

Severity rules:     <how severity is computed from payload>
Confidence rules:   <how confidence is computed>
False-positive guards:
  - <named guard 1>
  - <named guard 2>

Evidence references:
  - <which byte ranges / line numbers / event IDs are cited>

Remediation hint:   <free text, ≤200 chars, used by PROF-06 as prior; not a fix>
Related Skills:     <IDs that often co-fire>
References:         <JDK docs, JEPs, papers, JBS tickets>
```

#### 5.2.3 Catalog index (all 32 entries, MVP tagged)

**Thread Skills**

| ID | Name | MVP | PROF | Severity ceiling |
|---|---|---|---|---|
| THR-01 | Deadlock (lock-wait cycle) | MVP | PROF-02 | CRITICAL |
| THR-02 | Thread-pool exhaustion | MVP | PROF-02 | HIGH |
| THR-03 | BLOCKED-on-monitor cluster (lock contention hotspot) | MVP | PROF-02 | HIGH |
| THR-04 | Safepoint stall participation | MVP | PROF-02 | HIGH |
| THR-05 | GC threads dominating thread mix | MVP | PROF-02 | MEDIUM |
| THR-06 | Thread starvation (multi-snapshot) | Post-MVP-Q1 | PROF-02 | MEDIUM |
| THR-07 | Parked-thread leak | Post-MVP-Q1 | PROF-02 | MEDIUM |
| THR-08 | Livelock suspected | Post-MVP-Q2 | PROF-02 | HIGH |
| THR-09 | JNI / native-stack stuck threads | Post-MVP-Q2 | PROF-02 | MEDIUM |
| THR-10 | Finalizer thread backlog (from thread dump) | Post-MVP-Q1 | PROF-02 | MEDIUM |

**Heap Skills**

| ID | Name | MVP | PROF | Severity ceiling |
|---|---|---|---|---|
| HEAP-01 | Dominator-tree top retainers | MVP | PROF-03 | HIGH |
| HEAP-02 | Classloader leak (duplicate classloaders for same classes) | MVP | PROF-03 | HIGH |
| HEAP-03 | Unbounded collection (single instance >N elements) | MVP | PROF-03 | HIGH |
| HEAP-04 | Duplicate Strings / interning candidates | MVP | PROF-03 | MEDIUM |
| HEAP-05 | ThreadLocal leak | Post-MVP-Q1 | PROF-03 | HIGH |
| HEAP-06 | Listener / observer leak | Post-MVP-Q1 | PROF-03 | MEDIUM |
| HEAP-07 | DirectByteBuffer / off-heap accumulation | Post-MVP-Q1 | PROF-03 | HIGH |
| HEAP-08 | Finalizer queue backlog | Post-MVP-Q2 | PROF-03 | MEDIUM |
| HEAP-09 | Soft/weak-ref retention chains | Post-MVP-Q2 | PROF-03 | MEDIUM |
| HEAP-10 | Large primitive array hotspots | MVP | PROF-03 | MEDIUM |

**JFR Skills**

| ID | Name | MVP | PROF | Severity ceiling |
|---|---|---|---|---|
| JFR-01 | Allocation hotspot (TLAB + outside-TLAB top allocators) | MVP | PROF-03/04 | HIGH |
| JFR-02 | Lock contention hotspot (`jdk.JavaMonitorEnter` aggregation) | MVP | PROF-02 | HIGH |
| JFR-03 | GC pause distribution (long-tail, target-vs-actual) | MVP | PROF-03 | HIGH |
| JFR-04 | I/O wait dominance | Post-MVP-Q1 | PROF-04 | MEDIUM |
| JFR-05 | JIT compilation thrash | Post-MVP-Q2 | PROF-04 | MEDIUM |
| JFR-06 | Safepoint cause breakdown | Post-MVP-Q1 | PROF-02 | MEDIUM |

**Flame Graph Skills**

| ID | Name | MVP | PROF | Severity ceiling |
|---|---|---|---|---|
| FLM-01 | Hot-method extraction (top-K by self/total samples) | MVP | PROF-04 | HIGH |
| FLM-02 | Hot-package extraction (folder-rolled aggregation) | MVP | PROF-04 | MEDIUM |
| FLM-03 | Stack-anomaly diff (vs baseline) | Post-MVP-Q1 | PROF-04 | MEDIUM |
| FLM-04 | Wall-clock vs CPU mode comparison (off-CPU) | Post-MVP-Q2 | PROF-04 | MEDIUM |

**GC Log Skills**

| ID | Name | MVP | PROF | Severity ceiling |
|---|---|---|---|---|
| GC-01 | GC throughput < threshold | MVP | PROF-03 | HIGH |
| GC-02 | Long-tail pause detection (p99 vs target) | MVP | PROF-03 | HIGH |
| GC-03 | Heap-after-GC growth trend (leak indicator) | MVP | PROF-03 | HIGH |
| GC-04 | Humongous allocation churn (G1) | Post-MVP-Q1 | PROF-03 | MEDIUM |

**Cross-cutting**

| ID | Name | MVP | PROF | Severity ceiling |
|---|---|---|---|---|
| XC-01 | Artifact validation (corrupt/truncated/wrong-format) | MVP | PROF-07 | (gating) |
| XC-02 | Multi-artifact correlation | Post-MVP-Q1 | PROF-02/03 | HIGH |
| XC-03 | JVM-version fingerprint (selects parser variants) | MVP | — | (gating) |

**Total: 32 Skills. MVP = 17. Post-MVP = 15.**

#### 5.2.4 Worked example — HEAP-02

**HEAP-02 — Classloader leak**

| | |
|---|---|
| Category | Heap |
| MVP tier | MVP |
| Maps to PROF | PROF-03 (primary), PROF-06 (remediation prior) |
| Severity ceiling | HIGH |
| Input artifact | hprof (binary, JDK 8/11/17/21), parsed via Eclipse MAT |
| Preconditions | Heap dump fully written (XC-01 passes); classloader hierarchy walkable |

**Detection algorithm.**
1. Walk all instances of `java.lang.ClassLoader` (and subclasses excluding bootstrap/platform/app loaders identified by hierarchy).
2. Group by `Class<?>` set defined (set of fully-qualified class names loaded).
3. Identify groups where ≥`N_DUP` classloader instances define an overlapping class set with Jaccard similarity ≥ `J_THRESHOLD` (default `N_DUP=3`, `J_THRESHOLD=0.8`).
4. For each suspect group, compute total retained heap (sum of dominator-tree retained size of each loader).
5. Emit one Finding per group where retained heap ≥ `MIN_RETAINED` (default 50 MB or 1% of heap, whichever larger).

**Finding type emitted.** `ClassloaderLeak`

**Finding payload fields.**

| Field | Type | Description |
|---|---|---|
| `loader_class_name` | string | FQCN of the leaking loader |
| `instance_count` | int | Number of loader instances in the group |
| `shared_class_count` | int | Size of the overlapping class set |
| `jaccard_similarity` | float | Computed similarity metric |
| `retained_heap_bytes` | int64 | Sum of retained heap across loaders in group |
| `retained_heap_pct` | float | Fraction of total heap |
| `representative_loader_oid` | string | MAT object ID of one representative loader |
| `sample_shared_classes` | string[] | Up to 10 class names from the overlap |
| `gc_root_path_summary` | string | One-line summary of GC root path keeping the representative loader alive |

**Severity rules.**
- `retained_heap_pct ≥ 0.10` → CRITICAL
- `0.05 ≤ retained_heap_pct < 0.10` → HIGH
- `0.01 ≤ retained_heap_pct < 0.05` → MEDIUM
- else → LOW

**Confidence rules.**
- Base 0.7.
- `+0.1` if `instance_count ≥ 5`.
- `+0.1` if `jaccard_similarity ≥ 0.95`.
- `+0.1` if `loader_class_name` matches known-leaking-loader regex (Tomcat `WebappClassLoader`, OSGi, etc.).
- Clamp to `[0, 1]`.

**False-positive guards.**
- **Hot redeployment is expected**: skip emission when `instance_count = 2` and shared class set is small (≤5).
- **Module-system natural duplication**: exclude `jdk.*` and `java.*` packages from overlap calculation.
- **Test classloaders**: regex-exclude loader FQCNs ending in `TestClassLoader` or under `org.junit.*` unless heap is production-tagged.

**Evidence references.**
- `artifact_id` of the hprof
- MAT object IDs of the representative loader and top-3 retained objects (no raw bytes — only OIDs and class names)

**Remediation hint.** "Application redeploys without releasing classloader references. Inspect static fields, JDBC drivers, thread-locals, and shutdown hooks in `<loader_class_name>` consumers."

**Related Skills.** HEAP-01, HEAP-05, HEAP-06.

**References.** Eclipse MAT "Leak Suspects" report methodology; Tomcat memory-leak protection docs; JEP 261 (module system) class loading semantics.

---

### 5.3 `11-prof-workflows.md` (Workflows)

#### 5.3.1 Document structure

```
1. Purpose
2. Common workflow elements
   2.1 Actors (ORCH, SREM, JDPP API, Agent Harness, Skill Runner, MCP tools, OBS, CODE, FIX, CHNG, Slack, Object Store, Findings Store)
   2.2 Correlation IDs (incident_id, investigation_id, artifact_id, finding_id)
   2.3 Audit-event taxonomy
   2.4 Idempotency keys (per-tool-call key derivation)
   2.5 Timeout & retry policy table
   2.6 State machine: NEW → CAPTURING → ANALYZING → SYNTHESIZING → PROPOSING → DELIVERED | FAILED | ABORTED
3. Workflow W-PROF-01 — Triggered profiling capture
4. Workflow W-PROF-02 — Thread dump intelligence
5. Workflow W-PROF-03 — Heap dump leak detection
6. Workflow W-PROF-04 — Flame graph generation & parsing
7. Workflow W-PROF-05 — Guardrail enforcement (cross-cutting)
8. Workflow W-PROF-06 — Remediation proposal
9. Workflow W-PROF-07 — Artifact archiving (cross-cutting)
10. Composite workflow W-INC-01 — Full incident investigation (ORCH → JDPP → delivery)
```

#### 5.3.2 Per-workflow template

```
ID:                W-PROF-0X
Trigger:           <who/what initiates; precondition>
Goal:              <terminal state that counts as success>
Actors:            <ordered list>
Preconditions:     <auth, tenant, quota, target pod healthy enough to profile>
Postconditions:    <Findings persisted, artifacts archived, audit complete>

Happy-path sequence (mermaid `sequenceDiagram`)

Step-by-step contract:
  S1. <Actor> → <Actor>: <message>
      - Tool/API: <name + version>
      - Payload schema ref: <link>
      - Idempotency key: <derivation>
      - Audit event: <name>
      - Timeout: <ms>; Retry: <policy>
  S2. ...

Failure paths (each named, with state-machine outcome):
  F1: <name> — trigger condition → handling → terminal state → user-visible message
  F2: ...

Findings emitted:        <list of Finding types>
Artifacts produced:      <list>
SLA budget:              <per-actor + total>
Open questions:          <list>
```

#### 5.3.3 Worked example — W-PROF-01 (Triggered profiling capture)

**Trigger.** ORCH-XX posts to `POST /v1/investigations` with `{incident_id, target: {cluster, namespace, pod, container}, profile_kind: thread|heap|jfr|flamegraph, requester}`.

**Goal.** Profiling artifact captured, validated, archived (PROF-07), Finding-eligible, audit-complete. No production mutation outside the SREM-XX-authorized path.

**Actors.** ORCH-XX, JDPP API, JDPP Investigation Service, MCP tool `profile_capture`, SREM-XX, Target Pod (JVM), Object Store, Findings Store, Audit Log.

**Preconditions.**
- Tenant has profiling entitlement for target namespace (RBAC check).
- Target pod `Running`, JVM version detectable.
- PROF-05 guardrail check passes (per Workflow W-PROF-05).

**Postconditions.**
- Artifact present in Object Store with manifest (sha256, jvm_version, capture_kind, duration_ms).
- `artifact_id` registered in Findings Store with state `READY_FOR_ANALYSIS`.
- Audit chain: `inv.created` → `guardrail.evaluated` → `srem.exec.requested` → `srem.exec.completed` → `artifact.archived`.

**Happy-path sequence.**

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

**Step-by-step contract (excerpt; full table in doc).**

| # | Edge | Tool/API | Idempotency key | Audit | Timeout | Retry |
|---|---|---|---|---|---|---|
| 1 | ORCH → API | `POST /v1/investigations` v1 | `sha256(incident_id+target+kind+requester)` | `api.req` | 5 s | none (sync) |
| 2 | INV → GR | local call | n/a | `guardrail.evaluated` | 200 ms | none |
| 3 | INV → MCP | `profile_capture` v1 | `inv_id+kind` | `mcp.call` | 60 s | 1 retry on transient SREM 5xx |
| 4 | MCP → SREM | `srem.exec_request` v2 (mTLS) | `inv_id+kind+attempt` | `srem.exec.requested` | per kind: thread 5 s, heap 120 s, jfr 60 s | none — SREM owns retries |
| 5 | SREM → POD | `kubectl exec` (SREM-signed) | — | `srem.exec.pod` | per kind | jitter-backoff 2× |
| 6 | SREM → OBJ | S3 multipart streaming | `inv_id+kind+attempt` | `obj.put` | 120 s | 3× on 5xx |
| 7 | MCP → FS | `register_artifact` v1 | `sha256(artifact)` | `artifact.archived` | 5 s | 3× idempotent |

**Failure paths.**

| ID | Trigger | Handling | Terminal state | User-visible |
|---|---|---|---|---|
| F1 | Guardrail DENY (over budget, blast-radius, cooldown) | Skip MCP call; record reason | `ABORTED` | "Profiling denied: `<reason>`" via ORCH callback |
| F2 | SREM auth denial (RBAC, signed-cmd mismatch) | No retry; surface as policy error | `FAILED` | "Authorization denied by SREM" |
| F3 | Target pod evicted / restarted during capture | Detect via SREM signal; mark artifact `PARTIAL`; XC-01 validates | `FAILED` if unparseable, else `ANALYZING` with `Partial=true` Finding tag | "Pod restarted during capture; partial artifact may yield limited Findings" |
| F4 | Profiler agent crashes inside pod (JNI/SEGV) | SREM returns non-zero + tail stderr; no Findings emitted; PROF-05 raises cooldown for target | `FAILED` | "Profiler crashed; cooldown applied" |
| F5 | Object Store 5xx persistent | Retry exhausted; orphan cleanup job scheduled | `FAILED` | "Artifact upload failed; will not retry" |
| F6 | Capture exceeds budget (≥30 s for thread, configured for others) | SREM SIGTERMs profiler; artifact truncated | `READY_FOR_ANALYSIS` with `Truncated=true` flag | "Truncated capture; analysis may be limited" |
| F7 | OOMKilled mid-capture | Cgroup signal; treated as F3 + bumped severity to incident | `FAILED` | "Target was OOMKilled during capture" |
| F8 | Concurrent investigation for same pod already capturing | Dedup via idempotency key on step 1; return existing `investigation_id` | n/a | "Deduplicated to existing investigation" |
| F9 | JVM version unsupported (e.g., JDK 7) | Fail-fast at INV; do not call SREM | `FAILED` | "JDK 7 not supported" |

**Findings emitted.** None by this workflow directly (capture-only). XC-01 (artifact validation) is invoked by the next workflow.

**Artifacts produced.** One artifact of `profile_kind`; manifest in Findings Store.

**SLA budget (p95).**

| Segment | Budget |
|---|---|
| Trigger → Guardrail decision | 500 ms |
| Guardrail → SREM auth | 2 s |
| SREM → capture complete (thread) | 5 s |
| SREM → capture complete (heap, 32 GB cap) | 90 s |
| SREM → capture complete (jfr 30s) | 35 s |
| Capture complete → archive complete | 30 s |
| **Total p95 thread** | **≤ 40 s** |
| **Total p95 heap (32 GB)** | **≤ 2 min** |

**Resolved design points (see §7.2).**
- SREM-XX executes capture and uploads directly to S3 (`stream_target_uri` populated by SREM). JDPP pulls from S3 by `artifact.uri`. No direct JDPP→pod streaming.
- F6 truncated artifacts: tagged `Truncated=true` on the existing `READY_FOR_ANALYSIS` state. Findings produced from them carry `quality_flag: truncated`.

---

### 5.4 `13-prof-edge-cases.md` (Edge case catalog)

#### 5.4.1 Document structure

```
1. Purpose
2. Categories
   2.1  Artifact integrity   (EC-A-NN)
   2.2  Capture-time failures (EC-C-NN)
   2.3  Analysis-time failures (EC-N-NN)
   2.4  Agent-harness failures (EC-G-NN)
   2.5  Integration failures   (EC-I-NN)
   2.6  Guardrail-related       (EC-R-NN)
   2.7  Tenancy / authorization (EC-T-NN)
3. Edge case entries
Appendix — fixture corpus mapping
```

#### 5.4.2 Per-edge-case template

```
ID:               EC-<cat>-NN
Title:            <short>
Severity:         BLOCKER | DEGRADED | NOMINAL-WITH-FLAG
Maps to PROF:     PROF-0X
Workflows:        W-PROF-0X §F#

Trigger:          <precise conditions>
Detection:        <how JDPP recognizes it; signal source>
Handling:         <deterministic response; what state, what audit, what user message>
User-facing:      <Slack / report copy>
Telemetry:        <metric name(s), log fields, audit event(s)>
Findings impact:  <suppressed | partial | full | quality flag>
Test fixture:     <path under tests/fixtures/...>
Owner module:     <JDPP component>
```

#### 5.4.3 Edge case enumeration (39 entries)

**Artifact integrity (EC-A)**
- EC-A-01 Corrupted hprof (truncated, bad magic, bad record length)
- EC-A-02 Truncated thread dump (cut mid-stack)
- EC-A-03 Mixed-encoding thread dump (UTF-8/UTF-16 BOM)
- EC-A-04 JFR chunk corruption / unknown event class
- EC-A-05 GC log with rotated/missing prefix (JDK ≥9 unified-log gaps)
- EC-A-06 Hprof from JDK 8 vs 21 — parser variant selection (XC-03 gating)
- EC-A-07 Heap dump > 32 GB MVP cap

**Capture-time (EC-C)**
- EC-C-01 Pod restart during capture → F3
- EC-C-02 Profiler crash (JNI/SEGV) → F4
- EC-C-03 Capture timeout / SIGTERM → F6
- EC-C-04 OOMKilled mid-capture → F7
- EC-C-05 Disk pressure on pod (cannot stage local hprof)
- EC-C-06 Network partition during streaming upload
- EC-C-07 Concurrent capture deduplication → F8
- EC-C-08 Target JVM unsupported version → F9
- EC-C-09 GraalVM native image target (no JVM agent attach)
- EC-C-10 PID 1 sidecar capture (signal handling differs)

**Analysis-time (EC-N)**
- EC-N-01 MAT OOM during dominator-tree computation (worker scaling)
- EC-N-02 Skill timeout (per-Skill budget exceeded)
- EC-N-03 Skill panic / unhandled exception (sandbox surfaces; emits no Finding; PROF-07 keeps artifact)
- EC-N-04 Empty Findings from valid artifact (legitimate "healthy" result)
- EC-N-05 Multi-snapshot diff with mismatched JVM versions
- EC-N-06 Flamegraph empty / single dominant idle frame

**Agent-harness (EC-G)**
- EC-G-01 LLM gateway timeout
- EC-G-02 Tool-call schema violation by harness (rejected by MCP)
- EC-G-03 Hallucinated Finding reference (Finding ID not in store) → rejected
- EC-G-04 Loop budget exhausted (max steps reached)
- EC-G-05 Confidence below delivery threshold (PROF-06)

**Integration (EC-I)**
- EC-I-01 ORCH callback URL unreachable (queue + retry)
- EC-I-02 SREM unavailable / circuit-broken
- EC-I-03 OBS-XX query failure (degraded enrichment, Finding flagged `EnrichmentMissing`)
- EC-I-04 CODE-XX cannot locate source for hot method (PROF-06 proposes infra-only)
- EC-I-05 FIX-XX rejects proposal (policy / language unsupported)
- EC-I-06 CHNG-XX approval denied (terminal state for any mutation)
- EC-I-07 Slack delivery failed (fallback to email per FR-RP)

**Guardrail (EC-R)**
- EC-R-01 Per-pod profiling cooldown
- EC-R-02 Cluster-wide concurrency cap
- EC-R-03 Tenant budget exceeded
- EC-R-04 Blast-radius rule (e.g., pod is sole replica)
- EC-R-05 Heap dump on pod above heap-size cap (32 GB MVP)

**Tenancy / auth (EC-T)**
- EC-T-01 RBAC denial at API (not at SREM)
- EC-T-02 Cross-tenant artifact id reference
- EC-T-03 Expired OIDC token mid-investigation

#### 5.4.4 Worked example — EC-C-04 (OOMKilled mid-capture)

| | |
|---|---|
| Severity | BLOCKER |
| Maps to PROF | PROF-01, PROF-05 |
| Workflows | W-PROF-01 §F7 |

**Trigger.** Target container receives `SIGKILL` from kubelet OOMKiller while profiler is attached or while heap dump is being written.

**Detection.**
1. SREM-XX observes process exit code 137 + `reason=OOMKilled` from kubelet status.
2. Streaming upload to Object Store stops without `EOF` marker; SREM emits `srem.exec.terminated.oom`.
3. Investigation Service receives `terminated` signal from MCP `profile_capture` call.

**Handling.**
1. Abort current upload; mark artifact `INVALID_OOM`.
2. State machine: `CAPTURING` → `FAILED`.
3. Apply PROF-05 cooldown: same pod, same `profile_kind` blocked for `2 × default_cooldown` (tunable).
4. Emit `incident.escalation_signal` to ORCH-XX (this is itself diagnostic information — pod was already in distress).
5. Do NOT delete partial artifact bytes already in Object Store — flagged for forensic review, retained per PROF-07 default retention.
6. Audit chain: `srem.exec.requested` → `srem.exec.terminated.oom` → `inv.failed.oom` → `cooldown.applied`.

**User-facing.** Slack message: "Investigation `<id>` failed — target pod `<ns/pod>` was OOMKilled during profiling. Cooldown applied. Escalating signal to incident channel." Link to partial-artifact retention record.

**Telemetry.**
- Metric: `jdpp_capture_terminated_total{reason="oom_killed", profile_kind=...}` (counter)
- Log fields: `incident_id, investigation_id, pod, container, exit_code=137, bytes_uploaded`
- Audit events: `srem.exec.terminated.oom`, `inv.failed.oom`, `cooldown.applied`

**Findings impact.** No Findings from this artifact (XC-01 will reject as `INVALID_OOM`). However, the OOM itself is a Finding of type `CaptureFailedOOM` emitted by the Investigation Service (severity HIGH, confidence 1.0) and forwarded to ORCH-XX as input to broader incident triage.

**Test fixture.** `tests/fixtures/edge_cases/ec_c_04_oomkilled/` — synthetic SREM trace + truncated hprof prefix + expected state-transition log.

**Owner module.** Investigation Service + SREM-XX integration layer.

---

### 5.5 `12-aiops-integration-contracts.md` (Integration contracts)

#### 5.5.1 Document structure

```
1. Purpose & invariants
2. Common contract elements
   2.1 Transport matrix
   2.2 Authentication model (mTLS service identity + OIDC user identity propagation)
   2.3 Authorization model (per-tenant scopes, action-level policies)
   2.4 Versioning rules
   2.5 Idempotency model
   2.6 Error envelope ({code, message, retryable, details})
   2.7 Observability requirements (W3C traceparent, span naming)
   2.8 PII / data-handling classes (Public, Internal, Confidential, Restricted)
3. Integration overview diagram (D-11)
4. Contracts (C-ORCH, C-SREM, C-OBS, C-RCA, C-CODE, C-FIX, C-CHNG, C-SOP)
5. Cross-contract policies
   5.1 Production-mutation gate
   5.2 Findings export policy
   5.3 Loop-prevention
Appendix A — JSON Schema files index
Appendix B — Sequence diagrams index
```

#### 5.5.2 Per-contract template

```
ID:                C-<MOD>
Sibling module:    <name + owning team>
Direction:         IN | OUT | BIDIRECTIONAL
Purpose:           <one sentence>
Transport:         <REST | MCP-over-HTTP | Kafka | NATS> + endpoint or topic
Schema version:    <v1, current>
PII class:         <Public | Internal | Confidential | Restricted>

Authentication:    <mechanism, identity asserted>
Authorization:     <scopes / policies required>

Operations:        (one row per RPC / message)
  Op-1  <name>     <method+path or topic>     <idempotency key>
  Op-2  ...

Per-operation detail (one block per Op):
  Request schema  (table or JSON Schema link)
  Response schema (table or JSON Schema link)
  Error codes     (table with: code, retryable, meaning)
  SLA             (p50, p95, timeout, retry policy)
  Audit events    (emitted by JDPP for this op)

Failure modes:    (links to EC-I-NN entries in 13-prof-edge-cases.md)
Backward-compat:  (deprecation rules, supported version skew)
Sequence diagram: `<filename>.mmd`
Open questions:   <list>
```

#### 5.5.3 Contract landscape

| ID | Module | Direction | Used by PROF | Purpose | Transport |
|---|---|---|---|---|---|
| C-ORCH | ORCH-XX (n8n) | BIDIRECTIONAL | PROF-01, PROF-07 | Trigger investigations; deliver outcomes | REST (in), REST callback (out) |
| C-SREM | SRE-Manager | OUT | PROF-01 | Authorized `kubectl exec` / pod-mutating commands | mTLS REST (proxied MCP) |
| C-OBS | Observability MCP | OUT | PROF-02/03/04/06 | Query metrics/logs/traces to enrich Findings | MCP-over-HTTP |
| C-RCA | RCA Agent | IN | All PROF | Invoke JDPP as a sub-investigation; consume Findings | REST + Findings export |
| C-CODE | Code Intel MCP | OUT | PROF-06 | Resolve frame → source location; PR creation | MCP-over-HTTP |
| C-FIX | Auto-fixer | OUT | PROF-06 | Submit remediation proposal candidates | REST |
| C-CHNG | Change Management | OUT | PROF-06 | Approval gate for any production-affecting proposal | REST |
| C-SOP | SOP Knowledge Base | OUT | All PROF | Retrieve grounded operational knowledge (RAG) | MCP-over-HTTP |

#### 5.5.4 Worked example — C-SREM

| | |
|---|---|
| Sibling module | SREM-XX, owned by the SRE Platform team |
| Direction | OUT |
| Purpose | The only authorized executor of pod-mutating or pod-attached commands on behalf of JDPP. Implements PROF-01 capture and any PROF-06 infrastructure proposals. |
| Transport | mTLS REST (Envoy gateway, SPIFFE/SVID identities). MCP-over-HTTP wrapper exposes selected ops to the agent harness. |
| Schema version | v2 (current); v1 deprecated, sunset 2026-Q3 |
| PII class | Confidential (commands may reference pod names, namespaces, image SHAs; no payload bodies are inspected by JDPP) |

**Authentication.**
- Service identity: SPIFFE ID `spiffe://aiops/svc/jdpp` presents mTLS client cert; Envoy validates against SREM trust bundle.
- End-user identity: OIDC JWT propagated in `X-AIOps-User-Token` header (subject of the originating ORCH trigger). SREM enforces policy under this user identity.
- Replay protection: every request signed with `X-JDPP-Sig` over `(method, path, body_sha256, ts)`; ts skew ≤ 60 s.

**Authorization.**
- JDPP service must hold scope `srem:exec:profile:*` to call profiling ops.
- User token must hold `incident:respond` on the target tenant + namespace.
- SREM is the **policy enforcement point**; JDPP requests, SREM allows or denies.

**Operations.**

| ID | Op | Method/Path | Idempotency key |
|---|---|---|---|
| Op-1 | `exec_request` (run sandboxed signed command in a pod) | `POST /v2/exec` | `sha256(investigation_id + kind + attempt)` |
| Op-2 | `exec_status` (poll long-running exec) | `GET /v2/exec/{exec_id}` | n/a (read) |
| Op-3 | `exec_cancel` (cooperative termination) | `POST /v2/exec/{exec_id}/cancel` | `exec_id` |
| Op-4 | `artifact_stream_url` (signed URL for streaming output to Object Store) | `POST /v2/exec/{exec_id}/stream` | `exec_id` |
| Op-5 | `pod_lifecycle_request` (rollout restart, replica scale) — PROF-06 use only, requires prior CHNG approval | `POST /v2/lifecycle` | `sha256(proposal_id + action + target)` |

**Op-1 request schema (`exec_request` v2).**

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
- `command_template` is a **named, signed template** registered with SREM; JDPP cannot send a raw shell command. The agent harness does not author the template — the MCP tool layer chooses it from a fixed allowlist.
- `overhead_cap_pct` is enforced by SREM via cgroup observation; if exceeded, SREM emits Op-1 cancel internally.

**Op-1 response (success).**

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

**Op-1 error codes.**

| Code | HTTP | Retryable | Meaning |
|---|---|---|---|
| `AUTH_DENIED` | 403 | no | SPIFFE or OIDC scope insufficient |
| `POLICY_DENIED` | 403 | no | Allowed scopes, but policy (cooldown, blast-radius, env=prod-locked) blocks |
| `TARGET_NOT_FOUND` | 404 | no | Pod gone before exec |
| `TEMPLATE_UNKNOWN` | 400 | no | `command_template` not in registry |
| `BUDGET_REJECTED` | 409 | no | `budget_ms` or `overhead_cap_pct` outside allowed range |
| `IN_FLIGHT` | 409 | no | Same idempotency key already running; returns existing `exec_id` |
| `TARGET_UNHEALTHY` | 409 | no | Pod CrashLoopBackOff / Pending |
| `SREM_BUSY` | 503 | yes | SREM rate-limited; client may retry with backoff |
| `INTERNAL` | 500 | yes | Transient infra |

**Op-1 SLA.**

| Metric | Value |
|---|---|
| p50 latency (accepted to RUNNING) | ≤ 500 ms |
| p95 latency (accepted to RUNNING) | ≤ 2 s |
| Client timeout | 5 s for accept; capture body handled async via Op-2 |
| Retry policy | On `SREM_BUSY` / `INTERNAL` only; exponential backoff 1s/2s/4s, max 3 attempts; idempotency key reused |

**Op-1 audit events (emitted by JDPP).**
- `srem.exec.requested` — at send
- `srem.exec.accepted` — on `RUNNING`
- `srem.exec.completed` — on `COMPLETED`
- `srem.exec.denied` — on `AUTH_DENIED` | `POLICY_DENIED`
- `srem.exec.failed` — on terminal failure

(SREM emits its own audit chain independently; cross-reference via `exec_id`.)

**Op-5 special handling (`pod_lifecycle_request`).**
- Requires `proposal_id` referencing a CHNG-XX-approved proposal whose status is `APPROVED` and whose `target` matches.
- SREM verifies the approval directly with CHNG-XX (does not trust JDPP-supplied status).
- JDPP must include the user identity that approved; SREM rechecks scope `incident:mutate:prod` on that user.
- This is the **only** path by which JDPP causes a production mutation.

**Failure modes.** EC-I-02 (SREM unavailable), EC-T-01 (RBAC denial), EC-R-01..05 (guardrail denials surface as `POLICY_DENIED`), EC-C-02/04/06 (capture-side failures).

**Backward compatibility.**
- v2 supports v1 `command_template` names as aliases until 2026-Q3.
- Breaking changes require: new major path (`/v3/...`), 2-quarter overlap, deprecation header `Sunset:` per RFC 8594.
- JDPP MUST tolerate unknown response fields (forward-compat).

**Sequence diagram.** `docs/architecture/diagrams/c-srem-exec.mmd`

**Resolved design points (see §7.2).**
- SREM-XX uploads directly to S3 with the supplied `stream_target_uri`; JDPP pulls from S3 by `artifact.uri`. Resumable upload is SREM-XX's internal concern, not JDPP's.
- Op-5 always requires CHNG approval, including in staging environments. No env-conditional fast-path.

#### 5.5.5 Cross-contract policies

**5.5.5.1 Production-mutation gate.** Any state-changing call from JDPP to a production-affecting system must traverse **all three** of:
1. CHNG-XX approval — recorded `proposal_id` with status `APPROVED`.
2. SREM-XX execution — JDPP cannot side-channel kubectl/git/cloud APIs.
3. Audit log — paired events `chng.approved` + `srem.exec.requested` with matching `proposal_id`.

Enforced by SREM-XX rechecking with CHNG-XX (does not trust JDPP's claim). Violations are infrastructure incidents.

**5.5.5.2 Findings export policy.**

| Finding category | RCA-XX | ORCH-XX | FIX-XX | SOP-XX (back-feed) |
|---|---|---|---|---|
| Thread (THR-*) | yes | summary only | yes (for PROF-06) | post-resolution, anonymized |
| Heap (HEAP-*) | yes | summary only | yes (for PROF-06) | post-resolution, anonymized |
| Capture-failure (`CaptureFailedOOM` etc.) | yes | yes (escalation) | no | no |
| Guardrail-denied (PROF-05) | no | yes | no | no |

**5.5.5.3 Loop-prevention.**
- JDPP may be invoked by RCA-XX. Cross-invocation back into RCA-XX from inside an investigation is **allowed but warned** (decision Q6).
- `incident_id` carries a `delegation_depth` field. When `delegation_depth > 1`, JDPP logs a `harness.delegation.depth_exceeded` warning event and proceeds. Telemetry counter `jdpp_delegation_depth_exceeded_total` is emitted.
- Idempotency keys derived from `incident_id` collapse duplicate triggers regardless of depth.

---

### 5.6 Diagrams roster

All Mermaid (`.mmd`) in `docs/architecture/diagrams/`. Existing diagrams retained.

| # | File (new) | Type | Purpose | Embedded in |
|---|---|---|---|---|
| D-01 | `prof-module-architecture.mmd` | `flowchart` | JDPP internal modules: API, Investigation Svc, Skill Runner, Agent Harness, MCP tool surface, Findings Store, Artifact Store, Audit Log | `02-component-responsibilities.md`, `10-jvm-skills-catalog.md` |
| D-02 | `prof-state-machine.mmd` | `stateDiagram-v2` | Investigation state machine | `11-prof-workflows.md` §2.6 |
| D-03 | `prof01-capture-sequence.mmd` | `sequenceDiagram` | W-PROF-01 happy path | `11-prof-workflows.md` §3 |
| D-04 | `prof02-thread-analysis.mmd` | `sequenceDiagram` | W-PROF-02 artifact → Skills pipeline → Findings | `11-prof-workflows.md` §4 |
| D-05 | `prof03-heap-analysis.mmd` | `sequenceDiagram` | W-PROF-03 hprof → MAT → HEAP-* Skills → Findings | `11-prof-workflows.md` §5 |
| D-06 | `prof04-flamegraph.mmd` | `sequenceDiagram` | W-PROF-04 JFR/async-profiler → FLM-* Skills | `11-prof-workflows.md` §6 |
| D-07 | `prof05-guardrail.mmd` | `flowchart` | PROF-05 decision tree | `11-prof-workflows.md` §7, `02-non-functional-requirements.md` |
| D-08 | `prof06-remediation.mmd` | `sequenceDiagram` | Findings → CODE → FIX → CHNG → (optional SREM mutation) | `11-prof-workflows.md` §8 |
| D-09 | `prof07-archiving.mmd` | `flowchart` | Artifact streaming + retention/lifecycle + redaction policy | `11-prof-workflows.md` §9 |
| D-10 | `inc01-full-investigation.mmd` | `sequenceDiagram` | Composite W-INC-01 | `11-prof-workflows.md` §10 |
| D-11 | `aiops-integration-overview.mmd` | `flowchart` | JDPP at center, all 8 siblings, contract IDs on edges | `12-aiops-integration-contracts.md` §3, `00-product-overview.md` |
| D-12 | `c-srem-exec.mmd` | `sequenceDiagram` | C-SREM Op-1 exec_request lifecycle | `12-aiops-integration-contracts.md` §C-SREM |
| D-13 | `c-code-pr-flow.mmd` | `sequenceDiagram` | C-CODE frame→source→PR | `12-aiops-integration-contracts.md` §C-CODE |
| D-14 | `c-chng-approval.mmd` | `sequenceDiagram` | C-CHNG proposal lifecycle and SREM cross-check | `12-aiops-integration-contracts.md` §C-CHNG |
| D-15 | `findings-data-model.mmd` | `classDiagram` | Finding envelope + per-type payloads + Evidence references | `10-jvm-skills-catalog.md` §2.2, `06-data-model-apis.md` |

**Existing diagrams kept as-is.** Each gets a one-line note in `diagrams/README.md` pointing to embedding location.

---

### 5.7 PRD-side edits (lighter touch)

#### 5.7.1 `00-product-overview.md`
- Insert "AIOps platform context" section after the vision statement, embedding D-11.
- Update doc-map table to list the 4 new architecture docs and the 15 new diagrams.
- **No change** to MTTH/cost/coverage success metrics.

#### 5.7.2 `02-non-functional-requirements.md`
- Add "PROF-05 Profiling Safety Guardrails" section with:
  - **NFR-G-01** Max profile duration per kind (thread 5 s, jstack-loop 30 s, JFR 30 s default / 60 s ceiling, async-profiler 30 s, heap-dump bounded by 32 GB MVP cap).
  - **NFR-G-02** CPU overhead ceiling (5% default, 10% emergency, cgroup-observed).
  - **NFR-G-03** Per-pod cooldown (5 min default, doubled after OOM-mid-capture).
  - **NFR-G-04** Per-cluster concurrency cap (configurable; MVP default = 5).
  - **NFR-G-05** Tenant budget (N captures/day; configurable).
  - **NFR-G-06** Blast-radius rule (deny if pod is sole healthy replica unless `force=true` from approved CHNG).
  - **NFR-G-07** Kill-switch SLO (cooperative cancel within 2 s p95).
- Cross-link each NFR-G-* to W-PROF-05 step and EC-R-* edge case.
- Embed D-07.

#### 5.7.3 `03-user-personas-stories.md`
- Append stories:
  - "SRE triggers JDPP through n8n on PagerDuty alert" → W-INC-01 path
  - "Developer consumes PROF-06 PR suggestion in code review" → C-CODE + C-CHNG path
  - "Platform admin reviews PROF-05 denial logs" → C-CHNG + audit path
- Keep existing personas; only append stories tagged with PROF-XX they exercise.

#### 5.7.4 `04-mvp-scope.md`
- Replace in-scope/out-of-scope sections with PROF-XX-anchored tables. Each row references the Skills (CAT-NN) and workflows (W-PROF-0X) tagged MVP.
- Re-anchor the 12-week plan to PROF-XX deliverables:
  - W1–2: foundations + C-ORCH + C-SREM + D-01/D-02
  - W3–5: PROF-01 + PROF-07 + W-PROF-01 end-to-end + EC-A-*, EC-C-* fixtures
  - W6–8: PROF-02 MVP Skills (THR-01..05) + W-PROF-02
  - W9–10: PROF-03 MVP Skills (HEAP-01..04, HEAP-10, GC-01..03) + W-PROF-03
  - W11: PROF-04 MVP Skills (FLM-01..02, JFR-01..03) + W-PROF-04
  - W12: PROF-06 narrow MVP (Findings → CODE lookup → comment-only PR, no auto-merge) + hardening
- Keep the 3 archetypes (deadlock, memory leak, GC storm) as acceptance demos; map each to the Findings it must produce.

#### 5.7.5 `05-enterprise-roadmap.md`
- **Q1 post-MVP**: THR-06/07, HEAP-05/06/07, JFR-04/06, FLM-03, GC-04; XC-02 multi-artifact correlation.
- **Q2 post-MVP**: THR-08/09, HEAP-08/09, JFR-05, FLM-04; OpenJ9 javacore parser; multi-cluster federation.
- **Q3 post-MVP**: Auto-mutation PROF-06 (currently comment-only) behind CHNG-XX policy; SOP-XX back-feed pipeline.
- **Future**: GraalVM native-image support; proactive (pre-incident) profiling; cross-tenant fleet anomaly detection.

---

### 5.8 Cross-link map

```
docs/prds/00-product-overview.md
  → embeds D-11
  → links: 12-aiops-integration-contracts.md
  → links: 10-jvm-skills-catalog.md (doc-map entry)

docs/prds/01-functional-requirements.md
  PROF-01..07 each → 12-aiops-integration-contracts.md §C-*
  PROF-01..07 each → 11-prof-workflows.md §W-PROF-0X
  PROF-02/03/04   → 10-jvm-skills-catalog.md §<category>
  PROF-05         → 02-non-functional-requirements.md §NFR-G-*
  PROF-07         → 11-prof-workflows.md §W-PROF-07 + EC-A-*

docs/prds/02-non-functional-requirements.md
  NFR-G-* → 11-prof-workflows.md §W-PROF-05
  NFR-G-* → 13-prof-edge-cases.md §EC-R-*
  embeds D-07

docs/prds/04-mvp-scope.md
  table rows → 10-jvm-skills-catalog.md (Skill IDs)
  table rows → 11-prof-workflows.md (Workflow IDs)
  table rows → 13-prof-edge-cases.md (EC IDs)

docs/architecture/02-component-responsibilities.md
  embeds D-01
  updated: add "MCP tool surface" component + "Skill Runner" component

docs/architecture/06-data-model-apis.md
  embeds D-15
  updated: add Finding schema versioning rules, evidence-reference rules

docs/architecture/10-jvm-skills-catalog.md (NEW)
  → 12-aiops-integration-contracts.md (export policy)
  → 13-prof-edge-cases.md (FP guards → EC entries)

docs/architecture/11-prof-workflows.md (NEW)
  embeds D-02..D-10
  → 12-aiops-integration-contracts.md per actor
  → 13-prof-edge-cases.md per F#

docs/architecture/12-aiops-integration-contracts.md (NEW)
  embeds D-11..D-14
  → 13-prof-edge-cases.md §EC-I-* and §EC-T-*

docs/architecture/13-prof-edge-cases.md (NEW)
  back-links to W-PROF-0X §F# and Skill FP guards
```

---

## 6. Migration / rollout

### 6.1 Order of writing

Docs are independent in content but cross-linked. To verify links during writing, write leaves first then docs that embed them:

1. **Leaf docs (no inbound deps):** all 15 new Mermaid diagrams (D-01..D-15).
2. **Architecture catalog/contract docs:** `10-jvm-skills-catalog.md`, `12-aiops-integration-contracts.md`, `13-prof-edge-cases.md`.
3. **Architecture workflow doc:** `11-prof-workflows.md` (depends on 10/12/13 and most diagrams).
4. **PRD updates:** `01-functional-requirements.md` (depends on 10/11/12/13), then `02` (depends on 11/13/D-07), then `04` (depends on 10/11/13), then `03` and `05`.
5. **PRD overview:** `00-product-overview.md` last (depends on D-11 and the new doc map).

### 6.2 No code changes

This refactor produces documentation only. No source files, build configs, or test fixtures are added by this change. Test-fixture paths referenced in edge-case entries (e.g., `tests/fixtures/edge_cases/ec_c_04_oomkilled/`) are forward references for the implementation plan.

### 6.3 Backward compatibility

Old FR-x.y IDs become aliases in the traceability matrix (PRD 01 Appendix A). No inbound links from other docs become broken; any external doc still referencing `FR-2.1` can find it mapped to `PROF-02` via the matrix.

---

## 7. Risks & open questions

### 7.1 Risks

| Risk | Mitigation |
|---|---|
| Scope creep into adjacent areas (refactoring existing arch docs, rewriting old PRDs) | Explicit non-goals in §2. Existing diagrams retained. PRD 00/02/03/05 receive only additive edits. |
| Terminology drift (inventing new names for established concepts) | CLAUDE.md terminology rules §1.4 + glossary in PRD 01 Appendix B. |
| Drafted SREM/CODE/CHNG contracts may not match sibling teams' real APIs | Mark all 8 contracts as "draft" until aligned with sibling teams. The brainstorm explicitly drafts our side; cross-team review is a follow-up. |
| Skills catalog over-promises (32 patterns) | MVP/post-MVP tags. PRD 04 only commits to 17 MVP Skills. The remaining 15 are roadmap. |
| Findings-only invariant violated by an integration | Cross-contract policy §5.2 (Findings export) enumerates exactly what each sibling may consume, and `C-OBS` is explicitly read-only. |

### 7.2 Open questions — resolved (2026-05-28)

All previously-open questions resolved by product owner. Decisions are normative for downstream docs.

| # | Question | **Decision** | Downstream impact |
|---|---|---|---|
| Q1 | PROF-05 thread-dump cap | **Keep 30 s** as stated in the AIOps PDF. No split between point-in-time and loop sampling at the requirement level. | NFR-G-01 specifies a single 30 s cap for thread-dump capture. |
| Q2 | PROF-07 streaming heap-dump upload via SREM-XX | **Supported.** SREM-XX executes the capture and uploads directly to S3. JDPP pulls the result from S3. | C-SREM Op-1 response: `stream_target_uri` written by SREM; JDPP reads from S3 by `artifact.uri`. No direct JDPP→pod streaming. EC-C-05 (disk pressure) is owned by SREM, not JDPP. |
| Q3 | Truncated artifacts (W-PROF-01 §F6) | **Tag `Truncated=true`** on the existing `READY_FOR_ANALYSIS` state. No distinct `PARTIAL` state. | Findings produced from truncated artifacts carry `quality_flag: truncated`. XC-01 admits the artifact but propagates the flag. |
| Q4 | C-CODE handling of third-party / no-source frames | **CODE-XX has tenant source access.** PROF-06 is **proposal-only** (no auto-fix execution). For frames without source, the proposal records a library-upgrade recommendation rather than a code patch. | C-CODE contract: tenant-scoped source access. PROF-06 outputs `Proposal` objects (never executes). FIX-XX is the eventual executor (post-MVP). |
| Q5 | C-CHNG staging-env fast-path | **No fast-path.** Staging always requires approval. | C-SREM Op-5 always validates `proposal_id` against CHNG-XX regardless of environment. No env-conditional bypass. |
| Q6 | RCA loop-prevention | **Allow but warn.** Do not hard-reject `delegation_depth > 1`; log a warning and proceed. | §5.5.5.3 amended: warn-and-proceed, not reject. `delegation_depth` still tracked for telemetry. |
| Q7 | OpenJ9 `javacore` format | **Post-MVP.** Confirmed. | PRD 04 MVP scope explicitly excludes OpenJ9. PRD 05 places it on the roadmap. |
| Q8 | Multi-snapshot Skills auto-run | **Explicit request only.** No automatic invocation when ≥2 dumps exist. | THR-06/07 (post-MVP) and XC-02 invoked only via explicit MCP tool call from the agent harness. Reduces surprise compute and FP risk. |
| Q9 | PROF-06 mutation scope | **Comment-only PRs through MVP and Post-MVP-Q1/Q2.** Auto-mutation deferred to Post-MVP-Q3 behind CHNG-XX policy. | PRD 04 + PRD 05: PROF-06 MVP = comment-only PR via CODE-XX. C-SREM Op-5 not exercised by PROF-06 until Q3. |

No remaining open questions. The spec is decision-complete.

---

## 8. Acceptance criteria for the refactor itself

- [ ] All PROF-01..07 appear as primary section IDs in `01-functional-requirements.md`.
- [ ] Every PROF-XX has a traceability row to its absorbed legacy FR-x.y IDs in PRD 01 Appendix A.
- [ ] PRD 01 §3 (PROF-02) matches the worked-example depth shown in §5.1.3 of this spec.
- [ ] All 32 Skills in `10-jvm-skills-catalog.md` follow the per-Skill template.
- [ ] HEAP-02 entry meets the worked-example depth (full schema, FP guards, severity rules) shown in §5.2.4.
- [ ] All 10 workflows in `11-prof-workflows.md` follow the per-workflow template and reference at least one edge case.
- [ ] W-PROF-01 matches the worked-example depth shown in §5.3.3.
- [ ] All 8 contracts in `12-aiops-integration-contracts.md` follow the per-contract template.
- [ ] C-SREM matches the worked-example depth shown in §5.5.4.
- [ ] All 39 enumerated edge cases in §5.4.3 exist as entries in `13-prof-edge-cases.md`.
- [ ] EC-C-04 matches the worked-example depth shown in §5.4.4.
- [ ] 15 new diagrams exist in `docs/architecture/diagrams/` and are embedded by at least one document.
- [ ] CLAUDE.md architecture invariants explicitly reaffirmed in PRD 00 §"AIOps platform context" and in §1 of each new architecture doc.
- [ ] Cross-link map (§5.8) holds: every reference resolves to an existing section or file.
- [ ] No existing PRD section is deleted; all changes to PRD 00/02/03/04/05 are additive or restructuring-with-preservation.
- [ ] Terminology audit passes: no occurrence of "agent framework" misused for "agent harness"; no "LLM proxy"; "Skill" and "Finding" capitalized when referring to the platform concept.

---

## 9. Implementation patterns

This refactor is documentation-only, but the docs encode contracts the implementation must satisfy. The patterns below are normative guidance for the implementation phase that follows.

**TDD and DDD are not alternatives.** TDD is a process discipline; DDD is a modeling discipline. JDPP uses both, at different layers.

### 9.1 Pattern matrix

| Layer | Pattern | Why |
|---|---|---|
| **Skills** (THR-*, HEAP-*, JFR-*, FLM-*, GC-*, XC-*) | **TDD, strict** | Each Skill is a pure function `artifact → Findings`. Deterministic, reproducible, fixture-driven. The catalog already specifies acceptance fixtures (e.g., "12 synthetic deadlocks, 100 healthy dumps"). Write fixture + expected Findings JSON first, then implement. CLAUDE.md §4 mandates this. |
| **Edge cases** (EC-A/C/N/G/I/R/T) | **TDD** | Each EC entry already names a `tests/fixtures/edge_cases/...` path. The fixture *is* the spec. |
| **Workflows** (W-PROF-0X) | **TDD via state-machine contract tests** | Each workflow's failure-path table (F1..F9) becomes a parametrized test matrix: given trigger → assert terminal state + audit chain. |
| **Domain core** (Investigation Svc, Findings Store, Skill Runner, MCP tool surface) | **DDD (light)** | Clear ubiquitous-language terms — `Investigation`, `Skill`, `Finding`, `Artifact`, `Proposal`. Aggregates: `Investigation` owns its state transitions and references to `Artifacts` and `Findings`. Bounded contexts map naturally to PROF-XX modules + sibling integration ACLs. |
| **AIOps integration contracts** (C-SREM, C-CODE, C-OBS, …) | **DDD anti-corruption layer + consumer-driven contract tests** | Each contract is a boundary. Implement one adapter per sibling so SREM-XX / CODE-XX schema changes don't ripple into the domain core. Use Pact-style consumer contract tests against recorded responses. |
| **Agent harness** | **Eval-driven (golden traces + regression suite)** | LLM behavior isn't unit-testable in the classical sense. Use prompt regression + golden-trace tests on canned Findings inputs. Confidence threshold checks per PROF-06. |

### 9.2 DDD bounded contexts and ubiquitous language

The capitalized terms in this spec — **Investigation**, **Skill**, **Finding**, **Artifact**, **Proposal**, **Evidence**, **Guardrail** — are the ubiquitous language. They must appear unchanged in code, APIs, tests, telemetry, and docs.

Suggested bounded contexts:

```
Diagnostics Core (domain core)
  Aggregates: Investigation, Findings, SkillCatalog
  Value objects: Severity, Confidence, EvidenceRef, ArtifactRef
  Invariants enforced here: Findings-only, schema versioning, state machine

Capture Context
  Owns: PROF-01 + PROF-07 (capture orchestration + archiving)
  Adapter: SremAdapter (ACL for C-SREM)
  Adapter: ObjectStoreAdapter

Analysis Context
  Owns: Skill execution (PROF-02/03/04)
  Pure functions: skill registry + skill runners
  No external dependencies — only Artifact bytes → Findings

Interpretation Context (agent harness)
  Owns: PROF-06 proposal synthesis
  Consumes Findings; produces Proposals (never executes them)

Integration ACLs (one per sibling)
  OrchAdapter, SremAdapter, ObsAdapter, CodeAdapter, FixAdapter,
  ChngAdapter, SopAdapter, RcaAdapter
  Each translates sibling schemas <-> domain types. No leakage either way.
```

### 9.3 TDD execution rules (per implementation phase)

Every implementation phase produces two artifacts in order:

1. **Failing test + fixture** — derived directly from the spec's acceptance criteria (§8) or a Skill/EC/Workflow entry.
2. **Implementation** that makes it pass.

Phase-level verification gates (enforced by `executing-plans` checkpoints):

- All new tests must fail before any implementation code is written for the phase.
- All tests in the phase must pass before the phase is marked complete.
- No code added that isn't traceable to a Skill ID, EC ID, Workflow F#, or PROF-XX.a sub-requirement.

### 9.4 Patterns explicitly NOT adopted

| Pattern | Reason rejected |
|---|---|
| BDD / Gherkin | Acceptance criteria are already in structured tables. Adding Gherkin is ceremony without information gain. |
| Full Clean / Hexagonal Architecture | DDD-light + per-sibling ACL gives the same isolation without the ceremony. |
| Event sourcing | The audit log provides the forensic narrative. ES complexity is unjustified. |
| CQRS | Read/write paths are not skewed enough to warrant it at MVP. Revisit if Findings query patterns demand it post-MVP. |
| Agent frameworks (LangChain / LangGraph / AutoGen / CrewAI) | Per CLAUDE.md terminology + architecture invariants: JDPP uses an **agent harness**, not an agent framework. Framework abstractions hide the tool-mediated boundary that the Findings-only invariant relies on. |

### 9.5 Test corpus structure

```
tests/
  fixtures/
    skills/
      thr_01_deadlock/        # one folder per Skill, fixture + expected Findings JSON
      thr_02_pool_exhaustion/
      heap_02_classloader_leak/
      ...
    edge_cases/
      ec_a_01_corrupted_hprof/
      ec_c_04_oomkilled/
      ...
    workflows/
      w_prof_01_happy/
      w_prof_01_f7_oomkilled/  # one folder per failure path
      ...
  acceptance/
    prof01_*.py
    prof02_*.py
    ...
  contracts/
    c_srem_v2.recorded.json    # consumer-driven contract responses
    c_code_v1.recorded.json
    ...
  harness/
    golden_traces/             # canned Findings → expected harness reasoning
```

Path conventions referenced from spec §5.2 (Skills), §5.4 (ECs), §5.3 (Workflows), §5.5 (Contracts) are normative — implementation must use these paths so the docs and tests stay in lockstep.

---

## 10. Plan handoff

On approval of this spec:

1. Run the self-review checklist (below).
2. Invoke the **writing-plans** skill to produce a phased implementation plan. Each phase will be a coherent slice of doc edits with verification steps per phase (e.g., link integrity check, terminology audit, traceability-matrix completeness).
3. Implementation will follow the **executing-plans** skill with review checkpoints between phases.

### 10.1 Self-review checklist (run before invoking writing-plans)

- [ ] Architecture invariants preserved? — Restated in §1.3 and in each new doc's §1.
- [ ] Terminology matches CLAUDE.md? — Agent harness / MCP / Skill / Finding / workflow orchestrator used consistently. No invented synonyms.
- [ ] Findings-only invariant preserved? — Explicit in §5.2 catalog, §5.5.5.2 export policy, and C-OBS read-only enrichment.
- [ ] Tool-mediated side effects? — §5.5.5.1 production-mutation gate + C-SREM as sole executor.
- [ ] Human-in-the-loop? — PROF-06 worked-MVP scope is comment-only PR; full auto-mutation deferred behind CHNG-XX approval.
- [ ] Loop-prevention? — §5.5.5.3.
- [ ] Every requirement testable? — PROF sub-requirements carry acceptance criteria; Skills carry fixture-corpus refs; ECs carry test-fixture refs.
- [ ] Versioning rules? — §5.5.1 §2.4 + per-Skill version + Finding `schema_version`.
- [ ] PII handling addressed? — §5.5.1 §2.8 PII class + redaction-by-default for artifact content.
- [ ] Backward compat for existing PRDs? — Old FR-x.y kept in traceability matrix; no orphan inbound references.
