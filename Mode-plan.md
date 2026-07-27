# Mode: /plan

**When to use:** All scopes. Enriches a single issue with research and technical details before implementation.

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

## When to use /plan vs /break

- `/break` decomposes an entire spec into many issues (design phase)
- `/plan` enriches one issue before implementing it (pre-implementation research)

For `--quick` scope, `/plan` is skipped — the issue is simple enough to implement directly.

## Handoff

At the end, the skill emits a **model recommendation** for `/execute` respecting the issue's `Model hint` ([Model Advisor](Harness-Engineering#model-advisor--recommend-the-model-before-each-stage)).

---

← [Mode: /break](Mode-break) · [Mode: /execute →](Mode-execute)
