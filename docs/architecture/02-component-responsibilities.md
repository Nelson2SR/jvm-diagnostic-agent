# Architecture 02 — Component Responsibilities

This document answers questions 2, 3, and 4 of the project requirement: who owns what, what the agent must never own, and what must be deterministic vs AI-driven.

## 1. Agent — What it Owns

The Agent owns *planning, judgment, synthesis, and conversation*. Concretely:

- Selecting which Skills to run for a given trigger, in what order, and with what configuration.
- Deciding when to fetch additional context via MCP tools (deployments, alerts, dashboard panels, K8s events).
- Ranking root-cause hypotheses against the collected Findings.
- Writing the executive summary and technical narrative in the RCA report.
- Drafting remediation recommendations grouped by horizon (immediate / short-term / long-term).
- Responding to investigator follow-up questions by invoking the right Skills/tools.
- Requesting a re-capture of artifacts when initial findings are inconclusive (e.g., "a second thread dump 30s later").

The Agent does this with constrained reasoning: it operates on Findings + tool results, not raw artifacts.

## 2. Skills — What They Own

A Skill owns *deterministic analysis of one artifact type (or one cross-artifact computation)*. Concretely:

- Parsing the artifact format (hprof, JFR, thread dump text, GC log lines, flamegraph collapsed format).
- Executing the analysis algorithms (dominator tree, leak suspects, deadlock detection, pause distribution).
- Emitting normalized Findings.
- Streaming partial results for long-running analyses.
- Declaring resource requirements via a Skill manifest (CPU class, memory class, expected duration).

A Skill never calls another Skill directly; cross-Skill orchestration is the Agent/Orchestrator's job. A Skill never calls an MCP tool. A Skill never calls an LLM.

## 3. MCP — What it Owns

MCP tools own *typed, authorized, audited I/O to external systems*. Concretely:

- S3 read: list/head/stream-read artifacts with tenant-scoped credentials.
- Kubernetes read: pods, deployments, events, logs (read-only by default).
- Kubernetes mutate (Phase 2+): on-demand artifact capture via sidecar. `mutates_production=true`.
- Prometheus query (instant + range).
- Grafana panel resolution & snapshot URL.
- Slack post + threaded reply + button-response handling.
- Jira create/update/transition (Phase 2+).
- Profiler execution via sidecar (Phase 3+). `mutates_production=true`.

Each MCP tool declares its inputs, outputs, authorization policy, rate limit, and `mutates_production` flag.

## 4. What the Agent Must Never Do

This list is the practical expression of the "findings-only" invariant. The Agent must never:

- Receive raw artifact bytes (hprof, JFR, thread dump text) in its prompt context.
- Implement analysis algorithms in its reasoning (e.g., "compute the dominator tree by reasoning").
- Cite evidence that does not exist in the Findings set it received.
- Invoke any MCP tool with `mutates_production=true` without an approval token.
- Execute code locally in its reasoning loop (no agent-side code interpreter for analysis).
- Persist Findings or modify the findings store directly — that is the orchestrator/Skill path.
- Bypass tenant scoping when calling MCP tools.

These prohibitions are enforced in the agent runtime by (a) the tool registry not exposing raw-artifact APIs to the agent, (b) the LLM gateway rejecting prompt context payloads above a fixed byte budget, (c) a post-hoc citation check on every hypothesis (each hypothesis must reference at least one Finding ID), and (d) the MCP boundary refusing `mutates_production=true` calls without an approval token.

## 5. Deterministic vs AI-Driven (Question 4)

The dividing line is *evidence vs interpretation*. **Evidence is deterministic**: parsing artifacts, computing dominator trees, identifying deadlocks, summarizing pause distributions, building flamegraphs. These are Skill responsibilities and must produce identical outputs across runs. **Interpretation is AI-driven**: ranking hypotheses, writing the narrative, choosing which Skills to run for the alert type, deciding when more artifacts are needed, drafting remediation steps. These are Agent responsibilities.

The agent's interpretation is grounded by being forced to cite Findings IDs in its outputs; an unfounded claim is detectable and is rejected by the post-hoc citation check.

## 6. Findings: the Boundary Object

The Finding is the contract between the deterministic and AI-driven halves. Its full schema lives in `06-data-model-apis.md`; in summary, a Finding carries an ID, a kind (e.g., `thread_deadlock`, `heap_dominator_top_retainer`, `gc_pause_anomaly`), a severity, a confidence (set by the Skill, not the agent), a short summary, a structured evidence payload, references to the source artifacts, and tags. Findings are immutable. Agent hypotheses reference Finding IDs. Reports render Findings inline.

Because the Finding is the boundary object, the schema is the platform's most important versioned artifact. Adding new kinds is forward-compatible. Changing existing kind semantics requires a major version bump.

## 7. Decision Table

The following table summarizes which layer owns which responsibility. It is the single most important reference when adding a new capability.

| Responsibility                                  | Layer       | Notes |
|-------------------------------------------------|-------------|-------|
| Parse hprof / JFR / GC log / thread dump        | Skill       | Streaming for hprof; bounded memory |
| Compute dominator tree, leak suspects           | Skill       | Heap-dump worker pool |
| Detect deadlocks / contention clusters          | Skill       | Thread-dump worker pool |
| Build flamegraph from collapsed stack           | Skill       | CPU-light worker |
| Generate Finding objects                        | Skill       | Versioned schema |
| Decide which Skills to run for an alert         | Agent       | Plan step |
| Synthesize RCA narrative                        | Agent       | Constrained to Findings |
| Rank hypotheses                                 | Agent       | Must cite Finding IDs |
| Recommend remediation                           | Agent       | `requires-human-approval` flag if production-touching |
| Read S3 / K8s / Prometheus / Grafana            | MCP tool    | Read-only by default |
| Post to Slack / Jira                            | MCP tool    | Audited |
| Trigger profiler capture / restart / scale      | MCP tool    | `mutates_production=true`, approval token required |
| Persist Findings                                | Orchestrator| Idempotent, per-investigation |
| Render report (MD/HTML/PDF)                     | Report svc  | Templating; pulls Findings + Agent output |
| Authentication of triggers                      | API gateway | OIDC, RBAC |
| Authorization of tool calls                     | MCP boundary| Per-tool policy |
| Workflow checkpointing & retry                  | Orchestrator| n8n steps + app-level `workflow_state` table (MySQL) |
| Multi-tenant isolation                          | Cross-layer | Enforced at gateway + IAM + namespace |

## 8. When You Need a New Capability

Use this rule of thumb. If the new capability is *computing something from an artifact*, it is a new Skill. If it is *talking to an external system*, it is a new MCP tool. If it is *changing how investigations are planned or how findings are synthesized*, it is an Agent change (and probably a prompt + golden-trace test update). Capabilities that span layers should be expressible as a composition of these primitives; if not, you have likely picked the wrong layer boundary and should reconsider.
