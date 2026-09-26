# Mode: /autopilot

> New in **v3.2**. Opt-in — manual mode stays the default and is unchanged.

```
/project-maker autopilot [target] [--until spec|break|sprint|all] [--profile econ|balanced|max]
/project-maker autopilot resume | status | stop
```

Autopilot removes the manual `/clear` + paste-the-next-command loop. Your session becomes a **conductor**. It dispatches **one fresh-context sub-agent per stage**, each with the model and effort measured for that stage. It reads the status block the stage returns, validates it, and moves on. It only stops when it genuinely needs you.

**When to use it:** Large/Complex scope (several sprints) and a usage plan with headroom. Autopilot does not save tokens per stage. It removes the idle time between stages, so it **burns through your usage window faster**. A full 3-sprint project takes roughly one whole 5-hour window (see [Model Benchmark](Model-Benchmark)).

---

## Architecture

```
L0 CONDUCTOR   = your session. The only level that talks to you (AskUserQuestion, PushNotification).
   Writes only .pm-autopilot/. Runs push/PR itself when authorized.
 └─ L1 STAGE AGENT (Agent tool, foreground, fresh context, routed model/effort)
      runs "/project-maker <mode> <target> --autopilot" and returns PM_STAGE_RESULT
      └─ L2 implementer / validator / Explore / diagnose (the existing agents)
```

- **Stage agents:** `pm-stage-workhorse` (Sonnet 5 · high, every stage in `econ`/`balanced`) and `pm-stage-reasoning` (Fable 5.1 · high, only `max`). Both carry `model` **and** `effort` in their frontmatter, so a stage runs at the right effort regardless of your session's effort. Verified: the frontmatter effort is honored.
- **Why not the Workflow tool?** Workflow agents don't have the Agent tool, so an `/execute` inside them couldn't dispatch implementers/validators. The conductor uses the main session's Agent tool (nesting depth 2; default limit 3).
- **Stage Contract (`--autopilot`):** any mode that receives the flag runs normally, with these differences:
  - "ask the user" becomes a **decision** in the returned block, with partial state persisted to disk first;
  - low-risk ambiguity is assumed and tagged `[AUTOPILOT-ASSUMED]`; high-risk ambiguity is never assumed;
  - no push/PR/merge/reset/stash;
  - the final message is only the `PM_STAGE_RESULT` block.

## The status block — `PM_STAGE_RESULT`

```yaml
PM_STAGE_RESULT: v1
stage: execute
target: docs/sprints/SPRINT-002-agenda.md
status: partial          # done | partial | needs_user | blocked | failed
summary: "6/7 delivered; issue 11 stuck"
next: "/project-maker verify docs/sprints/SPRINT-002-agenda.md"   # identical to STATE.md → Next command
tree: clean
decisions:               # 0-8, each already persisted on disk
  - {id: D-007, kind: stuck, blocking: sprint, header: "Issue 11",
     question: "Issue 11 failed 3x. How to proceed?",
     options: [{label: "Retry with Opus (Recommended)"}, {label: "Move to backlog"}, {label: "Pause"}]}
```

The conductor **doesn't trust the report**. It checks each block with one-line sensors:
- `next` matches `STATE.md` and the path exists;
- the tree is clean after execute/verify/secure;
- no `NEEDS CLARIFICATION` is left after spec;
- a "done" with a blocking decision is treated as `needs_user`.

A status table decides what to do with `done` / `needs_user` / `partial` / `blocked` / `failed`.

## When it stops for you

Decisions are **front-loaded** into two screens, so the long tail (execute → verify → secure → ship) can run unattended:

