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
| [Mode: /plan](Mode-plan) | Research and enrich a single issue |
| [Mode: /execute](Mode-execute) | Wave-based orchestration with implementer→validator loop |
| [Mode: /verify](Mode-verify) | Resumable user-acceptance testing |
| [Mode: /secure](Mode-secure) | Security gate on sprint diff |
| [Mode: /ship](Mode-ship) | Push + auto-generated pull request |
| [Mode: /build](Mode-build) | Shortcut: plan + execute for isolated issues |
| [Mode: /pause and /resume](Mode-pause-resume) | Cross-session continuity via STATE.md |
| [Mode: /autopilot](Mode-autopilot) | **v3.2** — conductor runs every stage in a fresh sub-agent; stops only for your decisions |
| [Model Benchmark](Model-Benchmark) | **v3.2** — measured model + effort per stage, cost profiles, usage-window consumption |
| [Benchmark Report 2026-09](Benchmark-Report-2026-09) | **v3.2** — full report: every run, every judge score, defects, planted vulns/bugs, autopilot E2E, incidents, limitations |
| [Harness Engineering](Harness-Engineering) | Rules that make AI output trustworthy |
| [Artifacts Reference](Artifacts-Reference) | Every file the skill produces |

---

## Quick start

```bash
# Install
git clone https://github.com/renatodpaula/project-maker ~/.claude/skills/project-maker
bash ~/.claude/skills/project-maker/scripts/install.sh

# Use — restart Claude Code first, then in any project:
/project-maker
```

The skill detects which stage you're in and explains the next step. Or jump directly:

```
/project-maker spec
/project-maker execute docs/sprints/SPRINT-001-auth.md
/project-maker ship

# v3.2 — hands-off: one fresh sub-agent per stage, no manual /clear
/project-maker autopilot --until sprint --profile balanced
```

---

## What's new in v3.2

- **[Autopilot mode](Mode-autopilot)** (opt-in). Your session becomes a conductor that runs each stage in a fresh sub-agent, with the right model and effort, and replaces the `/clear` + paste loop.
  - It stops only for real decisions, batched into two screens: start and post-break.
  - Push/PR happen only through the conductor; the optional guard hook blocks sub-agents from pushing.
  - It is resumable after `/clear`, compaction or a usage-limit reset.
- **[Measured model routing](Model-Benchmark).**
  - Every stage was benchmarked across Fable 5.1, Opus 5.5 (xhigh/medium), Sonnet 5 and Haiku 4.5. Sonnet 5 · high is the default everywhere.
  - Profiles `econ | balanced | max`.
  - Per-stage consumption, as % of a 5-hour usage window.
- **Foreground dispatch.** Sub-agents are never left in the background: the benchmark caught a headless `/execute` losing 5 of them.
- **Idempotent `/execute`.** It reuses the branch, skips delivered issues, and commits planning and close docs.
- **Usage-window brake.** One statusline line lets the autopilot pause before exhausting your 5-hour window.

---

## Design principles

**Harness Engineering** — the model is just the LLM; the harness is everything around it: on-disk state, verification sensors, delegation rules, and gates that make the model's output trustworthy.

**Progressive artifacts** — each mode produces a named file. The next mode reads it. Context never rots because the disk is the source of truth.

**Complexity decides depth** — the skill auto-sizes. A one-sentence change needs only `/execute`. A new product needs the full loop.

**Progressive disclosure** — the skill practices what it preaches: `SKILL.md` is a lean router (~13k tokens) with the scale matrix and Harness Rules; each mode's full playbook lives in `references/modes/` and is loaded on demand only when that mode runs.

---

v3.2.1 · MIT · by [@renatodpaula.ai](https://instagram.com/renatodpaula.ai)
