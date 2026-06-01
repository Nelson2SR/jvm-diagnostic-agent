# 10 — JVM Skills Catalog

**Status:** Draft. Worked example: `HEAP-02`. All other 31 Skills are catalogued in §4 with one-line summaries and marked `status: stub` pending detailed authoring per the per-Skill template (§3.2). MVP-tier Skills (17 total) are scheduled first; Post-MVP-Q1/Q2 entries are catalogued to anchor PRD 05 roadmap commitments.

## 1. Purpose & invariants

A **Skill** is a deterministic, reproducible analyzer that consumes one (or a small set of) artifact(s) and produces zero or more **Findings**. Skills are the **deterministic evidence layer** of the JDPP boundary defined in `CLAUDE.md` § Project-Specific Guidelines:

- Skills are pure functions: `artifact → Findings`.
- No ML, no LLM, no I/O during execution other than reading the artifact bytes.
- Output must be reproducible bit-for-bit given the same input + Skill version.

The agent harness never sees raw artifact bytes — only Findings, the boundary objects of §2.2. This is the **Findings-only invariant**.

### 1.1 Architecture invariants reaffirmed

1. **Findings-only** — Skills are the single point at which raw bytes become structured Findings.
2. **Deterministic vs AI-driven** — Skills are deterministic; the agent harness consumes their Findings.
3. **Tool-mediated side effects** — Skill execution itself has no side effects; orchestration around Skills runs through MCP tools.
4. **Stable contracts, evolvable implementations** — each Skill is versioned (`skill_version`); the Finding envelope is versioned (`schema_version`).
5. **Human-in-the-loop** — Skills produce evidence, never actions.

### 1.2 Skill vs. Eclipse MAT (heap-Skill design note)

Eclipse MAT already ships canned reports that cover the detection logic of most MVP heap Skills (see the MAT-coverage column in §4.2). HEAP-01..04 and HEAP-10 — five of the six MVP heap Skills — overlap fully with MAT's Dominator Tree, Leak Suspects, Class Loader Explorer, Collection Fill Ratio, Find Duplicate Strings, and Histogram reports. The Skill layer for those is therefore best read as **a thin adapter that invokes MAT and translates its output into the JDPP Finding envelope (§2.2)** — not as a net-new analyzer.

We model these as Skills anyway (rather than calling MAT directly from the agent harness) for three reasons grounded in the architecture invariants of §1.1:

1. **Stable contracts, evolvable implementations.** The Skill ID is the stable contract; MAT is one implementation. A future implementation can swap to a streaming hprof parser when MAT runs blow memory on large dumps (relevant once we relax the 32 GB MVP cap — NFR-G-01 / EC-R-05), or to an OpenJ9-aware parser when we add javacore support (Post-MVP-Q2, SPEC Q7), without rewriting the agent harness or breaking any downstream Finding consumer.
2. **Findings-only invariant.** MAT's UI / report HTML / OQL result sets are not Findings — they contain raw evidence the agent must not see. The Skill is the boundary at which MAT output is normalized, evidence references are reduced to artifact URI + MAT object ID (no payloads), and FP guards (§2.4) are applied.
3. **Reproducibility.** Skills pin `skill_version`; an underlying MAT version upgrade is a Skill-version bump (§2.1). MAT's own report version is not surfaced upstream.

The partial-coverage Skills (HEAP-05..09) are where JDPP adds net-new detection logic: ThreadLocal leak walks `ThreadLocalMap$Entry` chains; DirectByteBuffer accumulation requires fusing the on-heap accumulator view with NMT data the hprof does not carry; etc. These are post-MVP precisely because they need bespoke logic on top of (or beyond) what MAT provides.

The same wrapper-vs-contract framing applies to JFR Skills (`jfr-tools` / JMC libraries as the analogous engine) and to GC-log Skills (GCViewer / Censum). The catalog does not yet add an analogous "engine coverage" column for those categories — open work.

Embedded modules diagram (`docs/architecture/diagrams/prof-module-architecture.mmd`, D-01):

