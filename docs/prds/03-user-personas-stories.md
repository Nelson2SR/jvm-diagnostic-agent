# PRD 03 — Personas & User Stories

## 1. Personas

### Persona A — Priya, the On-Call SRE

Priya is an SRE for a payments platform. She owns p1 pages 24/7 on rotation and is competent but not specialist in JVM internals. When pages fire at 3 a.m., she needs a working hypothesis fast and is wary of any tool that increases cognitive load. She judges JDPP by how quickly its report appears in her Slack thread and how often the top hypothesis matches the eventual RCA.

### Persona B — Marcus, the JVM Performance Engineer

Marcus runs a small performance team. He cares about precision: deterministic analyzer output, exposed evidence trails, and the ability to drill into raw findings without the LLM "summarizing away" detail. He also wants scheduled health analyses across his fleet and a way to register new known-pattern detectors he discovers.

### Persona C — Lin, the Application Owner / Tech Lead

Lin is the tech lead for one of dozens of JVM services. After an incident, she reads the RCA report, decides whether to take the remediation, and writes the public postmortem. She values clarity, linkable evidence, and the ability to compare this incident against prior incidents on the same service.

### Persona D — Sam, the Platform Engineer (JDPP operator)

Sam runs JDPP itself: onboarding new clusters, wiring tenants, configuring MCP tool credentials, managing capacity. Sam needs platform-level dashboards, capacity planning data, and clean Helm-based deployment.

### Persona E — Dana, the Security & Compliance Reviewer

Dana audits how artifacts are handled, ensures PII does not leak into the LLM, validates audit logs, and signs off on remediation-approval workflows. Dana cares about isolation, retention, and the auditability of every agent decision.

## 2. Top User Stories

### A. Incident response (Priya)

US-A1 — *Auto-attached report at page time.* As an on-call SRE, when Alertmanager pages me for a JVM-related alert, I want a JDPP investigation to fire automatically and post its top-three hypotheses + evidence into the incident Slack thread within five minutes, so that I land into triage with context.

US-A2 — *Drill into a finding.* As Priya, after the initial report, I want to click into a finding (e.g., "deadlock between thread #142 and #207") and see the actual stack traces, monitor IDs, and the artifact source, so that I can validate the hypothesis myself.

US-A3 — *Ask follow-up questions.* As Priya, I want to ask the agent in Slack: "any GC pauses over 5 s in the last 10 minutes?" and get a grounded answer derived from the JFR/GC log analyzers, so that I don't have to switch contexts to a notebook.

US-A4 — *Approve a remediation.* As Priya, when the agent recommends a profiler capture on a live pod, I want a Slack-button approval flow that fires the capture only after a second SRE acks, so that no production-touching action runs unilaterally.

### B. Deep performance analysis (Marcus)

US-B1 — *Run on an artifact bundle.* As a performance engineer, I want to submit an S3 prefix of artifacts via CLI and get back a full report plus a normalized findings payload (JSON), so that I can feed findings into my own tooling.

US-B2 — *Schedule health analysis.* As Marcus, I want to schedule a weekly JFR + GC log analysis across all production services in my org and receive a digest of regressions vs. last week's baseline, so that I catch creeping issues before they page anyone.

US-B3 — *Register a known pattern.* As Marcus, after diagnosing a recurring "Netty event loop blocked by JDBC" issue, I want to register it as a named pattern so that future investigations auto-match it and elevate its hypothesis ranking.

US-B4 — *Compare against baseline.* As Marcus, I want to diff a flamegraph from yesterday's deploy against a 7-day baseline and see methods whose share grew >2x, so that I can identify regression hotspots.

### C. Post-incident review (Lin)

US-C1 — *Get a clean RCA report.* As an application owner, I want a publishable Markdown/PDF RCA with executive summary, technical narrative, evidence links, and remediation list, so that I can attach it to my postmortem without rewriting it.

US-C2 — *See prior incidents on my service.* As Lin, I want to see all prior JDPP reports on my service in the last 12 months with their top finding kinds, so that I can spot recurring patterns.

US-C3 — *Track remediation acceptance.* As Lin, I want each recommended remediation to have a status (accepted/rejected/implemented) and an owner, so that follow-through is visible.

### D. Operating the platform (Sam)

US-D1 — *Onboard a new cluster.* As a platform engineer, I want to onboard a new Kubernetes cluster with a single Helm release + a tenant configuration entry, so that workers in that cluster can pick up investigations.

US-D2 — *Watch capacity.* As Sam, I want dashboards showing queue depth, worker utilization, and heap-dump-worker memory headroom per region, so that I can scale capacity proactively.

US-D3 — *Manage tenant quotas.* As Sam, I want to set per-tenant concurrency and large-heap quotas to prevent any one tenant from monopolizing the heap-dump worker pool.

US-D4 — *Rotate MCP credentials.* As Sam, I want to rotate the credentials for an MCP tool (e.g., the S3 reader role) without restarting investigations in flight.

### E. Security & compliance (Dana)

US-E1 — *Audit an investigation.* As a compliance reviewer, I want to retrieve the full audit trail of any investigation: trigger, planning decisions, every tool call, every LLM round-trip metadata (sizes, model, no payloads if disallowed), approvals, deliveries.

US-E2 — *Prove artifacts never left the tenant boundary.* As Dana, I want a per-investigation attestation that raw artifact bytes were processed only inside the tenant's worker pool and were never sent to the LLM.

US-E3 — *Validate DLP redaction.* As Dana, I want a sample of findings to be tested daily against a DLP rule set and a non-zero-failure report to page the platform team.

US-E4 — *Trigger tenant erasure.* As Dana, on a verified erasure request, I want to delete all findings, reports, and audit derivatives for a tenant within 30 days and receive a deletion attestation.

## 3. Anti-Stories (explicit non-goals)

We do not want SREs to "chat with their heap dump" as an open conversation. The investigator must hit deterministic analyzers; the agent only orchestrates. We do not want the agent to take remediation actions without explicit human approval. We do not want raw artifact bytes flowing into LLM context. We do not want the platform to behave as a general APM dashboard — its job ends at producing a great forensic report.

## 4. Story → Requirement Traceability (excerpt)

US-A1 maps to FR-5.1, FR-3.x, FR-7.x; US-A4 to FR-4.7 + NFR-5.7; US-B2 to FR-5.3 + FR-6.x; US-B3 to FR-6.3; US-C2 to FR-6.2; US-D3 to NFR-2.2 + NFR-5.4; US-E2 to NFR-5.1 + NFR-5.2; US-E4 to NFR-6.3.
