# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

Source: derived from Andrej Karpathy's observations on LLM coding pitfalls — https://github.com/multica-ai/andrej-karpathy-skills.

---

## Project-Specific Guidelines

This project is the JVM Diagnostic & Profiling Platform (JDPP). Architecture docs live in `docs/architecture/`; PRDs in `docs/prds/`.

### Terminology — use industry-standard terms

All design documents must use common, professional technical terminology. When a term has an established industry name, use it. When ambiguity exists, define the term on first use, then stick to it. Specifically:

- **Agent harness** — the minimal scaffold around an LLM (loop + structured output parsing + tool dispatch). Use this term, not invented synonyms. "Agent runtime" is acceptable when referring to the service that hosts the harness.
- **Agent framework** — heavier libraries that own the loop and ship abstractions (LangChain, LangGraph, AutoGen, CrewAI, Semantic Kernel). Do not conflate with "agent harness."
- **Workflow orchestrator** — the engine that runs multi-step flows across services (n8n, Temporal, Argo Workflows). Do not call this an "agent."
- **MCP (Model Context Protocol)** — the protocol for typed, authorized, audited tool calls. Spell it out on first use in any new doc.
- **Skill** — a deterministic analyzer that produces `Findings`. Capitalize when referring to the platform concept.
- **Finding** — the boundary object between deterministic and AI-driven layers. Capitalize when referring to the platform concept.
- **LLM gateway** — the provider-neutral service in front of LLM providers. Not "LLM proxy," not "model router."

### Architecture invariants

When editing architecture docs, preserve these invariants — they are load-bearing:

1. **Findings-only invariant** — the agent never sees raw artifact bytes. Only structured Findings.
2. **Deterministic vs AI-driven boundary** — evidence is deterministic (Skills); interpretation is AI-driven (agent harness).
3. **Tool-mediated side effects** — every external interaction goes through an MCP tool with explicit authorization.
4. **Stable contracts, evolvable implementations** — Skill contract, MCP tool contract, and Findings schema are versioned and backward-compatible.
5. **Human-in-the-loop for production mutations** — nothing destructive runs without an explicit approval recorded in the audit log.

If a proposed change weakens one of these, surface the tradeoff explicitly before implementing.
