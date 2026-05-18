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
