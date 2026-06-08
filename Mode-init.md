# Mode: /init

**When to use:** `--epic` (required) and `--feature-large` (recommended). Creates the project memory bank before the spec.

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

## Brownfield projects

For `--feature-large` and `--epic` on existing codebases, `/init` performs **brownfield mapping**:
- Reads existing directory structure
- Infers conventions from existing code
- Documents existing integrations
- Flags tech debt and fragile areas in `CONCERNS.md`

---

← [Mode: /discover](Mode-discover) · [Mode: /spec →](Mode-spec)
