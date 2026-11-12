# Artifacts Reference

Every file Project Maker produces, organized by phase.

> **Canonical locations:** planning artifacts live under `docs/` by default; living docs, the project `Spec.md` and `Constitution.md` stay at the project root; each feature has its own folder in `docs/specs/`, with its spec, sprints and issues inside (v3.5). Projects written before v3.5 keep the flat layout (`docs/sprints/`, `docs/issues/`, single-file feature specs); both are read and nothing is moved. An existing project convention wins and is recorded in `steering/structure.md`. See [Harness Engineering](Harness-Engineering#canonical-artifact-locations).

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
| `CLAUDE.md` (pointer block) | `/init` appends 4 lines | Low | Tells every session and sub-agent where the workflow's files are |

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
| `Spec.md` | `/spec new` | Project spec: `Status` (draft/approved), out of scope, `REQ-N` requirements in EARS, surfaces, behaviours |
| `context.md` | `/spec new` (Discuss phase) | Decisions on gray areas identified during spec |
| `docs/specs/FEAT-NNN-slug/spec.md` | `/spec feature` | One spec per feature, same format, in the feature's own folder (v3.5). Never overwrites `Spec.md` |
| `docs/specs/FEAT-NNN-slug/context.md` | `/spec feature` (Discuss phase) | Gray-area decisions for that feature |
| `docs/specs/FEAT-NNN-slug.md` + `.context.md` | `/spec feature` up to v3.4 | Single-file feature spec. Still read; edited in place, never moved |
| `docs/research.md` | `/break` | Technical research + Package Legitimacy Audit table |
| `docs/data-model.md` | `/break` | Entities, schemas, relationships |
| `docs/contracts/` | `/break` | API specifications (endpoints, payloads, responses) |

---

## Execution artifacts

| File | Produced by | Purpose |
|---|---|---|
| `docs/sprints/SPRINT-NNN-*.md` | `/break` | Sprint with Goal, Success Criteria, Issues list, Waves |
| `docs/issues/prototype/NN-*.md` | `/break`, only when the spec has a UI | Atomic UI issue — layout, components, visual states only |
| `docs/issues/functional/NN-*.md` | `/break` | Atomic functional issue — data, APIs, validation, errors |

Those are the paths for the project spec (`Spec.md`), a PRD backlog and single-file feature specs. For a feature folder the same files go inside it: `docs/specs/FEAT-NNN-slug/sprints/` and `docs/specs/FEAT-NNN-slug/issues/`. Sprint numbers are unique across the project. `pm.py paths [spec]` prints the two folders.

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
### Files changed (every file touched; checked against git status)
### Red proof (per new test: command + failing line before implementing)
### Gate check result (as run by the validator)
### Model per attempt
### Spec Deviations (or "none")
### Issues found
```

---

## Closing loop

| File | Produced by | Purpose |
|---|---|---|
| `SPRINT-NNN-uat.md`, next to the sprint file | `/verify` (or `/execute` interactive UAT) | Resumable UAT script with progress frontmatter — one per sprint |
| `SPRINT-NNN-SECURITY.md`, next to the sprint file | `/secure` | Security gate report with findings table and verdict — one per sprint |

---

## Autopilot

| File | Produced by | Purpose |
|---|---|---|
| `.pm-autopilot/ledger.md` | conductor | Run state: cursor, in-flight stage, decision inbox, per-stage log. Git-excluded |
| `.pm-autopilot/guard.log` | `pm-guard.sh` | One line per denied command |
| `.pm-autopilot/pr-body-SPRINT-NNN.md`, `pr-title-SPRINT-NNN.txt` | `/ship --autopilot` | PR drafts the conductor uses |
| `.git/hooks/pre-push` | you, once per project | `scripts/pm-pre-push.sh`: only the conductor's push passes during a run |

---

## Skill internals

`SKILL.md` is a lean router (under 500 lines, enforced by `scripts/lint-skill.sh` in CI): scale matrix, workflow map and Harness Rules. The rest is loaded on demand:

| Path | What it is |
|---|---|
| `references/modes/` | One playbook per mode |
| `references/autopilot/` | Stage contract, ledger template, hooks (guard and usage brake) |
| `references/agents/` | Writers, validator, stage agents |
| `references/model-advisor.md` | Benchmark numbers, cost per stage, profile choice, limits of what was measured |
| `references/harness-notes.md` | Harness probes per Claude Code version, lessons from real runs |
| `scripts/pm.py` | Deterministic sensors: `next`, `status`, `coverage`, `waves`, `paths` |
| `scripts/pm-guard.sh`, `scripts/pm-pre-push.sh` | Two-layer autopilot guard |
| `scripts/test-pm.sh`, `scripts/test-pm-guard.sh`, `scripts/lint-skill.sh` | Suites run by CI |
| `.claude-plugin/`, `hooks/` | Plugin manifest and guard hook registration |
| `evals/scenarios.md` | Manual self-test scenarios (not run by CI) |
| `evals/model-bench/` | Benchmark harness, hidden tests, no-skill baseline command |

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
