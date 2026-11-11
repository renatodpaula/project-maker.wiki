# Mode: /plan

**When to use:** All scopes. Enriches an issue, or every pending issue of a sprint, with research and technical details before implementation.

## Arguments

```
/project-maker plan docs/issues/functional/05-auth-service.md
/project-maker plan docs/sprints/SPRINT-001-auth.md   # plans all issues in sprint
```

## What it does

1. Reads the issue definition
2. Loads relevant steering context (tech, architecture, conventions)
3. Researches the specific technical problem:
   - Existing codebase patterns for this area — delegated to an exploration agent (`code-explorer` if installed, else the native read-only **`Explore`** agent)
   - Library APIs (via Context7 MCP if available, else web search)
   - Edge cases and failure modes
4. Enriches the issue with:
   - Implementation approach (concrete, not generic)
   - Code sketches or pseudocode for key steps
   - Specific libraries/functions to use
   - Test scenarios with concrete inputs/outputs
   - Risk flags and gotchas

## Planning a whole sprint in parallel (v3.3)

With a sprint as the target:

1. **Queue:** the sprint's issues that are not enriched yet.
2. **External research once**, by the orchestrator, written to `docs/research.md`. Sub-agents read it from there.
3. **Fan-out:** one sub-agent per issue, all in one message (batches of up to 6), each with explicit `model` and `effort`. Each one writes only its own issue file.
4. **Collision check by the orchestrator:** two issues of the same wave touching the same file → one moves wave or they merge; two issues creating the same utility → one owns it, the other depends on it. `pm.py waves` runs here, now that the file lists exist.

## When to use /plan vs /break

- `/break` decomposes an entire spec into many issues (design phase)
- `/plan` enriches one issue before implementing it (pre-implementation research)

For `--quick` scope, `/plan` is skipped — the issue is simple enough to implement directly.

## Handoff

At the end, the skill emits a **model recommendation** for `/execute` respecting the issue's `Model hint` ([Model Advisor](Harness-Engineering#model-advisor--model-and-effort-per-stage)).

---

← [Mode: /break](Mode-break) · [Mode: /execute →](Mode-execute)
