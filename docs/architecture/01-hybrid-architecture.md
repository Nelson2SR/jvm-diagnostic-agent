# Architecture 01 — Hybrid Architecture (Agent + Skills + MCP)

This document answers question 1 of the project requirement: *is hybrid the correct design?* — and walks the three layers in depth, including the tradeoffs that pushed each responsibility into its layer.

## 1. The Three Layers, Restated

### 1.1 The Agent layer

The agent is the *planner, synthesizer, and narrator*. Given an incident trigger, it (a) selects which Skills to run and in what order, (b) decides whether to ask MCP tools for additional context (deployment metadata, recent alerts, dashboard panels), (c) ranks hypotheses against the collected findings, (d) writes the human-readable RCA report, and (e) responds to follow-up questions.

The agent is **AI-driven** because the work is judgmental: what to run, what to ignore, what story the findings tell, what to recommend. It is **constrained** because allowing it to reason over raw artifacts would make it slow, expensive, and prone to hallucination. Its reasoning surface is the Findings schema and the metadata that the MCP tools return.

### 1.2 The Skills layer

A Skill is a versioned, deterministic worker that consumes an artifact reference and emits Findings. Each Skill is a pure function of `(artifact_ref, config, skill_version) → findings[]`. Skills do not call LLMs. Skills do not call MCP tools. Skills may stream from S3 but do not write anywhere except their own structured output and per-run logs/metrics.

This separation is the most important architectural decision. It makes analysis **deterministic** (same artifact + same skill version = same findings), **reproducible** (we can re-run the same analysis years later), **testable** (a Skill is a unit-testable pure function), and **scalable** (Skills horizontally scale on dedicated worker pools sized for their resource profile).

### 1.3 The MCP layer

MCP tools are the platform's *I/O boundary*. Anything that touches an external system — S3, Kubernetes, Prometheus, Grafana, Slack, Jira, the in-cluster profiler sidecar — lives behind an MCP tool. Each tool has an explicit schema, an authorization policy, a rate limit, and is fully audited.

MCP exists *as a layer* because (a) the agent must call tools, and the MCP protocol is a clean way to expose typed callable tools to an LLM runtime; (b) authorization, audit, and rate-limiting belong at the tool boundary, not inside the agent's reasoning loop; (c) tool implementations are language-agnostic and independently deployable.

## 2. The Key Invariant: the Agent Sees Findings, Not Bytes

The single most important rule is that the agent's reasoning context never contains raw artifact bytes. The agent sees `Finding` objects, MCP tool results, and prior agent outputs. It does not see hprof bytes, JFR event streams, or thread dump text.

This invariant is what makes hybrid work. It bounds cost (no megabyte payloads in prompts), it eliminates a class of hallucinations ("the heap dump shows X" — but the agent never read the heap dump bytes), and it makes the agent's outputs auditable against the findings they cite.

The invariant is enforced in the agent runtime: the LLM is given a strict tool API where artifact retrieval returns *findings*, never raw bytes. There is no escape hatch in the agent's tool list to fetch raw artifact content.

## 3. Why Not Each Alternative?

### 3.1 "Just use an Agent"
A pure agentic design would have the LLM call S3, parse the hprof itself or via code-interpreter, and reason directly. This fails because heap dumps in production are 4–32 GB; no LLM context window or code-interpreter sandbox handles this efficiently. It fails on determinism: identical artifacts produce drifting hypotheses across runs. It fails on cost: artifact bytes dominate the token budget. And it fails on safety: there is no clean place to enforce authorization on side-effectful tool calls.

### 3.2 "Just use Skills"
A library of deterministic analyzers, no agent: this is what tools like Eclipse MAT and JMC already give us. It does not solve the platform problem, which is orchestration across multiple analyzers, synthesis into a narrative, and adaptation to the specific alert at hand. Skills are necessary but not sufficient.

### 3.3 "Just use MCP"
Exposing every analyzer + integration as an MCP tool and letting the LLM call them in a loop collapses the Skill abstraction. It pushes analyzer determinism into the LLM's tool-use loop where retries, partial results, and long-running jobs become messy. It also blurs the authorization boundary: a Skill running a heap dump analyzer is a pure compute job (no external authorization needed), while an MCP tool that restarts a pod is a privileged side effect. Treating them as the same thing is wrong.

### 3.4 Hybrid wins
The hybrid model assigns each responsibility to the layer best suited to it, with stable contracts in between. The agent gets to plan and write narratives. The Skills get to be fast, deterministic, and scalable. The MCP tools get to be secured at the boundary they cross.

## 4. The Contracts that Make Hybrid Work

The hybrid design depends on three contracts being stable and well-defined.

**Finding schema** — what Skills produce and the Agent consumes. Documented in `06-data-model-apis.md`. Versioned (`finding_schema_version`), forward-compatible.

**Skill contract** — `Execute(artifact_ref, config) -> Stream<Finding>` via gRPC. Skills declare their `kind` (analyzer type), `supported_artifact_types`, resource class (`cpu-light`, `memory-heavy`), and timeout characteristics in a skill manifest.

**MCP tool contract** — each MCP tool exposes a JSON schema for its inputs/outputs plus an authorization policy. Tools declare their `mutates_production` flag; tools with this flag set require an approval token in the call.

## 5. How a Single Investigation Flows Across Layers

A trigger lands at the API gateway, which authenticates and authorizes it. The orchestrator (n8n) starts a workflow whose state is checkpointed at each step into the `workflow_state` table in MySQL. The first step invokes the agent runtime with the trigger context.

The agent plans: it lists the artifacts in the S3 prefix (via the `s3` MCP tool), classifies them, and produces a Skill execution plan. The orchestrator dispatches Skill activities — one per analyzer — onto the appropriate worker pool. Skill workers stream artifacts from S3, run their deterministic analysis, and emit Findings into the findings store + return them to the orchestrator.

The agent is invoked a second time with the collected Findings as context. It optionally calls MCP tools for non-artifact context (recent deploys, Prometheus dashboards, Kubernetes events). It ranks hypotheses, writes the RCA narrative, and emits a Report object. The orchestrator dispatches the Slack/Jira/email delivery activities. Each step is checkpointed; failures retry deterministically.

This flow is illustrated in `diagrams/incident-investigation-sequence.mmd`.

## 6. What Hybrid Buys Us, in One Paragraph

We get determinism where determinism matters (analysis), judgment where judgment matters (planning and synthesis), and isolated authorization where side effects happen (MCP). We get independent scaling of compute-heavy Skills, cost-bounded agent reasoning, and a clean place to enforce the human-in-the-loop gate on anything that touches production. We also get extensibility: a new analyzer is a new Skill (no agent change), a new integration is a new MCP tool (no agent change), a new artifact type is a new sniffer + Skill (no agent change). The agent only changes when the *reasoning* needs to change.
