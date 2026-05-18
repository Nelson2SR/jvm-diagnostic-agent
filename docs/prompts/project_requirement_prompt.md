You are a Principal SRE Architect and AI Systems Architect.

I am designing an enterprise-grade JVM diagnostics and profiling platform for SRE and production incident investigation.

I need your help to evaluate and design the architecture.

# Context

The platform should analyze JVM diagnostic artifacts stored in S3, including:

- Thread dumps
- Heap dumps (.hprof)
- JFR recordings
- GC logs
- Flamegraphs
- async-profiler outputs

The goal is to help SRE teams automatically identify:

- CPU bottlenecks
- Deadlocks
- Thread contention
- Memory leaks
- Excessive GC
- Safepoint stalls
- High allocation rates
- Lock contention
- Performance regressions
- Deployment-related anomalies

The platform may be triggered by:

- Prometheus/Grafana alerts
- Manual investigation
- Scheduled health analysis
- Incident workflows

# What I Need Help With

I want you to evaluate whether this system should be designed as:

1. AI Agent
2. Skills-based architecture
3. MCP server/tools
4. Hybrid architecture

Please deeply analyze:

- architectural tradeoffs
- scalability
- maintainability
- operational complexity
- determinism vs agentic reasoning
- cost efficiency
- observability
- security
- extensibility
- future-proofing

# Current Thinking

My current idea is:

- Agent layer:
  - orchestration
  - incident workflows
  - reasoning
  - RCA summarization
  - remediation recommendations

- Skills layer:
  - deterministic JVM analyzers
  - thread dump parsing
  - heap dump analysis
  - flamegraph generation
  - JFR analysis
  - GC analysis

- MCP layer:
  - integrations/tools
  - S3 access
  - Kubernetes APIs
  - Prometheus
  - Grafana
  - Slack/Jira
  - profiler execution

# Diagram Requirements

IMPORTANT:

For every architecture, workflow, sequence flow, deployment topology, or service interaction explanation:

1. Generate diagrams using:
   - next-draw-io-ai

2. Output diagrams in a format that can be:
   - embedded directly into Markdown files
   - rendered in documentation repositories
   - stored under `/docs/diagrams`

3. Include:
   - draw.io compatible XML or markdown-compatible diagram blocks
   - Mermaid diagrams where appropriate
   - architecture diagrams
   - workflow diagrams
   - sequence diagrams
   - deployment diagrams
   - event-flow diagrams
   - service interaction diagrams

4. Ensure all diagrams are:
   - production-grade
   - cleanly layered
   - enterprise readable
   - suitable for architecture review documents

5. Organize diagrams into sections such as:
   - High-Level Architecture
   - Agent Workflow
   - Skill Execution Pipeline
   - MCP Integration Flow
   - Incident Investigation Workflow
   - Kubernetes Deployment Topology
   - Async Processing Pipeline
   - Event-Driven Architecture
   - Multi-Cluster Architecture
   - Security Boundary Diagram

6. Include suggested filenames such as:
   - docs/diagrams/high-level-architecture.drawio
   - docs/diagrams/incident-workflow.drawio
   - docs/diagrams/skill-execution.mmd

7. When possible:
   - provide both Mermaid and draw.io representations
   - ensure markdown rendering compatibility

# Questions

Please answer in detail:

1. Is hybrid architecture the correct design?
2. What responsibilities belong to:
   - Agent
   - Skill
   - MCP
3. What should NEVER be handled by the agent?
4. What should be deterministic vs AI-driven?
5. How should workflows be orchestrated?
6. Should skills be libraries, microservices, or workers?
7. How should heap dump analysis scale operationally?
8. How should findings/results be normalized?
9. What would a production-grade architecture look like?
10. What are the major failure modes?
11. How would you structure repositories/projects?
12. Should this start as monorepo or multi-repo?
13. What technology stack would you recommend?
14. What would an MVP roadmap look like?
15. What would an enterprise-scale version look like?

# Additional Requirements

Please provide:

- recommended architecture diagrams
- repository structure
- service boundaries
- workflow examples
- API design ideas
- data model suggestions
- queue/event design
- scaling recommendations
- observability recommendations
- security considerations
- tenancy/isolation considerations
- cost optimization ideas

# Constraints

- Enterprise production environment
- Kubernetes-based deployment
- Multi-cluster support
- S3-compatible storage
- Need deterministic and repeatable analysis
- AI should assist investigation, not hallucinate root causes
- Heap dumps can be extremely large
- Some analyses may run asynchronously
- Need future extensibility

# Deliverables

Please provide:

1. Architecture recommendation
2. Detailed rationale
3. Tradeoff analysis
4. Suggested repository structure
5. Suggested service decomposition
6. Suggested workflow architecture
7. Suggested technology stack
8. MVP implementation plan
9. Enterprise evolution plan
10. Anti-patterns to avoid
11. Markdown-compatible architecture diagrams
12. next-draw-io-ai compatible outputs
13. Mermaid workflow diagrams
14. Deployment topology diagrams
15. Sequence diagrams for incident investigation

Please answer as if reviewing a real enterprise SRE platform design proposal.
