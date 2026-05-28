# JDPP — JVM Diagnostics & Profiling Platform — Documentation

This directory holds the product and architecture documentation for JDPP, an enterprise-grade AI-assisted JVM diagnostics platform for SREs and production incident investigators.

## Layout

```
docs/
├── prompts/            # Source prompts that drive doc generation
├── prds/               # Product Requirements Documents
└── architecture/       # Architecture, technology choices, and diagrams
```

## Reading Order

If you are new to the project, read in this order:

1. **`prds/00-product-overview.md`** — what we are building and why.
2. **`prds/01-functional-requirements.md`** — feature set.
3. **`prds/02-non-functional-requirements.md`** — performance, scale, security, ops targets.
4. **`prds/03-user-personas-stories.md`** — who uses it and how.
5. **`prds/04-mvp-scope.md`** — the 12-week MVP plan.
6. **`prds/05-enterprise-roadmap.md`** — Phase 2 → Phase 5 evolution.
7. **`architecture/00-architecture-overview.md`** — the layered recommendation.
8. **`architecture/01-hybrid-architecture.md`** — why hybrid (Agent + Skills + MCP).
9. **`architecture/02-component-responsibilities.md`** — who owns what.
10. **`architecture/03-workflow-orchestration.md`** — n8n-based orchestration with app-level durability.
11. **`architecture/04-repository-structure.md`** — monorepo layout.
12. **`architecture/05-technology-stack.md`** — stack choices + rationale.
13. **`architecture/06-data-model-apis.md`** — Findings schema, Skill/MCP contracts, APIs.
14. **`architecture/07-deployment-topology.md`** — Kubernetes topology, scaling, heap-dump pool.
15. **`architecture/08-observability-security.md`** — metrics, tracing, audit, tenancy, DLP.
16. **`architecture/09-failure-modes-anti-patterns.md`** — failure modes + anti-patterns to avoid.
17. **`architecture/diagrams/`** — Mermaid + draw.io diagrams.

## Source of Truth

The prompts under `prompts/` are the source of truth for the *requirements input* into this documentation set. The PRDs and architecture documents are the source of truth for *what we are building*. Any future change to scope should flow: prompt → PRD update → architecture update → code.
