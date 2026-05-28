# Architecture 03 — Workflow Orchestration

This document answers questions 5 and 6 of the project requirement (how workflows are orchestrated; whether Skills are libraries, microservices, or workers), and explains the orchestrator's role in delivering deterministic, idempotent investigations.

## 1. Workflow Engine Choice

The orchestrator is **n8n**, the company's standardized automation platform. We adopt the existing corporate tooling rather than introducing a second workflow engine. n8n gives us a visual workflow editor, a large library of trigger and integration nodes (Alertmanager webhook, Slack, Jira, HTTP, cron), shared operational tooling with the rest of the company's automations, and a familiar surface for operators.

n8n is **not** a Temporal-class durable workflow engine. Its native model is short, integration-style flows with per-execution persistence — not 30-minute heap-dump analyses with mid-flight worker restarts, deterministic replay, or in-flight workflow versioning. We close that gap with application-layer patterns described below (§3, §4, §8). These patterns are a deliberate trade: a few hundred lines of `workflow_state`, heartbeat, and idempotency code that we own — in exchange for staying on the corporate-standard orchestrator and not double-running two workflow engines.

Alternatives we considered: **Temporal** (the ideal technical fit for long-running stateful flows, but violates the corporate "n8n-only" tooling standard); **Argo Workflows** (Kubernetes-native, closer to Temporal than n8n on durability, but still a second orchestrator); **Airflow** (batch-oriented, poor fit for sub-second activities and conversational interleaving); **custom queue-based orchestration** (we'd reimplement most of what Temporal gives us and still not match the corporate standard). n8n + compensating patterns wins on organizational fit.

## 2. Workflow Shape

An investigation is an n8n workflow that orchestrates a sequence of HTTP/queue calls against the platform's worker services. Each step is thin (HTTP node → worker service → JSON response) so the orchestrator stays close to "routing logic" and never owns business state.

The workflow begins with a **TriggerNormalize** step that turns whatever trigger source (Alertmanager webhook, CLI submission, scheduled cron, incident API) into a canonical InvestigationRequest. Next, **AgentPlan** calls the agent runtime over HTTP to produce a Skill execution plan from the trigger metadata + a peek at the artifact prefix (via the S3 MCP tool, list-only). The plan is itself a structured object persisted to the `workflow_state` table (MySQL) so it survives an n8n restart.

The orchestrator then enters a **SkillDispatch** fan-out: each planned Skill execution is submitted as a job onto the appropriate worker pool's queue (NATS subject keyed by pool: `skills.cpu-light`, `skills.memory-heavy`, `skills.jfr`). The n8n node returns immediately with a `job_id` for each dispatch; a **Wait/Poll** loop checks job status (or receives a webhook callback from the worker) and proceeds when all jobs are terminal. Findings stream into the findings store as they are produced — the n8n workflow does not buffer them.

After Skill execution completes, the workflow runs **AgentSynthesize** (HTTP call to the agent runtime) with the collected Finding IDs. The agent may issue **MCPTool** calls during synthesis — these go through the MCP boundary, not n8n, so they don't show up as n8n steps. The agent may also return a **SkillReplan** instruction asking for additional Skills (e.g., after seeing GC findings, request a JFR allocation profile); the n8n workflow checks the replan flag and loops back to SkillDispatch. Replans are bounded in depth via a counter stored in `workflow_state`.

The agent emits a Report draft. **ReportRender** turns the Report object into Markdown/HTML/PDF artifacts (call to the report renderer service). **Delivery** nodes (Slack, Jira, email, UI link) run in parallel using n8n's native integration nodes. Finally, **AuditFinalize** writes the workflow's full audit record into MySQL.

## 3. Determinism Guarantees

n8n nodes are **not** deterministic by construction (unlike Temporal workflow code). We therefore push *all* non-determinism into worker services and keep n8n nodes thin — each node is one HTTP call that forwards a typed payload and returns a typed response. The orchestrator itself does not branch on LLM output, parse free-form text, or compute anything that would differ on replay.

On top of that, we enforce three guarantees:

1. **Skill version pinning.** At AgentPlan time, the agent runtime records the exact Skill version each analyzer will use into `workflow_state`. SkillDispatch nodes pass that version into the worker. Re-running the same investigation with the same artifact set produces the same Findings months later, even after Skill upgrades.
2. **Findings determinism.** Each Skill produces a stable Finding ID derived from `hash(skill_version, artifact_content_hash, finding_kind, evidence_key)`. Re-running a Skill produces the same Finding IDs. The findings store treats Finding writes as idempotent upserts by ID.
3. **Step idempotency.** Every n8n HTTP step carries an `Idempotency-Key` header derived from `(investigation_id, step_name, attempt)`. Worker services dedupe by that key against the `workflow_state` table; a retried step that already succeeded returns the prior result without re-executing side effects.

The agent's outputs (the narrative, the hypothesis ranking) are inherently non-deterministic per LLM call. We accept this and record the full LLM call metadata (model version, temperature, seed where supported, token counts, retrieved findings) so an agent decision can be audited and, where the model supports seed-based reproducibility, replayed.

## 4. Idempotency and Retry

Every step is idempotent. Skill jobs are idempotent because their output is deterministic given the input (§3). MCP-tool calls are idempotent at the tool layer — read tools are naturally so; mutating tools include a per-call idempotency token that the underlying API uses to deduplicate. Findings persistence is idempotent by Finding ID. Slack/Jira delivery uses an idempotency key on `(investigation_id, delivery_type)`.

Retry policies are step-specific and configured on each n8n HTTP node:

- **Skill dispatch**: retry on infrastructure errors (worker crash, queue timeout) but not on Skill-level errors (corrupt artifact, unsupported format) — those produce a structured Finding and the workflow proceeds normally.
- **Agent calls**: retry on 5xx and timeout, with exponential backoff. The LLM gateway handles provider-level retries below this.
- **MCP tool calls**: retry policies respect provider rate limits via the MCP boundary; n8n sees a clean error code.
- **Delivery nodes**: retry with idempotency key; on terminal failure, escalate to a fallback delivery channel.

Because n8n itself can crash mid-workflow, we additionally checkpoint after every state-mutating step into `workflow_state`. On n8n restart, an external **workflow resumer** sweeper service inspects MySQL for workflows whose last checkpoint is older than a threshold and re-triggers the n8n workflow from the resume point. This is the application-layer equivalent of Temporal's durable history.

## 5. Skill Deployment Model — Libraries, Microservices, or Workers?

Skills are **workers** — long-running processes that pull jobs from a **NATS JetStream subject** (one subject per pool). Since n8n is not a Temporal-class workflow engine, the queueing layer for Skill dispatch is provided by NATS JetStream rather than by the orchestrator itself. Each Skill process subscribes to its pool's subject, processes one job at a time (or N depending on the pool), and writes Findings + job status to the findings store / `workflow_state`. Skills additionally expose a gRPC interface for direct invocation (testing, replay, out-of-band runs).

We rejected "Skills as libraries" because (a) Skills have heterogeneous resource needs (the heap-dump Skill needs 64 GB worker pods; the thread-dump Skill needs 1 GB pods); a library model can't independently scale them. (b) Skills evolve independently and we want to deploy one without redeploying the agent runtime. (c) Crashes in one Skill must not crash the agent.

We rejected "Skills as request/response microservices" (HTTP-fronted) because (a) Skills often run for minutes (hprof analysis); request/response doesn't fit n8n nodes well either. (b) The queue model gives us native backpressure, retry, and observability for long-running jobs that we'd otherwise build in front of HTTP services. (c) The worker model gives us simple horizontal scaling: add pods to the pool.

The worker model also makes the Skill's resource class explicit: each Skill ships with a Helm-friendly deployment manifest declaring its CPU, memory, node selectors (for high-memory nodes), and HPA inputs (queue depth via NATS consumer pending count).

## 6. Worker Pools

Skills are partitioned into pools by resource class:

- **cpu-light**: thread-dump, GC log, flamegraph. Small pods, high replica count, scales by queue depth.
- **memory-heavy**: heap-dump. Large pods (32–96 GB), high-memory node selectors, scales conservatively (warm-pool to avoid cold starts).
- **jfr**: JFR analyzer. Medium pods. Often I/O bound on large JFR files; bandwidth matters more than CPU.

Each pool has its own NATS JetStream subject and its own HPA. The heap-dump pool additionally has a per-tenant concurrency quota (enforced at job submission time by the findings-store-svc against a `tenant_concurrency` table) to prevent any one tenant from monopolizing it.

## 7. Backpressure and Quotas

Each tenant has two key quotas: max concurrent non-heap investigations and max concurrent heap-dump investigations. Quota is enforced at workflow start: AgentPlan won't dispatch a heap-dump Skill if the tenant is at its heap-dump quota; instead it enqueues the workflow in a tenant-scoped wait state with a documented max-wait. After max-wait, the workflow degrades to a sampled-analysis path (smaller per-Skill output, faster turnaround, marked as `sampled=true` in the Report) or rejects with a structured error suggesting a retry window.

Cluster-wide budgets cap total concurrent heavy work to protect node capacity. The control plane exposes both quotas and budgets on its dashboards.

## 8. Long-Running Activities

Heap-dump analysis can take 30+ minutes — far longer than n8n is designed to run a single node. We handle long jobs via the **fire-and-poll** pattern:

1. The n8n SkillDispatch node submits the job to the worker pool's NATS subject and returns immediately with the `job_id`.
2. The worker picks the job up, begins processing, and writes a heartbeat row to `workflow_state.skill_heartbeats` every 30 seconds with progress (e.g., "parsed 8 GB of 32 GB") and a resume offset.
3. An n8n **Wait** node sleeps; a polling node checks job status (via the findings-store-svc) on a configured interval. Alternatively, the worker calls back into n8n via a webhook on terminal status (preferred — lower latency, less load).
4. On worker crash, the job re-enters the queue (NATS JetStream redelivery). Another worker picks it up and uses the last heartbeat row to skip already-parsed segments (where the Skill supports resumption — heap-dump's segmented parser does).

This pattern gives us Temporal-equivalent durability for the work that actually takes time (the Skill side), while keeping the n8n side short-lived and within its design envelope. The trade-off is that the durability code lives in our worker + findings-store-svc, not in the orchestrator — we own and test it, but it's a few hundred lines, not a framework.

For very long-running parents (cron digests, large fan-outs), we split a single n8n workflow into a parent + per-child workflows linked by `parent_investigation_id`, so a restart of the parent doesn't lose child progress.

## 9. Conversational Follow-Up

Conversational follow-up (an investigator asking the agent a question after the report is delivered) is *not* a re-run of the original workflow. It is a new short workflow that links to the original, loads the original's Findings, runs an Agent activity with the question + Findings + optional new MCP tool calls, and posts the response. Each follow-up is itself recorded in the audit log.

## 10. Scheduled Workflows

Scheduled health analyses (FR-5.3) run as an n8n **Schedule Trigger** workflow per tenant. The cron workflow enumerates target services (from the tenant config in MySQL), fans out child investigations (each child is a fresh n8n workflow execution linked back by `parent_investigation_id`), collects results, and produces a digest. The digest itself is a Report; the cron parent workflow only orchestrates.

## 11. Workflow Versioning

Workflows evolve. n8n has built-in workflow versioning at the editor level (snapshots of each saved version), but unlike Temporal it does not natively pin a *running execution* to an *exact code version*. We compensate by:

1. **Embedding the workflow version in the input envelope.** Every InvestigationRequest carries the n8n workflow version ID, the agent prompt version, and the pinned Skill versions. Worker services validate these versions on each call; if a worker has been upgraded past the pinned version, it falls back to a versioned handler or rejects the call.
2. **Blue/green workflow deployment.** When workflow logic changes materially, we deploy the new version under a new workflow name (`investigation-v3`) and route new triggers to it; existing in-flight executions on `investigation-v2` continue against the unchanged definition until they drain. Trigger routing is controlled by a feature flag on the API gateway.
3. **Full execution context is reconstructible** from the `workflow_state` row + the embedded versions + the audit log, so a workflow's behavior is auditable without relying on n8n's internal history alone.
