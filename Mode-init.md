# Mode: /init

**When to use:** Medium scope and above, once per project (skipped when `steering/` and `Constitution.md` already exist). Creates the project memory bank before the spec.

## What it does

Reads `brief.md` if it exists. Reads `Constitution.md` if it already exists.

Generates context files in `steering/` and the living docs that persist across all future sessions.

---

## Steering files

### Essential (always generated)

**`steering/product.md`**
- Product vision (1 paragraph)
- Target users and their main jobs-to-be-done
- Value proposition and differentiator
- v1 scope (what is IN and what is explicitly OUT)

**`steering/structure.md`**
- Project directory structure (tree)
- Feature-based or layer-based organization pattern

**`steering/tech.md`**
- Stack with exact versions
- Key dependencies and why they were chosen

**`steering/CONCERNS.md`** (on-demand, created when first concern is identified)
- Technical debt, fragile areas, gotchas
- Only loaded when the active issue touches a flagged area

### Large/Complex (additional)

**`steering/architecture.md`**
- Architectural overview, layers, main flows
- Key design decisions and their rationale

**`steering/conventions.md`**
- Naming conventions, code patterns, anti-patterns

**`steering/testing.md`**
- Test strategy, commands, coverage requirements

**`steering/integrations.md`**
- External APIs, webhooks, SDKs, auth flows

---

## Constitution.md

The project's non-negotiable principles. Generated in `/init` (or `/spec new` for Medium scope). Covers:

- Core architectural invariants ("never do X")
- Quality gates that must never be lowered
- Security principles
- UX principles

This file is always loaded at the start of every session.

---

## Living docs

Three files with different churn rates and purposes. **Never mix content between them.**

| File | Churn | Purpose |
|---|---|---|
| `STATE.md` | High | Current session state — active issue, blockers, todos, handoff note |
| `DECISIONS.md` | Low | Architectural decisions (append-only — never delete) |
| `KNOWLEDGE.md` | Medium | Validated patterns, anti-patterns, cross-sprint gotchas |

**Rule:** blockers and lessons from the current session go to STATE.md. If a blocker revealed a reusable pattern, move the learning to KNOWLEDGE.md when resolved. If the solution involved an architectural decision, also append to DECISIONS.md.

---

## Pointer in `CLAUDE.md` (v3.4)

`CLAUDE.md` is what every session and every sub-agent loads on its own. `/init` appends a short block to it (and creates the file if missing; the rest is untouched):

```markdown
## Workflow (project-maker)
- Estado e próximo comando: `STATE.md`. Regras que não se violam: `Constitution.md`. Contexto: `steering/`.
- Decisões em `DECISIONS.md`, padrões e gotchas em `KNOWLEDGE.md`, produto e status em `PRD.md`.
- Trabalho novo passa por `/project-maker`; não edite sprints/issues à mão no meio de um `/execute`.
```

`Constitution.md` and `steering/` do not repeat what `CLAUDE.md` already says. On a conflict, the skill asks which one holds.

---

## Registered agents (Step 4)

> **With the plugin (v3.4) this step is skipped.** When the skill loads as a plugin, the agents are already registered in every project as `project-maker:validator`, `project-maker:component-writer`, … and are available in the current session. The copy below is only for running without the plugin, or for editable per-project versions.


`/init` copies the skill's specialized agents into the project's `.claude/agents/`:

```bash
mkdir -p .claude/agents && cp [skill-dir]/references/agents/*.md .claude/agents/
```

This registers the writers (component, action, hook, model, route, integration, test) and the validator as **native Claude Code subagents**:

- `/execute` dispatches via `subagent_type` (e.g. `component-writer`) instead of pasting the `.md` as a prompt
- The frontmatter becomes real: `tools:` restricts tools at the harness level (the validator has **no Write/Edit**; it keeps Bash to run the gate, so harden further with project permission rules if needed) and `model:` sets the agent's default model. `/execute` passes `model` and `effort` on every call anyway
- Existing agents with the same name are **never overwritten** — warn and skip

If the project declines, everything still works in fallback mode (read the `.md`, use as a generic sub-agent prompt).

---

## Existing projects: derive, don't invent (Step 0)

If the repository already has code, the steering files describe **what exists**. An exploration agent maps it (`code-explorer` if installed, otherwise the native `Explore`), and stack, structure, conventions and test commands are filled in from what it found (`package.json`/`pyproject`, the real tree, CI). The user is asked only what the code cannot answer: product vision and v1 scope. Tech debt and fragile areas go to `CONCERNS.md`.

---

← [Mode: /discover](Mode-discover) · [Mode: /spec →](Mode-spec)