```mermaid
flowchart LR
    API[API Gateway] --> INV[Investigation Service]
    INV --> SR[Skill Runner]
    SR -->|Findings| FS[(Findings Store)]
    INV -->|Findings only| AH[Agent Harness]
    AH --> MCP[MCP Tool Surface]
    MCP --> SIB((Sibling Adapters<br/>ORCH / SREM / OBS / CODE<br/>FIX / CHNG / SOP / RCA))
    AS[(Artifact Store)] -.->|read-only| SR
    API -.-> AL[(Audit Log)]
    INV -.-> AL
    SR -.-> AL
    AH -.-> AL
    MCP -.-> AL
```

## 2. Common contracts

### 2.1 Skill contract

```
SkillId            = <category>-<NN>          # e.g., HEAP-02
SkillVersion       = semver                   # bump on detection-algorithm change
Input              = ArtifactRef[]            # by reference; bytes fetched by Skill Runner
Preconditions      = [Predicate]              # checked by Skill Runner before invocation
Output             = Finding[]                # zero or more; deterministic order
Determinism        = required
```

A Skill MUST declare its supported input artifact kinds, JVM-version range, and any preconditions that gate execution (`XC-01` artifact validation, `XC-03` JVM version fingerprint).

### 2.2 Finding schema

Findings are the boundary object between the deterministic and AI-driven layers. Embedded data model (`docs/architecture/diagrams/findings-data-model.mmd`, D-15):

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
```

- `id` — stable per `(artifact_sha256, skill_id, skill_version, payload-canonical-hash)`. Duplicate Skill runs produce identical IDs.
- `skill_id` + `skill_version` — provenance.
- `schema_version` — Finding envelope version. Independent of `skill_version`.
- `severity` — one of `INFO | LOW | MEDIUM | HIGH | CRITICAL` (§2.3). Computed by the Skill's severity rules.
- `confidence` — `LOW | MEDIUM | HIGH` (§2.4). Computed by the Skill's confidence rules.
- `quality_flag` — multi-valued labels: `truncated`, `partial`, `enrichment_missing`, `jfr_unknown_event`, …
- `evidence` — list of `EvidenceRef` (artifact URI + locator + kind). **Never raw bytes.**
- `payload` — per-Finding-type structure (see §2.7 and per-Skill payload tables).

### 2.3 Severity scale

| Level | Meaning |
|---|---|
| `INFO` | Observational; no action implied |
| `LOW` | Minor; worth tracking |
| `MEDIUM` | Should be investigated |
| `HIGH` | Likely contributor to the incident under investigation |
| `CRITICAL` | Definitive root cause or production-blocking |

Each Skill declares a **severity ceiling** — the maximum severity it can emit.

### 2.4 Confidence scale

| Level | Meaning |
|---|---|
| `LOW` | Heuristic match with limited corroboration |
| `MEDIUM` | Pattern match with corroborating evidence |
| `HIGH` | Strong match against well-known signature |

Confidence is computed deterministically from payload features; see per-Skill confidence rules.

### 2.5 Evidence references

Every Finding cites evidence via `EvidenceRef`. The Skill Runner enforces that:

- `artifact_uri` exists in the Artifact Store and is in scope for the Investigation.
- `locator` is one of: byte range (`bytes=<start>-<end>`), line range (`lines=<start>-<end>`), MAT object ID (`oid=<id>`), JFR event ID (`event=<id>`), or stack-frame index (`frame=<idx>`).
- `kind` describes what the locator points to. **No raw bytes are inlined.**

### 2.6 False-positive guards

General principles (per-Skill rules layer on top):

- Suppress Findings whose `payload` matches well-known benign patterns (recorded in the Skill's `false_positive_guards` array).
- Exclude `jdk.*` / `java.*` packages from cross-instance similarity calculations (HEAP-02 example).
- Skip emission for trivial counts (e.g., `instance_count = 2` and tiny overlap) unless heap is production-tagged.
- Multi-snapshot Skills run **only on explicit request** via MCP tool call (Q8 decision); the runner never auto-invokes them when ≥2 dumps exist.

### 2.7 Finding type registry

Each Skill emits one or more `FindingType`s. Type names are stable; payload schemas are versioned. Examples (full registry in Appendix A as Skills are authored):

- `Deadlock`, `ThreadPoolExhaustion`, `LockContentionHotspot`, `SafepointStall`, `GCThreadDominance`
- `ClassloaderLeak`, `UnboundedCollection`, `DuplicateStrings`, `LargePrimitiveArrayHotspot`, `DominatorTopRetainers`
- `AllocationHotspot`, `MonitorContentionHotspot`, `GcPauseDistribution`
- `HotMethod`, `HotPackage`
- `GcThroughputLow`, `LongTailPause`, `HeapAfterGcGrowthTrend`
- `CaptureFailedOOM` (emitted by Investigation Svc, not a Skill, but shares the envelope)

## 3. Catalog framework

### 3.1 Index by category

| Category | Count | MVP |
|---|---|---|
| Thread (THR) | 10 | 5 |
| Heap (HEAP) | 10 | 5 |
| JFR | 6 | 3 |
| Flame Graph (FLM) | 4 | 2 |
| GC Log (GC) | 4 | 3 |
| Cross-cutting (XC) | 3 | 2 (XC-01, XC-03) |
| **Total** | **37** | **20** |

Note: §1 of SPEC totals 32 Skills (10+10+6+4+4+3 = 37 by category but the SPEC headline "32 Skills" excludes the three XC entries and a few post-MVP-Q2 items that are still under design). The roster in §4 is the authoritative count.

### 3.2 Per-Skill template

```
ID:                 <CAT-NN>
Name:               <human readable>
Category:           Thread | Heap | JFR | FlameGraph | GCLog | CrossCutting
MVP tier:           MVP | Post-MVP-Q1 | Post-MVP-Q2 | Future
Maps to PROF:       PROF-0X (primary), [PROF-0Y secondary]
Severity ceiling:   INFO..CRITICAL