| Screen | What it asks |
|---|---|
| **T0 — start** | How far (1 sprint / planning only / all sprints) · push/PR policy (ask / auto draft PR / local only) · UAT (per sprint / automated only) · cost profile ([econ / balanced / max](Model-Benchmark#cost-profiles--econ-balanced-max)) |
| **G1 — after `/break`** | Packages tagged `[SUS]`/`[ASSUMED]` (one multi-select), `[SLOP]`, required env vars/secrets (you fill `.env.local` outside the chat), high-risk assumptions, plus a consumption estimate |

Other stops:
- spec questions / gray areas;
- stuck (3 failures) and a failed milestone gate, both batched to the sprint boundary;
- UAT tests that need human perception;
- `/secure` `needs_human`;
- push/PR, per your policy;
- **new scope**, i.e. anything outside the spec this run was started for.

**Merge to `main` is never automatic.**

## Safety

- **Push/PR only from the conductor**, which builds the commands itself. It never executes a string returned by a sub-agent, and it checks that the branch matches `^sprint/`.
- **Optional guard hook** — `scripts/pm-guard.sh` (`PreToolUse` on Bash):
  - blocks push, PR creation, merge and destructive git (`reset --hard`, `clean -f`, `stash`, `checkout -- .`, `branch -D`) from sub-agents, including `git -C dir push`, `bash -c "…"` and `$(…)`;
  - blocks force-push and pushes to `main` even from the conductor;
  - is active only for the conductor's own session, so a stale ledger never blocks manual work;
  - verified in Claude Code 2.1.282: hook input carries `agent_id` only inside sub-agents;
  - 41-case test suite: `bash scripts/test-pm-guard.sh`.
- **Consent doesn't cross sessions.** `autopilot resume` in a new session re-confirms the push/PR policy.

## Resuming

State lives in `.pm-autopilot/ledger.md`, excluded from git through `.git/info/exclude`. It holds the cursor, the in-flight stage, planned sprints, a decision inbox and a per-stage log. The conductor re-reads it on every iteration, so `/clear`, auto-compaction or a usage-limit cut lose nothing:

```
/project-maker autopilot resume
```

`/execute` is idempotent: it reuses the sprint branch, skips issues already committed, and counts a dirty diff as attempt 1.

## Usage-window brake (optional)

Claude Code gives your **statusline** the plan usage (`rate_limits.five_hour.used_percentage`, `resets_at`). Add the block from `references/autopilot/hooks.md` to your statusline script and it writes `~/.claude/pm-usage.json`. Before each stage, the conductor reads it and **pauses before exhausting the window**, telling you the reset time, instead of a stage dying mid-way. The pause threshold depends on the profile: econ 60% · balanced 80% · max 90%. Readings older than 15 min are ignored.

## Setup checklist

0. **Stage agents at user level.** Run `bash ~/.claude/skills/project-maker/scripts/install.sh` once, then restart Claude Code. Claude Code only loads agents when a session starts; an agent copied mid-session isn't available (`Agent type '…' not found`). Without the stage agents, each stage falls back to the generic agent and inherits your session's effort.

   **Effort gate (v3.2.1).** The conductor reads `$CLAUDE_EFFORT` before the first stage. If the agents aren't registered and the effort differs from the table (`high` in balanced), it does not dispatch. It asks you to run `/effort high`, to restart and `autopilot resume`, or to continue at an unmeasured effort. The effective effort of each stage is logged in the ledger.

1. **Usage-window brake** — statusline block (`references/autopilot/hooks.md` § *Medidor da janela de uso*).
2. **Guard** — copy `scripts/pm-guard.sh` to `.claude/hooks/` and register it as a `PreToolUse` Bash hook in `.claude/settings.local.json` (needs `jq`).
3. **Permissions** — auto mode or `acceptEdits` + allowlist, so a permission prompt doesn't stall a long run. Haiku isn't supported by auto mode, so the autopilot never uses Haiku.
4. **Conductor model** — the conductor does little reasoning; Sonnet is enough (`/model sonnet`).

## Tested

End-to-end on a toy project, with the final skill version:
- break → plan → execute (16 sub-agents, all foreground, depth 2) → verify → secure → ship-prep;
- 12 min, $2.98 at API prices;
- clean tree, ledger `done`, zero questions asked by stage agents.

An earlier run was interrupted twice by the usage limit and resumed with no duplicate commits.

---

← [Mode: /pause and /resume](Mode-pause-resume) · [Model Benchmark →](Model-Benchmark)
