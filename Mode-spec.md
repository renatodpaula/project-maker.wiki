# Mode: /spec

**When to use:** `--feature` and above. Translates a brief or idea into structured, verifiable requirements.

## Arguments

```
/project-maker spec new      # New project spec
/project-maker spec feature  # Feature spec on existing project
```

## What it produces

| Command | File | Discuss output |
|---|---|---|
| `spec new` | `Spec.md` at the project root | `context.md` |
| `spec feature` | `docs/specs/FEAT-NNN-slug/spec.md`, one folder per feature (v3.5) | `docs/specs/FEAT-NNN-slug/context.md` |

The number comes from `pm.py paths` (`next_feat`). The feature's sprints and issues later go in the same folder. A feature written as a single file in v3.4 (`docs/specs/FEAT-NNN-slug.md`) stays where it is and is edited in place.

A feature never overwrites `Spec.md` or another feature's spec. `NNN` is the highest existing number plus one.

Requirements are written in **EARS notation** (Easy Approach to Requirements Syntax). The pattern is chosen per requirement:

```
Event:      WHEN <trigger> the <system> SHALL <response>
State:      WHILE <state> the <system> SHALL <response>
Unwanted:   IF <error, abuse or external failure> THEN the <system> SHALL <response>
Ubiquitous: The <system> SHALL <response>
```

Every requirement with a relevant error path has at least one **unwanted-behaviour** criterion. That is the pattern AI-written specs most often leave out. A criterion with a number (time, size, limit) says how it is measured.

Sections of the spec: Overview, **Out of scope**, **Requirements** (`REQ-N`, stable numbering), **Surfaces**, Behaviours.

**Surfaces, not always pages (v3.4).** With a UI: pages and components. Without one: CLI commands, endpoints, public functions, jobs. The skill does not invent screens for a project that has none.

## Codebase mapping (`spec feature`)

For features on existing projects, the codebase is mapped first by an exploration agent: `code-explorer` (feature-dev plugin) if installed, otherwise the native **`Explore`** agent (read-only, always available).

## Discuss phase

The Discuss phase fires **only** when the agent detects critical gray areas — ambiguities that would cascade into bad design decisions. Not every spec needs it.

When triggered, the agent stops and asks targeted questions before writing requirements. Output goes to the spec's context file (table above).

## Constitution.md (for `spec new`)

For new projects (`spec new`), the spec phase also generates `Constitution.md` — the non-negotiable project principles.

## Quality bar

The spec is complete when:
- No requirement uses vague language ("should", "might", "somehow")
- Every acceptance criterion can be tested with a concrete pass/fail check
- No open `[NEEDS CLARIFICATION]` markers remain
- P0 items are complete; P1/P2 items are listed even if not fully detailed

## Approval before `/break` (v3.4)

The spec is the contract for everything after it, so an error here multiplies into issues and code. In manual mode, before the handoff the skill shows a summary (overview, one line per requirement, out of scope, assumptions) and asks: **Approve** · **Adjust** · **Keep as draft**. The answer is written as `Status: approved | draft` at the top of the spec. With `draft`, the handoff resumes the spec and does not offer `/break`.

In autopilot there is no question here: the critical decisions already went through the conductor.

## Handoff

At the end, the skill emits the next command (`/project-maker break <real path of the spec>`) and a **model recommendation** ([Model Advisor](Harness-Engineering#model-advisor--model-and-effort-per-stage)): Sonnet · high. The old rule "open `/break` on the reasoning tier" did not hold up in the benchmark.

---

← [Mode: /init](Mode-init) · [Mode: /break →](Mode-break)
