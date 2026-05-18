# Architecture 03 — Workflow Orchestration

This document answers questions 5 and 6 of the project requirement (how workflows are orchestrated; whether Skills are libraries, microservices, or workers), and explains the orchestrator's role in delivering deterministic, idempotent investigations.

## 1. Workflow Engine Choice

The orchestrator is **Temporal** (open-source workflow engine). Temporal earns its place by offering: (a) durable workflow execution with checkpointing — every step's input, output, and version is persisted, so a failed worker resumes from the last good checkpoint; (b) typed activities with retry policies, timeouts, and per-activity worker pools; (c) workflow versioning that lets us evolve flows without breaking in-flight runs; (d) operational maturity (used at scale at multiple large companies) and a strong observability story.

Alternatives we considered: Argo Workflows (simpler, but weaker for long-running stateful flows with conversational steps), Airflow (batch-oriented, not designed for sub-second activities and conversational interleaving), custom queue-based orchestration (we'd reimplement most of what Temporal gives us). Temporal wins on fit.

## 2. Workflow Shape

An investigation is a single Temporal workflow with the following activity sequence (with parallelism where indicated):

The workflow begins with a **TriggerNormalize** activity that turns whatever trigger source (Alertmanager webhook, CLI submission, scheduled cron, incident API) into a canonical InvestigationRequest. Next, **AgentPlan** invokes the agent runtime to produce a Skill execution plan from the trigger metadata + a peek at the artifact prefix (via the S3 MCP tool, list-only). The plan is itself a structured object recorded in the workflow history.

The orchestrator then enters a **SkillDispatch** parallel block: each planned Skill execution becomes an activity targeted at the appropriate worker pool's task queue. Skill activities run concurrently when independent; the orchestrator collects their Findings into the workflow state and persists them to the findings store.

After Skill execution completes, the workflow runs **AgentSynthesize** with the collected Findings in context. The agent may issue **MCPTool** sub-activities (additional context fetches) — each one is a separate activity for retry and audit clarity. The agent may also issue a **SkillReplan** signal asking for additional Skills (e.g., after seeing GC findings, request a JFR allocation profile). Replans are bounded in depth.

The agent emits a Report draft. **ReportRender** turns the Report object into Markdown/HTML/PDF artifacts. **Delivery** activities (Slack, Jira, email, UI link) run in parallel. Finally, **AuditFinalize** stamps the workflow's full audit record.

## 3. Determinism Guarantees

Temporal's workflow code itself is deterministic by construction; non-determinism is pushed into activities. We enforce two additional guarantees beyond what Temporal natively provides.

First, **Skill version pinning**: at AgentPlan time, the workflow records the exact Skill version each analyzer will use. SkillDispatch activities call those versions. This makes a re-run of the same workflow with the same artifact set produce the same Findings even months later, even after Skill upgrades.

Second, **Findings determinism**: each Skill is required to produce a stable Finding ID derived from `hash(skill_version, artifact_content_hash, finding_kind, evidence_key)`. Re-running a Skill produces the same Finding IDs. The findings store treats Finding writes as idempotent upserts by ID.

The agent's outputs (the narrative, the hypothesis ranking) are inherently non-deterministic per LLM call. We accept this and record the full LLM call metadata (model version, temperature, seed where supported, token counts, retrieved findings) so an agent decision can be audited and, where the model supports seed-based reproducibility, replayed.

## 4. Idempotency and Retry

Every activity is idempotent. Skill activities are idempotent because their output is deterministic given the input. MCP-tool activities are idempotent at the tool layer — read tools are naturally so; mutating tools include a per-call idempotency token that the underlying API uses to deduplicate. Findings persistence is idempotent by Finding ID. Slack/Jira delivery uses an idempotency key on the workflow ID + delivery type.

Retry policies are activity-specific. Skill activities retry on infrastructure errors (worker crash, queue timeout) but not on Skill-level errors (corrupt artifact, unsupported format) — those produce a structured Finding and complete normally. MCP tool retries respect provider rate limits and back off accordingly.

## 5. Skill Deployment Model — Libraries, Microservices, or Workers?

Skills are **workers** — long-running processes that pull tasks from a Temporal task queue. Specifically, each Skill is a process that registers as a Temporal worker for its dedicated task queue and exposes a gRPC interface for direct invocation when the orchestrator chooses to call it that way (e.g., for unit tests, replay tools, or out-of-band invocations).

We rejected "Skills as libraries" because (a) Skills have heterogeneous resource needs (the heap-dump Skill needs 64 GB worker pods; the thread-dump Skill needs 1 GB pods); a library model can't independently scale them. (b) Skills evolve independently and we want to deploy one without redeploying the agent runtime. (c) Crashes in one Skill must not crash the agent.

We rejected "Skills as request/response microservices" (HTTP-fronted) because (a) Skills often run for minutes (hprof analysis); request/response doesn't fit. (b) Temporal already provides the queuing, retry, and observability we'd otherwise build in front of microservices. (c) The worker model gives us simple horizontal scaling: add pods to the pool.

The worker model also makes the Skill's resource class explicit: each Skill ships with a Helm-friendly deployment manifest declaring its CPU, memory, node selectors (for high-memory nodes), and HPA inputs (queue depth).

## 6. Worker Pools

Skills are partitioned into pools by resource class:

- **cpu-light**: thread-dump, GC log, flamegraph. Small pods, high replica count, scales by queue depth.
- **memory-heavy**: heap-dump. Large pods (32–96 GB), high-memory node selectors, scales conservatively (warm-pool to avoid cold starts).
- **jfr**: JFR analyzer. Medium pods. Often I/O bound on large JFR files; bandwidth matters more than CPU.

Each pool has its own Temporal task queue and its own HPA. The heap-dump pool additionally has a per-tenant concurrency quota to prevent any one tenant from monopolizing it.

## 7. Backpressure and Quotas

Each tenant has two key quotas: max concurrent non-heap investigations and max concurrent heap-dump investigations. Quota is enforced at workflow start: AgentPlan won't dispatch a heap-dump Skill if the tenant is at its heap-dump quota; instead it enqueues the workflow in a tenant-scoped wait state with a documented max-wait. After max-wait, the workflow degrades to a sampled-analysis path (smaller per-Skill output, faster turnaround, marked as `sampled=true` in the Report) or rejects with a structured error suggesting a retry window.

Cluster-wide budgets cap total concurrent heavy work to protect node capacity. The control plane exposes both quotas and budgets on its dashboards.

## 8. Long-Running Activities

Heap-dump analysis can take 30+ minutes. Temporal handles long activities via heartbeats — the activity periodically heartbeats with progress (e.g., "parsed 8 GB of 32 GB"). If the activity dies (worker crash), Temporal retries it on another worker, which uses the heartbeat-attached resume state to skip already-parsed segments (where the Skill supports resumption — heap-dump's segmented parser does).

For very long activities (>1 hour), we use Temporal's child-workflow pattern: the long Skill is encapsulated in its own workflow with finer-grained activities, so checkpoints occur more frequently and partial progress survives more failure types.

## 9. Conversational Follow-Up

Conversational follow-up (an investigator asking the agent a question after the report is delivered) is *not* a re-run of the original workflow. It is a new short workflow that links to the original, loads the original's Findings, runs an Agent activity with the question + Findings + optional new MCP tool calls, and posts the response. Each follow-up is itself recorded in the audit log.

## 10. Scheduled Workflows

Scheduled health analyses (FR-5.3) run as a Temporal cron workflow per tenant. The cron workflow enumerates target services, fans out child investigations, collects results, and produces a digest. The digest itself is a Report; the cron parent workflow only orchestrates.

## 11. Workflow Versioning

Workflows evolve. Temporal's versioning markers let us change AgentPlan or SkillDispatch logic while keeping in-flight runs on the old code path. Each release tags the workflow's effective version. We also tag the agent prompt version and the Skill versions in the workflow inputs so a workflow's full execution context is reconstructible from its history alone.
