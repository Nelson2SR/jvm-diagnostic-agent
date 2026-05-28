# Architecture 09 — Failure Modes & Anti-Patterns

This document answers question 10 of the project requirement (major failure modes) and consolidates the anti-patterns called out across the other architecture docs.

## 1. Failure Modes by Layer

### 1.1 Agent Layer

**LLM unavailable or rate-limited.** The agent runtime retries with exponential backoff via the LLM gateway. If the failure persists past the configured budget, the orchestrator marks the agent step `degraded` and continues: Skill outputs persist as Findings, but no synthesized report is emitted. The investigation is replayable later once the LLM is available. Investigators see the raw Findings in the UI in the interim.

**LLM hallucinated evidence.** Mitigated by (a) findings-only context, (b) structured output validation forcing each hypothesis to reference at least one Finding ID, and (c) the report renderer rejecting hypotheses that fail the citation check. Residual risk: the LLM cites a real Finding but mischaracterizes its evidence. Mitigated operationally by golden-trace tests and human review during pilot phases.

**Agent looping / step-runaway.** Hard cap on agent steps per investigation (default 12). Replan depth bounded to 3. Exceeded caps complete the investigation with a partial report flagged `agent_truncated=true`.

**Prompt injection via Finding content.** Mitigated by structural separation in the prompt (system instructions and tool definitions are not interleaved with Finding content) and by treating Finding content as untrusted. Residual risk monitored via prompt-injection regression tests in CI.

### 1.2 Skill Layer

**Corrupt or truncated artifact.** The Skill emits a structured `analysis_unsupported` Finding with the truncation detail. Workflow continues; report flags partial coverage.

**Heap-dump OOM during parsing.** Worker is killed by Kubernetes OOM. The job is redelivered by NATS JetStream, and the dispatcher's auto-upsize policy retries on a larger pod size based on retry attempt. If retries exhaust the size ladder, the workflow downgrades to sampled-analysis mode and produces a partial report.

**Skill worker crash mid-stream.** The job lease times out and NATS JetStream redelivers to another worker; that worker reads the last entry in `workflow_state.skill_heartbeats` to detect the failure and resumes. Skills that support resume (heap-dump) use the recorded resume offset; others retry from scratch.

**Skill produces non-deterministic output.** Deterministic-output tests in CI catch this on fixtures. In production, a hash mismatch on replay raises a `determinism-drift` alert. The platform team treats this as a Sev-2 platform issue; the offending Skill version is pinned out.

**Skill catalog drift.** A new Skill version registers but the orchestrator hasn't seen the manifest update yet → version pinning prevents using the new version on in-flight investigations; new investigations pick up the new version after manifest refresh.

### 1.3 MCP Layer

**Tool upstream outage (Prometheus/Slack/k8s API down).** The orchestrator surfaces a degraded tool to the agent; the agent decides whether to continue without that context. Slack delivery degrades to email or in-UI notification. Slack approval degrades to a documented escalation path.

**Tool credential expired or revoked.** The MCP tool fails its health check and stops accepting calls. The orchestrator skips tool-dependent steps and proceeds. Sam gets a credential-expiry alert.

**Tool rate-limited by upstream.** The MCP tool returns a structured rate-limit error; the orchestrator backs off and retries within the activity's retry policy.

**Approval token leak / replay.** Tokens are one-time-use with a short TTL and bound to the action they authorize. Replay yields a structured error; the audit log records the attempt as a security event.

### 1.4 Persistence & Storage

**MySQL failover.** Findings-store-svc retries through the connection pool; brief unavailability surfaces as transient step retries (n8n + worker idempotency keys make this safe). Persistent unavailability stalls report rendering and admin operations; investigations queue up and resume on recovery from the last `workflow_state` checkpoint.

**OpenSearch indexing lag.** The outbox dispatcher buffers; search results lag persistence by seconds-to-minutes. The UI shows a "search-index lag" indicator if lag exceeds 30s.

**S3 unavailability.** Artifact fetch fails → Skill activity retries; sustained outage stalls the investigation. The orchestrator emits a workflow timer that fails the investigation after a documented max-wait.

**Audit log unavailable.** Operations that require an audit write block. We do not silently proceed without an audit record. This is by design.

### 1.5 Orchestration / Queue

**n8n unavailable.** API gateway returns 503 to new investigation submissions. In-flight investigations pause where they are — Skill workers continue any already-dispatched jobs and write their results into MySQL. On n8n recovery, the workflow_state resumer sweeper re-triggers in-flight investigations from their last checkpoint with no loss.

