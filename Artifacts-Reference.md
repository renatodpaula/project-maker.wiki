# Artifacts Reference

Every file Project Maker produces, organized by phase.

> **Canonical locations (v3.1):** planning artifacts live under `docs/` by default; living docs, `Spec.md` and `Constitution.md` stay at the project root. An existing project convention wins and is recorded in `steering/structure.md`. See [Harness Engineering](Harness-Engineering#canonical-artifact-locations).

---

## Discovery

| File | Produced by | Purpose |
|---|---|---|
| `brief.md` | `/discover` | Structured idea — problem, users, flow, constraints, open questions |

---

## Project memory bank

| File | Produced by | Churn | Purpose |
|---|---|---|---|
| `Constitution.md` | `/init` or `/spec new` | Low | Non-negotiable project principles |
| `STATE.md` | `/init`, updated by every mode | High | Volatile session state — current work, blockers, handoff notes |
| `DECISIONS.md` | `/init`, append-only by all modes | Low | Architectural decisions with context and consequences |
| `KNOWLEDGE.md` | `/init`, updated at sprint end | Medium | Patterns, anti-patterns, cross-sprint gotchas |
| `PRD.md` | `/break`, updated by `/execute` | Medium | Living product doc with issue traceability |

---

## Steering (stable project context)

| File | Produced by | Purpose |
|---|---|---|
| `steering/product.md` | `/init` | Vision, users, value proposition, v1 scope |
| `steering/structure.md` | `/init` | Directory structure, organization pattern, canonical artifact locations |
| `steering/tech.md` | `/init` | Stack, versions, key dependencies |
| `steering/architecture.md` | `/init` (Large/Complex) | Architectural overview, layers, flows |
| `steering/conventions.md` | `/init` (Large/Complex) | Naming conventions, code patterns, anti-patterns |
| `steering/testing.md` | `/init` (Large/Complex) | Test strategy, commands, coverage requirements |
| `steering/integrations.md` | `/init` (Large/Complex) | External APIs, webhooks, SDKs |
| `steering/CONCERNS.md` | On-demand | Tech debt, fragile areas, gotchas — only loaded when relevant |

---

## Feature spec and planning

| File | Produced by | Purpose |
|---|---|---|
| `Spec.md` | `/spec` | Functional requirements in EARS notation with acceptance criteria |
| `context.md` | `/spec` (Discuss phase) | Decisions on gray areas identified during spec |
| `docs/research.md` | `/break` | Technical research + Package Legitimacy Audit table |
| `docs/data-model.md` | `/break` | Entities, schemas, relationships |
| `docs/contracts/` | `/break` | API specifications (endpoints, payloads, responses) |

---

## Execution artifacts

| File | Produced by | Purpose |
|---|---|---|
| `docs/sprints/SPRINT-NNN-*.md` | `/break` | Sprint with Goal, Success Criteria, Issues list, Waves |
| `docs/issues/prototype/NN-*.md` | `/break` | Atomic UI issue — layout, components, visual states only |
| `docs/issues/functional/NN-*.md` | `/break` | Atomic functional issue — data, APIs, validation, errors |

### Issue structure

```markdown
## Issue: ISSUE-NNN — Title

Sprint / Priority / Parallel flag

### Description
### Scenarios (GIVEN/WHEN/THEN)
### Done when (testable criteria)
### Tests (automated sensors)
### Gate (shell command, exit 0 = done)
### Files to create/modify
### Patterns (from steering/)

--- after implementation ---

## Summary
### Status: Complete | Blocked | Partial
### Files changed
### Gate check result
### Spec Deviations (or "none")
### Issues found
```

---

## Closing loop

| File | Produced by | Purpose |
|---|---|---|
| `docs/sprints/SPRINT-NNN-uat.md` | `/verify` (or `/execute` interactive UAT) | Resumable UAT script with progress frontmatter — one per sprint |
| `docs/sprints/SPRINT-NNN-SECURITY.md` | `/secure` | Security gate report with findings table and verdict — one per sprint |

---

## Skill internals (v3.1 — progressive disclosure)

`SKILL.md` is a lean router: scale matrix, workflow map and Harness Rules only. The full playbook of each mode lives in `references/modes/` (one file per mode — discover, init, spec, break, plan, execute, verify, secure, ship, build, pause, resume) and is loaded on demand when that mode runs. Skill self-tests live in `evals/scenarios.md`.

---

## Templates

All templates live in `references/` in the skill repository:

| Template | Used by |
|---|---|
| `references/brief-template.md` | `/discover` |
| `references/spec-template.md` | `/spec` |
| `references/sprint-template.md` | `/break` |
| `references/issue-template.md` | `/break` |
| `references/state-template.md` | `/init` |
| `references/decisions-template.md` | `/init` |
| `references/knowledge-template.md` | `/init` |
| `references/context-template.md` | `/spec` Discuss phase |
| `references/uat-template.md` | `/verify` |
| `references/security-template.md` | `/secure` |
| `references/pr-body-template.md` | `/ship` |
| `references/concerns-template.md` | `/init` |

---

← [Harness Engineering](Harness-Engineering) · [Home →](Home)
