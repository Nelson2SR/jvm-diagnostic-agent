# Architecture 04 — Repository Structure

This document answers questions 11 and 12 of the project requirement: how to structure repositories, and whether to start as a monorepo or multi-repo.

## 1. Recommendation: Monorepo at MVP, Path to Selective Splits

Start with a **single monorepo**. Move to a small number of polyrepos only when sustained team scale + independent release cadence demand it (typically Phase 3, when on-prem customer deployments or strict supply-chain isolation force a split).

The reasoning. At MVP the most important property is *contract coherence*: the Finding schema, the Skill contract, the MCP tool contract must evolve as one unit. A monorepo makes cross-cutting refactors atomic and keeps generated code (protobuf stubs, OpenAPI clients) in lockstep with their definitions. The team is one team; toolchain duplication across repos would slow it down. CI per-component build paths in a monorepo (with Bazel/Nx-style affected-target detection) gives us most of the speed benefits of polyrepos without the coordination cost.

We will revisit at Phase 3. By then, the contracts are stable, ownership is more partitioned, and some Skills may be open-sourced; that is the natural moment to extract.

## 2. Top-Level Layout

```
jdpp/
├── README.md
├── CODEOWNERS
├── go.work                       # multi-module Go workspace
├── pyproject.toml                # uv/poetry root for Python tooling (Skills/tests)
├── package.json                  # pnpm workspace root for UI + JS-based tools
├── BUILD.bazel | nx.json         # one build system (pick one; we recommend Bazel)
│
├── docs/                         # this directory; PRDs, architecture, diagrams
│
├── proto/                        # canonical protobuf schemas
│   ├── findings/v1/
│   ├── skill/v1/
│   ├── mcp/v1/
│   └── orchestrator/v1/
│
├── schemas/                      # JSON schemas for things that aren't gRPC
│   ├── finding.schema.json
│   ├── report.schema.json
│   └── mcp-tool.schema.json
│
├── apps/                         # deployable services
│   ├── api-gateway/              # HTTP/gRPC entrypoint; OIDC; RBAC
│   ├── orchestrator/             # n8n workflow definitions + workflow_state resumer
│   ├── agent-runtime/            # agent harness (loop + structured output parsing); MCP tool dispatch; LLM gateway client
│   ├── report-renderer/          # MD/HTML/PDF render service
│   ├── findings-store-svc/       # write/read API in front of MySQL + OpenSearch
│   └── webui/                    # React app for investigators / admins
│
├── skills/                       # one folder per Skill, each independently deployable
│   ├── thread-dump/              # Go or Java
│   ├── heap-dump/                # Java (uses Eclipse MAT libs via API or hprof libs)
│   ├── jfr/                      # Java
│   ├── gc-log/                   # Go or Java
│   ├── flamegraph/               # Go
│   └── _template/                # scaffolding for new Skills
│
├── mcp-tools/                    # one folder per MCP tool server
│   ├── s3/
│   ├── kubernetes/
│   ├── prometheus/
│   ├── grafana/
│   ├── slack/
│   ├── jira/
│   ├── profiler/
│   └── _template/
│
├── libs/                         # shared libraries (per language)
│   ├── go/
│   │   ├── findings/             # generated + helpers
│   │   ├── mcp/                  # generated + helpers
│   │   ├── telemetry/            # otel wrappers
│   │   └── tenant/               # tenant context propagation
│   ├── java/                     # same shape, JVM-side
│   └── python/                   # same shape, Python-side (for ML/notebooks)
│
├── deploy/                       # deployment manifests
│   ├── helm/
│   │   ├── jdpp-control-plane/
│   │   ├── jdpp-worker-pool-cpu-light/
│   │   ├── jdpp-worker-pool-memory-heavy/
│   │   └── jdpp-mcp-tools/
│   ├── argocd/
│   └── kustomize/
│
├── ops/                          # runbooks, dashboards-as-code, alert rules
│   ├── runbooks/
│   ├── grafana/                  # JSON dashboards
│   └── prometheus/               # alert rules
│
├── fixtures/                     # canonical artifact fixtures for tests
│   ├── thread-dumps/
│   ├── heap-dumps/               # LFS-tracked; checksummed
│   ├── jfr/
│   ├── gc-logs/
│   └── flamegraphs/
│
├── tests/                        # cross-component tests
│   ├── e2e/                      # end-to-end scenarios
│   ├── agent-golden/             # golden-trace tests for prompt regressions
│   └── load/                     # k6 / vegeta scripts
│
└── tools/                        # repo tooling (codegen, lint, release)
```