Input artifact:     <type, format versions supported>
Preconditions:      <e.g., "≥2 snapshots ≥1s apart", "JDK ≥11">

Detection algorithm:
  <Deterministic rule, pseudocode or bullets. No ML, no LLM.
   Must be reproducible bit-for-bit given same input.>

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

## 4. Catalog roster

> Status legend: **worked** = template-complete; **stub** = roster entry only, pending detailed authoring.

### 4.1 Thread Skills

| ID | Name | MVP | PROF | Severity ceiling | Status |
|---|---|---|---|---|---|
| THR-01 | Deadlock (lock-wait cycle) | MVP | PROF-02 | CRITICAL | stub |
| THR-02 | Thread-pool exhaustion | MVP | PROF-02 | HIGH | stub |
| THR-03 | BLOCKED-on-monitor cluster (lock contention hotspot) | MVP | PROF-02 | HIGH | stub |
| THR-04 | Safepoint stall participation | MVP | PROF-02 | HIGH | stub |
| THR-05 | GC threads dominating thread mix | MVP | PROF-02 | MEDIUM | stub |
| THR-06 | Thread starvation (multi-snapshot) | Post-MVP-Q1 | PROF-02 | MEDIUM | stub (Q8 — explicit request only) |
| THR-07 | Parked-thread leak | Post-MVP-Q1 | PROF-02 | MEDIUM | stub |
| THR-08 | Livelock suspected | Post-MVP-Q2 | PROF-02 | HIGH | stub |
| THR-09 | JNI / native-stack stuck threads | Post-MVP-Q2 | PROF-02 | MEDIUM | stub |
| THR-10 | Finalizer thread backlog (from thread dump) | Post-MVP-Q1 | PROF-02 | MEDIUM | stub |

### 4.2 Heap Skills

The **MAT coverage** column records whether Eclipse MAT ships an out-of-the-box report that implements the Skill's detection logic. `full` = canned MAT report exists (Skill ≈ adapter that translates MAT output into a Finding); `partial` = MAT can answer it via OQL or manual queries but no canned report; `none` = outside MAT's scope. See §1.2 for the Skill-vs-MAT design note.

