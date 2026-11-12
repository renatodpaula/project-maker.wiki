# Project Maker Wiki

**A [Claude Code](https://claude.ai/code) skill for building software with AI through structured Spec-Driven Development — no vibe coding.**

```
discover → init → spec → break → plan → execute → verify → secure → ship
```

> The AI is a partner at every step — researching, planning, implementing, validating — not a blind executor.

---

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | How to install and activate the skill |
| [Workflow Overview](Workflow-Overview) | Full workflow, scale matrix, auto-sizing rules |
| [Mode: /discover](Mode-discover) | Guided brainstorming for new ideas |
| [Mode: /init](Mode-init) | Project memory bank setup |
| [Mode: /spec](Mode-spec) | Structured requirements with EARS notation |
| [Mode: /break](Mode-break) | Decompose spec into sprints, issues, waves |
| [Mode: /plan](Mode-plan) | Research and enrich an issue, or a whole sprint in parallel |
| [Mode: /execute](Mode-execute) | Wave-based orchestration; an independent validator runs the gate itself |
| [Mode: /verify](Mode-verify) | Resumable user-acceptance testing |
| [Mode: /secure](Mode-secure) | Security gate on sprint diff |
| [Mode: /ship](Mode-ship) | Push + auto-generated pull request |
| [Mode: /build](Mode-build) | Shortcut: plan + execute for isolated issues |
| [Mode: /pause and /resume](Mode-pause-resume) | Cross-session continuity via STATE.md |
| [Mode: /autopilot](Mode-autopilot) | Conductor runs every stage in a fresh sub-agent; stops only for your decisions |
| [Model Benchmark](Model-Benchmark) | Measured model + effort per stage, cost profiles, consumption, and the limits of what was measured |
| [Benchmark Report 2026-09](Benchmark-Report-2026-09) | Full report of the 2026-09 run: every run, every judge score, defects, planted vulns/bugs, autopilot E2E, incidents, limitations |
| [Harness Engineering](Harness-Engineering) | Rules that make AI output trustworthy, the `pm.py` sensors and the two-layer guard |
| [Artifacts Reference](Artifacts-Reference) | Every file the skill produces |

---

## Quick start

```bash
# Install
git clone https://github.com/renatodpaula/project-maker ~/.claude/skills/project-maker

# Use — restart Claude Code first, then in any project:
/project-maker
```

The skill detects which stage you're in and explains the next step. Or jump directly:

```
/project-maker spec
/project-maker execute docs/sprints/SPRINT-001-auth.md
/project-maker ship

# hands-off: one fresh sub-agent per stage, no manual /clear
/project-maker autopilot --until sprint --profile balanced
```

---

## What's new in v3.5

- **One folder per feature.** `/spec feature` creates `docs/specs/FEAT-NNN-slug/` with `spec.md`, `context.md`, `sprints/` and `issues/` inside. The project spec (`Spec.md`) keeps `docs/sprints/` and `docs/issues/`. See [Harness Engineering](Harness-Engineering#canonical-artifact-locations).
- **No migration.** Both layouts are read in the same project. Nothing already written is moved, and a run in progress resumes untouched.
- **`pm.py paths [spec]`** returns where that spec's sprints and issues go and the next SPRINT and FEAT numbers.
- **`pm.py` ignores nested repos.** A clone or worktree inside the project no longer adds its sprints and issues to `status`, `next` and `coverage`.
- **v3.5.1, sensor fixes from end-to-end runs.** `coverage` follows each issue's `Spec relacionada` when two specs share `docs/issues/`; `waves` and `status` read issues only from the sprint's `## Issues` section; `status` reads the SECURITY state. Both layouts were run end to end (spec, break, execute, verify, secure) on toy projects.

### v3.4

- **The validator stops trusting the implementer.** It runs the gate itself and compares `git status` with the declared files. The 0–100 score is gone: pass needs every criterion met. A new test must be seen failing first (red proof). See [Mode: /execute](Mode-execute).
- **Deterministic sensors.** `scripts/pm.py next | status | coverage | waves` replace rules that used to be prose. See [Harness Engineering](Harness-Engineering#deterministic-sensors--scriptspmpy).
- **Two-layer guard.** A git `pre-push` hook plus a stronger `PreToolUse` guard. See [Mode: /autopilot](Mode-autopilot#safety).
- **Autopilot does not redispatch blindly.** A stage reported as `failed` may still be alive; the conductor reads the disk first and stops abandoned children.
- **Plugin manifest.** The same clone loads as a plugin: agents and the guard hook register themselves. See [Installation](Installation).
- **Not web-only.** Prototype issues only when the spec has a UI; a generic implementer for CLI, library and pipeline work; vertical slice first.
- **Specs.** One spec per feature (a single file in v3.4, a folder since v3.5) and explicit approval before `/break`.
- **Honest benchmark.** The limits of the measurements are stated up front, and a no-skill `baseline` command exists but has not been run. See [Model Benchmark](Model-Benchmark#limits-of-what-was-measured).

### v3.3

- **Dispatch and wait** replaced foreground dispatch: sub-agents report by notification, and no mode closes while a child is pending.
- **Explicit dispatch:** `model` and `effort` on every Agent call. The effort gate is gone.
- **Escalation on failure:** attempt 3 of an issue runs one model tier up.
- **Waves without a barrier**, orchestrator-made commits, opt-in worktree isolation, and parallel `/plan` for a sprint.

### v3.2

- **[Autopilot mode](Mode-autopilot)** (opt-in), **[measured model routing](Model-Benchmark)**, idempotent `/execute`, and the usage-window brake.

---

## Design principles

**Harness Engineering** — the model is just the LLM; the harness is everything around it: on-disk state, verification sensors, delegation rules, and gates that make the model's output trustworthy.

**Progressive artifacts** — each mode produces a named file. The next mode reads it. Context never rots because the disk is the source of truth.

**Complexity decides depth** — the skill auto-sizes. A one-sentence change needs only `/execute`. A new product needs the full loop.

**Progressive disclosure** — the skill practices what it preaches: `SKILL.md` is a lean router (under 500 lines, enforced by a lint in CI) with the scale matrix and Harness Rules; each mode's full playbook lives in `references/modes/` and is loaded on demand only when that mode runs.

---

v3.5.1 · MIT · by [@renatodpaula.ai](https://instagram.com/renatodpaula.ai)
