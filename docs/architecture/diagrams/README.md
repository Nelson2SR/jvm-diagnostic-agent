# Architecture Diagrams

This directory contains the canonical diagrams for JDPP. Each diagram exists in both Mermaid (`.mmd`) and draw.io (`.drawio` / `.drawio.xml`) form where practical; the Mermaid version is the one embedded in Markdown docs and rendered in pull requests, while the draw.io version is the source used for printed architecture reviews.

## Index

| File                                       | Purpose                                                          |
|--------------------------------------------|------------------------------------------------------------------|
| `high-level-architecture.mmd`              | Layered system overview: triggers, control plane, agent, skills, MCP, storage. |
| `high-level-architecture.drawio`           | Same overview, draw.io canvas, suitable for design reviews.      |
| `agent-workflow.mmd`                       | Agent's plan → dispatch → synthesize loop with findings-only invariant. |
| `skill-execution.mmd`                      | Skill worker lifecycle, gRPC RPCs, streaming Findings.           |
| `mcp-integration-flow.mmd`                 | MCP tool authorization, audit, and approval flow.                |
| `incident-investigation-sequence.mmd`      | End-to-end sequence diagram: alert → report delivery.            |
| `k8s-deployment-topology.mmd`              | Namespaces, node pools, services, and service mesh.              |
| `k8s-deployment-topology.drawio`           | Same topology, draw.io.                                          |
| `async-processing-pipeline.mmd`            | Queue + worker pool fan-out for parallel Skill execution.        |
| `event-driven-architecture.mmd`            | Event flow: triggers → workflows → findings → reports.           |
| `multi-cluster-architecture.mmd`           | Phase 3+ multi-cluster topology with regional worker pools.      |
| `security-boundary.mmd`                    | Trust boundaries, authentication, authorization, egress control. |
| `prof-module-architecture.mmd`             | D-01 — JDPP internal modules (API, INV, SR, AH, MCP, stores).    |
| `prof-state-machine.mmd`                   | D-02 — Investigation state machine with F1..F9 failure transitions. |
| `prof01-capture-sequence.mmd`              | D-03 — W-PROF-01 capture orchestration happy path.               |
| `prof02-thread-analysis.mmd`               | D-04 — W-PROF-02 thread dump skill pipeline (THR-01..05).        |
| `prof03-heap-analysis.mmd`                 | D-05 — W-PROF-03 heap analysis (HEAP + dominator + GC).          |
| `prof04-flamegraph.mmd`                    | D-06 — W-PROF-04 flame graph / JFR / async-profiler analysis.    |
| `prof05-guardrail.mmd`                     | D-07 — PROF-05 guardrail decision tree (budget/cooldown/blast).  |
| `prof06-remediation.mmd`                   | D-08 — W-PROF-06 remediation proposal flow (Q9 comment-only PR). |
| `prof07-archiving.mmd`                     | D-09 — W-PROF-07 SREM-owned artifact archiving + lifecycle.      |
| `inc01-full-investigation.mmd`             | D-10 — W-INC-01 composite incident investigation end-to-end.     |
| `aiops-integration-overview.mmd`           | D-11 — JDPP ↔ AIOps sibling adapters (8 contracts).              |
| `c-srem-exec.mmd`                          | D-12 — C-SREM Op-1 exec_request lifecycle (Q2 SREM-owned).       |
| `c-code-pr-flow.mmd`                       | D-13 — C-CODE frame→source→comment-only PR (Q4 tenant access).   |
| `c-chng-approval.mmd`                      | D-14 — C-CHNG proposal approval + SREM cross-check (Q5 no fast-path). |
| `findings-data-model.mmd`                  | D-15 — Finding envelope + EvidenceRef + payload types.           |

## Rendering Conventions

Mermaid files render natively in GitHub / GitLab / most Markdown renderers when embedded as fenced code blocks:

````
```mermaid
{{contents of .mmd file}}
```
````

draw.io files open in [diagrams.net](https://app.diagrams.net) and most modern editors with the draw.io extension. They are stored as the native `.drawio` XML so they can be diffed in PRs (with the caveat that draw.io diffs are noisy — prefer Mermaid for routine doc updates).

## Authoring Notes

When adding a new diagram, please (a) add the Mermaid version first and ensure it renders, (b) update this README's index, (c) add the draw.io version only if it materially adds value (e.g., for a printed enterprise review). Diagrams are documentation, not tests; aim for clarity over completeness — a clean diagram showing the right five components beats a busy one showing all twenty.