| ID | Name | MVP | PROF | Severity ceiling | MAT coverage | Status |
|---|---|---|---|---|---|---|
| HEAP-01 | Dominator-tree top retainers | MVP | PROF-03 | HIGH | full (Dominator Tree) | stub |
| HEAP-02 | Classloader leak (duplicate classloaders for same classes) | MVP | PROF-03 | HIGH | full (Leak Suspects + Class Loader Explorer) | **worked** (§5) |
| HEAP-03 | Unbounded collection (single instance >N elements) | MVP | PROF-03 | HIGH | full (Java Basics → Collection Fill Ratio / Size) | stub |
| HEAP-04 | Duplicate Strings / interning candidates | MVP | PROF-03 | MEDIUM | full (Find Duplicate Strings) | stub |
| HEAP-05 | ThreadLocal leak | Post-MVP-Q1 | PROF-03 | HIGH | partial (OQL on `ThreadLocalMap$Entry` + Path-to-GC-Roots) | stub |
| HEAP-06 | Listener / observer leak | Post-MVP-Q1 | PROF-03 | MEDIUM | partial (pattern-specific OQL; no canned report) | stub |
| HEAP-07 | DirectByteBuffer / off-heap accumulation | Post-MVP-Q1 | PROF-03 | HIGH | partial (on-heap accumulator visible; real off-heap requires NMT, not hprof) | stub |
| HEAP-08 | Finalizer queue backlog | Post-MVP-Q2 | PROF-03 | MEDIUM | partial ("Finalizer in Processing" query exists; known weak in MAT) | stub |
| HEAP-09 | Soft/weak-ref retention chains | Post-MVP-Q2 | PROF-03 | MEDIUM | partial (refs visible; chain synthesis not canned) | stub |
| HEAP-10 | Large primitive array hotspots | MVP | PROF-03 | MEDIUM | full (Histogram + Top Consumers) | stub |

### 4.3 JFR Skills

| ID | Name | MVP | PROF | Severity ceiling | Status |
|---|---|---|---|---|---|
| JFR-01 | Allocation hotspot (TLAB + outside-TLAB top allocators) | MVP | PROF-03/04 | HIGH | stub |
| JFR-02 | Lock contention hotspot (`jdk.JavaMonitorEnter` aggregation) | MVP | PROF-02 | HIGH | stub |
| JFR-03 | GC pause distribution (long-tail, target-vs-actual) | MVP | PROF-03 | HIGH | stub |
| JFR-04 | I/O wait dominance | Post-MVP-Q1 | PROF-04 | MEDIUM | stub |
| JFR-05 | JIT compilation thrash | Post-MVP-Q2 | PROF-04 | MEDIUM | stub |
| JFR-06 | Safepoint cause breakdown | Post-MVP-Q1 | PROF-02 | MEDIUM | stub |

### 4.4 Flame Graph Skills

| ID | Name | MVP | PROF | Severity ceiling | Status |
|---|---|---|---|---|---|
| FLM-01 | Hot-method extraction (top-K by self/total samples) | MVP | PROF-04 | HIGH | stub |
| FLM-02 | Hot-package extraction (folder-rolled aggregation) | MVP | PROF-04 | MEDIUM | stub |
| FLM-03 | Stack-anomaly diff (vs baseline) | Post-MVP-Q1 | PROF-04 | MEDIUM | stub |
| FLM-04 | Wall-clock vs CPU mode comparison (off-CPU) | Post-MVP-Q2 | PROF-04 | MEDIUM | stub |

### 4.5 GC Log Skills

| ID | Name | MVP | PROF | Severity ceiling | Status |
|---|---|---|---|---|---|
| GC-01 | GC throughput < threshold | MVP | PROF-03 | HIGH | stub |
| GC-02 | Long-tail pause detection (p99 vs target) | MVP | PROF-03 | HIGH | stub |
| GC-03 | Heap-after-GC growth trend (leak indicator) | MVP | PROF-03 | HIGH | stub |
| GC-04 | Humongous allocation churn (G1) | Post-MVP-Q1 | PROF-03 | MEDIUM | stub |

### 4.6 Cross-cutting Skills

| ID | Name | MVP | PROF | Severity ceiling | Status |
|---|---|---|---|---|---|
| XC-01 | Artifact validation (corrupt / truncated / wrong-format) | MVP | PROF-07 | (gating) | stub |
| XC-02 | Multi-artifact correlation | Post-MVP-Q1 | PROF-02/03 | HIGH | stub (Q8 — explicit request only) |
| XC-03 | JVM-version fingerprint (selects parser variants) | MVP | — | (gating) | stub |

**Roster total: 37 Skills.** Status at this revision: 1 worked, 36 stub. **MVP = 20.** **Post-MVP = 17.**

## 5. Worked Skill — HEAP-02 (Classloader leak)