**MySQL `workflow_state` unavailable.** Treated the same as MySQL failover above; n8n nodes that can't checkpoint fail closed and retry. We do not silently proceed without a checkpoint.

**NATS/Kafka unavailable.** New triggers queue at the gateway with a documented max-wait; over max-wait, the gateway rejects with a retry-after. Skill jobs already accepted by a worker continue to completion (workers don't depend on NATS once they hold the job).

**Queue backlog.** Capacity dashboards reveal it; HPA reacts. If backlog exceeds policy thresholds, the platform sheds load by failing new triggers with retry-after. Heap-dump backlog has its own threshold because cold-start is expensive.

### 1.6 Multi-Tenant Failure Modes

**Tenant exceeding quota.** Quota service rejects with retry-after. We never let one tenant's quota explosion drag down others; bulkhead boundaries are queue-per-tenant for the heap-dump pool.

**Tenant scope violation.** Detected by the gateway/orchestrator/MCP tool boundaries. Treated as a critical security event; raises an alert and rolls back the action.

**Per-tenant LLM cost spike.** The LLM gateway enforces a per-tenant daily token budget. Exceeded → agent steps degrade to a smaller model, then to "findings-only, no narrative" mode. Sam sees the cost-spike alert.

## 2. Anti-Patterns to Avoid

### A1. "Just give the LLM the heap dump."
Tempting at every demo. Always wrong. Heap dumps are too large, too sensitive, and too easy to misinterpret. The findings-only invariant is non-negotiable.

### A2. "Let the agent run any tool it wants."
We've seen agent frameworks expose dozens of tools to the LLM. Our agent's tool list is curated and minimal. New tools require platform-team review and an authorization policy.

### A3. "Skills can call each other for convenience."
This blurs orchestration into the Skill layer, ruins retry semantics, and makes capacity planning hard. The orchestrator owns Skill composition. Always.

### A4. "Store Findings in a single document store for flexibility."
We lose transactional guarantees, audit integrity, and structured search. MySQL-of-record + OpenSearch-of-index is the right pattern.

### A5. "Bake credentials into Skill images."
Skills don't need credentials (they only need S3 access via tenant-scoped workload identity). MCP tools need credentials and get them via short-TTL projection. Never bake.

### A6. "Pin LLM provider deeply in the agent code."
We've already paid for the abstraction. Use the gateway. Resist provider-specific niceties that leak into agent code.

### A7. "Optimize MVP cost-per-analysis below targets."
At MVP, hit functional and quality targets first. Cost optimization without a stable platform is rework.

### A8. "Make the agent produce free-form HTML reports."
The agent produces a structured Report object. The renderer turns it into HTML. Letting the agent emit HTML couples markup decisions to LLM output and destroys consistent styling.

### A9. "Skip determinism tests because the Skill is 'obviously' deterministic."
Skills routinely become non-deterministic via map iteration order, time-stamped IDs, or floating-point. Determinism tests on fixtures are mandatory in CI.

### A10. "Let the user upload artifacts directly to the agent."
Artifacts land in S3 (the customer-controlled boundary). The platform reads from S3. Direct upload paths create egress headaches, doubled storage, and audit gaps.

### A11. "Build a single 'common' library."
Becomes a junk drawer with the wrong fan-in. Prefer many small purpose-built libs.

### A12. "Add a queue between every pair of components."
Queues are not free. Use them at the boundaries that need them (trigger ingress, Skill-pool NATS subjects). Direct gRPC/HTTP for everything else inside the trust boundary.

### A13. "Treat the agent like a customer-facing product."
The agent is internal to the investigation flow. Conversational follow-up is bounded; we are not building a chatbot. The product is the **report**.

## 3. Operational Drills

The platform team runs quarterly drills against the failure modes listed above. Drill set: kill the LLM provider for an hour; OOM a heap-dump worker mid-analysis; fail n8n for 15 minutes (and verify the workflow_state resumer recovers all in-flight investigations); revoke an MCP tool credential; over-quota a tenant. Each drill has a runbook in `ops/runbooks/`. Each drill produces a pass/fail report against documented SLO impact.

## 4. Residual Risks (acknowledged)

The single largest residual risk is large-heap analysis (>32 GB) without sampling. Mitigated by the documented size cap and the Phase 2 sketch-only Skill. The second-largest is LLM-provider lock-in pressure as we lean on provider-specific tool-use features; mitigated by the gateway abstraction and quarterly portability checks. The third is the agent's susceptibility to prompt-injection from attacker-controlled artifact content; mitigated by structural separation and prompt-injection regression tests, but acknowledged as an evolving threat surface.