## 3. Why This Shape

**`proto/` is the source of truth.** Generated Go/Java/Python stubs land in `libs/<lang>/`. A change to `proto/` ripples atomically; CI fails fast if a Skill or app falls behind.

**Skills and MCP tools each have their own folder, deployable independently.** Each ships its own Dockerfile, Helm values, and resource manifest. Adding a Skill is `cp -r skills/_template skills/new-thing` plus implementation; nothing in the agent or orchestrator changes.

**`libs/` is per-language and thin.** It exists for generated code + small helpers (telemetry, tenant propagation, structured errors). It is intentionally *not* a junk drawer.

**`fixtures/` is checked-in (with Git LFS for large heap dumps).** Determinism testing requires shared fixtures. LFS keeps the working repo lean.

**`deploy/` separates Helm charts by deployment unit.** Control plane components ship together; worker pools ship independently per resource class; MCP tools ship as a meta-chart that selects which tools are enabled per tenant.

**`docs/` is part of the repo.** PRDs, architecture, and diagrams version with the code.

## 4. Build & CI

We recommend **Bazel** as the single build system. Reasoning: heterogeneous languages (Go, Java, Python, TypeScript), strong incremental builds across the polyglot tree, first-class hermetic toolchains, and remote cache + remote build execution at scale. The alternative is per-language native toolchains (Go workspace, Maven/Gradle, pnpm, uv) glued by a top-level Make/Just; this is faster to bootstrap but bites at scale.

CI runs (a) affected-target builds for the changeset, (b) unit tests including Skill determinism tests against fixtures, (c) Agent golden-trace tests when prompts or the agent runtime changes, (d) generated-code drift checks against `proto/`, (e) container image builds and SBOM emission for changed services, (f) Helm chart lint + template diff, (g) integration tests on a kind/k3d cluster, (h) e2e on a hosted dev cluster for main-branch merges.

## 5. Versioning & Release

The repo follows trunk-based development. Each deployable (app / skill / mcp-tool) carries its own semver tag; the monorepo's release tooling derives the right tag from the change scope. Skill versions are exposed at runtime via the Skill manifest endpoint; the orchestrator records the version it used in every workflow.

Proto/schema changes follow buf-style breaking-change detection. Breaking changes require a major bump and a migration plan.

## 6. Ownership

`CODEOWNERS` declares per-folder owners. Skills are typically owned by a Skill Working Group (rotating); MCP tools by the platform team; agent runtime by an AI-platform team; the API gateway and orchestrator by the platform team. Cross-cutting changes (e.g., to `proto/`) require approvals from at least two owner groups.

## 7. Path to Extraction (Post-MVP)

If/when we extract, the most likely first split is the Skill workers as their own repo (or set of repos), because (a) some Skills may be open-sourced, (b) Skill teams may grow independently, (c) the Skill contract is the most stable boundary in the system. The second-most-likely split is the agent runtime when it begins to support non-JVM artifact families (Phase 5). The API gateway, orchestrator, and findings store are infrastructural and stay together.

## 8. Anti-Patterns Avoided

We avoid a `common/` folder that becomes a junk drawer (we prefer many small per-purpose libs). We avoid putting Helm charts inside each app folder (they live under `deploy/` so platform engineers have one place to operate). We avoid mixing build systems (Bazel-or-bust; if Bazel fails for a corner of the tree, that corner is the problem, not Bazel). We avoid magical mono-build scripts that hide failure modes.