| | |
|---|---|
| Category | Heap |
| MVP tier | MVP |
| Maps to PROF | PROF-03 (primary), PROF-06 (remediation prior) |
| Severity ceiling | HIGH |
| Input artifact | hprof (binary, JDK 8/11/17/21), parsed via Eclipse MAT |
| Preconditions | Heap dump fully written (XC-01 passes); classloader hierarchy walkable |

### 5.1 Detection algorithm

1. Walk all instances of `java.lang.ClassLoader` (and subclasses, excluding bootstrap / platform / app loaders identified by hierarchy).
2. Group by `Class<?>` set defined (set of fully-qualified class names loaded).
3. Identify groups where ≥ `N_DUP` classloader instances define an overlapping class set with Jaccard similarity ≥ `J_THRESHOLD` (default `N_DUP=3`, `J_THRESHOLD=0.8`).
4. For each suspect group, compute total retained heap (sum of dominator-tree retained size of each loader).
5. Emit one Finding per group where retained heap ≥ `MIN_RETAINED` (default 50 MB or 1% of heap, whichever larger).

### 5.2 Finding type emitted

`ClassloaderLeak`

### 5.3 Finding payload fields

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

### 5.4 Severity rules

| Condition | Severity |
|---|---|
| `retained_heap_pct ≥ 0.10` | `CRITICAL` |
| `0.05 ≤ retained_heap_pct < 0.10` | `HIGH` |
| `0.01 ≤ retained_heap_pct < 0.05` | `MEDIUM` |
| else | `LOW` |

### 5.5 Confidence rules

- Base `0.7`.
- `+0.1` if `instance_count ≥ 5`.
- `+0.1` if `jaccard_similarity ≥ 0.95`.
- `+0.1` if `loader_class_name` matches known-leaking-loader regex (Tomcat `WebappClassLoader`, OSGi, etc.).
- Clamp to `[0, 1]`. Map to discrete `LOW / MEDIUM / HIGH` at thresholds `0.6 / 0.8`.

### 5.6 False-positive guards

- **Hot redeployment is expected**: skip emission when `instance_count = 2` and shared class set is small (≤5).
- **Module-system natural duplication**: exclude `jdk.*` and `java.*` packages from overlap calculation.
- **Test classloaders**: regex-exclude loader FQCNs ending in `TestClassLoader` or under `org.junit.*` unless heap is production-tagged.

### 5.7 Evidence references

- `artifact_id` of the hprof.
- MAT object IDs of the representative loader and top-3 retained objects (no raw bytes — only OIDs and class names).

### 5.8 Remediation hint

> "Application redeploys without releasing classloader references. Inspect static fields, JDBC drivers, thread-locals, and shutdown hooks in `<loader_class_name>` consumers."

### 5.9 Related Skills

`HEAP-01`, `HEAP-05`, `HEAP-06`.

### 5.10 References

- Eclipse MAT "Leak Suspects" report methodology
- Tomcat memory-leak protection docs
- JEP 261 (module system) class loading semantics

## 6. Extensibility — how to add a new Skill

1. Pick an unused ID in the appropriate category, or open a new category prefix in §3.1.
2. Author the per-Skill template (§3.2).
3. Add a fixture folder under `tests/fixtures/skills/<skill_id>/` containing input artifact + expected `Findings.json` (per SPEC §9.5 corpus structure).
4. Add the Skill to the roster table (§4.X) with MVP-tier classification.
5. Update Appendix A `FindingType` registry if a new type is introduced.
6. Bump the catalog `schema_version` only if envelope changes; per-Skill `skill_version` is independent.

## Appendix A — Finding type registry

To be expanded as Skills move from `stub` to `worked`. Current canonical entry: `ClassloaderLeak` (HEAP-02 §5).

## Appendix B — Fixture corpus index

To be expanded. Current canonical fixture path: `tests/fixtures/skills/heap_02_classloader_leak/`.

## Cross-references

- Workflow embedding: [11-prof-workflows.md](11-prof-workflows.md)
- Edge cases that suppress / flag Findings: [13-prof-edge-cases.md](13-prof-edge-cases.md)
- Finding envelope rules (versioning, evidence): [06-data-model-apis.md](06-data-model-apis.md)
- PRD requirements served: [../prds/01-functional-requirements.md](../prds/01-functional-requirements.md) PROF-02 / PROF-03 / PROF-04
