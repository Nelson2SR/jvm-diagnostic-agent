# Architecture 00 — Overview & Recommendation

## 1. TL;DR Recommendation

**Yes — a hybrid architecture is the right choice.** The platform should be built as three cleanly separated layers with stable contracts between them:

1. **Agent layer** — orchestration, planning, RCA narrative, hypothesis ranking, conversational follow-up. AI-driven, but constrained to reason only over *findings*, never over raw artifacts.
2. **Skills layer** — deterministic JVM analyzers (thread dump, heap dump, JFR, GC log, flamegraph). Implemented as versioned worker processes with a stable gRPC/protobuf contract. Pure functions of `(artifact_ref, config) → findings[]`.
3. **MCP layer** — integrations (S3, Kubernetes, Prometheus, Grafana, Slack, Jira, profiler execution). Exposed to the agent as tools through MCP servers; each tool is authorized, audited, and rate-limited.

A normalized **Findings schema** is the contract that makes this work: it is what the Skills produce, what the Agent reasons over, and what the persistence and pattern-library layers index.

## 2. Why Hybrid (and not Agent-only / Skills-only / MCP-only)

A pure agent design — handing raw heap dumps and JFR streams to an LLM and asking it to "find the root cause" — fails on three axes simultaneously. It is non-deterministic (the same artifact yields different "root causes" on different runs), it is expensive (raw artifacts blow token budgets), and it is unsafe (the model hallucinates evidence). It also cannot meaningfully process a 32 GB heap dump.

A pure skills-only design (a library of deterministic analyzers, no agent) cannot orchestrate multi-step investigations, cannot synthesize a narrative for humans, and cannot adapt analysis paths to the alert in question. Skills are necessary; they are not sufficient.

A pure MCP-only design (the LLM calls every tool directly with no skill abstraction) collapses the skill/tool distinction and pushes deterministic analysis logic into the LLM's reasoning loop, where it becomes brittle and slow.

The hybrid design separates concerns along the right axis: *what is deterministic stays deterministic*, *what requires planning and judgment is delegated to the agent*, *what touches external systems is gated through MCP tools with explicit authorization*.

## 3. Architectural Principles

The platform is built around five principles. **Determinism by default**: any computation over an artifact runs in a Skill, not the agent. **Findings-only reasoning**: the agent never sees raw artifact bytes; it reads structured Findings. **Tool-mediated side effects**: every external interaction goes through an MCP tool that is authorized, audited, and rate-limited. **Stable contracts, evolvable implementations**: the Skill contract, MCP tool contract, and Findings schema are versioned and backward-compatible; their implementations evolve freely. **Human-in-the-loop for production mutations**: nothing destructive runs without an explicit approval recorded in the audit log.

## 4. Layered Architecture (at a glance)

```
              ┌──────────────────────────────────────────────────┐
              │             Triggers                             │
              │  Alertmanager • CLI • Schedule • Incident API   │
              └────────────────────────┬─────────────────────────┘
                                       │
                            ┌──────────▼─────────┐
                            │   API Gateway      │   OIDC, RBAC, tenant
                            └──────────┬─────────┘
                                       │
                            ┌──────────▼─────────┐
                            │  Orchestrator      │   workflow engine
                            │  (n8n)             │   app-level checkpointing,
                            │                    │   idempotent steps
                            └─┬───────┬────────┬─┘
                              │       │        │
                ┌─────────────▼─┐   ┌─▼──────┐ ┌▼──────────────┐
                │  Agent       │   │ Findings│ │  Report       │
                │  Runtime     │◄──┤ Store   │ │  Renderer     │
                │  (LLM)       │   │(MySQL+OS)│ │  (MD/HTML/PDF)│
                └─┬────────────┘   └─▲──────┘ └───────────────┘
                  │                  │
              ┌───▼─────┐         ┌──┴──────────────┐
              │  MCP    │         │ Skills Workers  │
              │  Tools  │         │  • thread-dump  │
              │  • s3   │         │  • heap-dump    │
              │  • k8s  │         │  • jfr          │
              │  • prom │         │  • gc-log       │
              │  • slack│         │  • flamegraph   │
              │  • jira │         └────────▲────────┘
              │  • prof │                  │
              └─────────┘            ┌─────┴────────┐
                                     │ Queue / Bus  │
                                     │ NATS / Kafka │
                                     └──────────────┘
```

A richer set of diagrams (Mermaid + draw.io) lives in `diagrams/`.

## 5. Document Map

The architecture is documented across the following files. `01-hybrid-architecture.md` makes the case for hybrid and walks the layers in depth. `02-component-responsibilities.md` enumerates what belongs to the Agent vs. Skills vs. MCP, and what should *never* belong to the Agent. `03-workflow-orchestration.md` covers the orchestrator, workflow patterns, and the determinism guarantees. `04-repository-structure.md` proposes the repo layout. `05-technology-stack.md` lists the chosen technologies and their rationales. `06-data-model-apis.md` documents the Findings schema, Skill contract, MCP tool contract, and HTTP API surface. `07-deployment-topology.md` covers Kubernetes topology, multi-cluster, and scaling. `08-observability-security.md` covers metrics, tracing, audit, tenancy, and DLP. `09-failure-modes-anti-patterns.md` enumerates failure modes and the anti-patterns to avoid.
