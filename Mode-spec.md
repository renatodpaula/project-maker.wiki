# Mode: /spec

**When to use:** `--feature` and above. Translates a brief or idea into structured, verifiable requirements.

## Arguments

```
/project-maker spec new      # New project spec
/project-maker spec feature  # Feature spec on existing project
```

## What it produces: `Spec.md`

Requirements written in **EARS notation** (Easy Approach to Requirements Syntax):

```
WHEN <trigger> THE SYSTEM SHALL <response>
IF <condition> THE SYSTEM SHALL <response>
WHILE <state> THE SYSTEM SHALL <behavior>
THE SYSTEM SHALL <action>  (ubiquitous requirement)
```

Each requirement has:
- Unique ID (e.g. `REQ-001`)
- EARS statement
- Acceptance criteria (testable, concrete)
- Priority (P0/P1/P2)

## Codebase mapping (`spec feature`)

For features on existing projects, the codebase is mapped first by an exploration agent: `code-explorer` (feature-dev plugin) if installed, otherwise the native **`Explore`** agent (read-only, always available).

## Discuss phase

The Discuss phase fires **only** when the agent detects critical gray areas — ambiguities that would cascade into bad design decisions. Not every spec needs it.

When triggered, the agent stops and asks targeted questions before writing requirements. Output goes to `context.md`.

## Constitution.md (for `spec new`)

For new projects (`spec new`), the spec phase also generates `Constitution.md` — the non-negotiable project principles.

## Quality bar

The spec is complete when:
- No requirement uses vague language ("should", "might", "somehow")
- Every acceptance criterion can be tested with a concrete pass/fail check
- No open `[NEEDS CLARIFICATION]` markers remain
- P0 items are complete; P1/P2 items are listed even if not fully detailed

## Handoff

At the end, the skill emits a **model recommendation** for the next session ([Model Advisor](Harness-Engineering#model-advisor--recommend-the-model-before-each-stage)): `/break` is pure reasoning → open it on the reasoning tier (Opus/Fable).

---

← [Mode: /init](Mode-init) · [Mode: /break →](Mode-break)
