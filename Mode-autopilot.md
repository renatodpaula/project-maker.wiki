# Mode: /autopilot

> Since **v3.2**; dispatch rules revised in v3.3, guard and liveness rules in v3.4. Opt-in — manual mode stays the default.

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
 └─ L1 STAGE AGENT (Agent tool, fresh context, model/effort on every call)
      runs "/project-maker <mode> <target> --autopilot" and returns PM_STAGE_RESULT
      └─ L2 implementer / validator / Explore / diagnose (the existing agents)
```

- **Stage agents are optional (v3.3).** The conductor passes `model` and `effort` on **every** call, taken from the routing table, so a stage runs the same on `pm-stage-workhorse`/`pm-stage-reasoning` or on the generic agent. The per-call value wins over the agent's frontmatter, and nothing inherits your session's model or effort.
- **Dispatch and wait.** A stage's result arrives by notification. The conductor does not validate, advance the cursor or dispatch the next stage without the block in hand. One stage at a time.
- **Why not the Workflow tool?** Workflow agents don't have the Agent tool, so an `/execute` inside them couldn't dispatch implementers/validators. The conductor uses the main session's Agent tool. Maximum chain: conductor → stage agent → implementer/validator; the last level cannot delegate.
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

The conductor **doesn't trust the report**. It checks each block with sensors:
- `scripts/pm.py next --expect "<next>"` exits 0: the `Next command` in `STATE.md` is identical to `next`, has no placeholder, and every path in it exists;
- after `/break`: `pm.py coverage` (every requirement has an issue) and `pm.py waves` (no same-wave file collision, no issue left out of a wave);
- the tree is clean after execute/verify/secure;
- no `NEEDS CLARIFICATION` is left after spec;
- a "done" with a blocking decision is treated as `needs_user`;
- after each `/execute` it runs the project's test command **twice** itself. An intermittent failure the agent did not report becomes a decision for you, not a `done`.

A status table decides what to do with `done` / `needs_user` / `partial` / `blocked` / `failed`.

### A `failed` stage may still be alive (v3.4)

In a real run, a stage reported as `failed` by an API error kept working on the same branch for two hours next to its replacement, and an abandoned grandchild agent ran for 21 hours and ~675k tokens without committing. So:

- **No blind redispatch.** On `failed`, or when a stage is silent past its wait ceiling (planning ~45 min, execute ~150 min), the conductor reads `git log` and `git status` twice, a few minutes apart. Disk changing = alive, keep waiting.
- **Stop before replacing.** If it is stalled, the conductor stops the stage and its children, then redispatches once with a "resume" note.
- **No wait loops.** A stage agent may not `sleep` in a loop waiting for a service, a child or a file; it returns `partial`/`blocked` with an `env` decision, and leaves no background process behind.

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

Push and PR come **only from the conductor**, which builds the commands itself. It never executes a string returned by a sub-agent, and it checks that the branch matches `^sprint/`.

The guard has **two layers** (v3.4). Neither is a sandbox: they stop accidents by an obedient agent, not a determined one.

**Layer 1 — git `pre-push` hook** (`scripts/pm-pre-push.sh`). It runs inside git, so it catches a push whatever launched it: an absolute path to the binary, `python -c`, a Makefile, a `package.json` script. During a run, only a push carrying `PM_CONDUCTOR_PUSH=<run_id>` passes, and never to `main`/`master`. If you push from another terminal while a run is paused, the hook refuses and prints the command with the token.

**Layer 2 — `PreToolUse` guard on Bash** (`scripts/pm-guard.sh`), active only for the conductor's own session, so a stale ledger never blocks manual work:

| Caller | Denied |
|---|---|
| Sub-agent | `git push`, `gh pr create/merge/ready/edit`, write calls to `gh api …/pulls`, any `git merge`, `branch -D`, `update-ref -d`, `reset --hard`, `clean -f`, `stash`, tree-wide `checkout .`/`restore .`, changing `core.hooksPath`, any mention of the conductor token or the `pre-push` hook, and common deploy CLIs (`vercel`, `netlify`, `wrangler`, `fly`, `firebase`, `railway`, `npm publish`, `supabase db push`, `terraform apply`…) |
| Conductor | `gh pr merge`, force-push, `+refspec`, push to `main`/`master` |

It matches commands by position, including `git -C dir push`, `bash -c "…"`, `$(…)`, prefixes (`sudo`, `time`, `env`, `xargs`, `VAR=value`), `then`/`do`/`{`, and the binary by absolute path. Before v3.4, 12 of 19 probe commands got through.

**What is not covered:** a deploy fired from inside a project script (`make deploy`, a custom script). Only the Stage Contract rule covers it. The deploy CLI list is the common ones, not all of them.

Test suite: `bash scripts/test-pm-guard.sh`, 77 cases, including the `pre-push` hook against a real repository.

**Consent doesn't cross sessions.** `autopilot resume` in a new session re-confirms the push/PR policy.

## Resuming

State lives in `.pm-autopilot/ledger.md`, excluded from git through `.git/info/exclude`. It holds the cursor, the in-flight stage, planned sprints, a decision inbox and a per-stage log. The conductor re-reads it on every iteration, so `/clear`, auto-compaction or a usage-limit cut lose nothing:

```
/project-maker autopilot resume
```

`/execute` is idempotent: it reuses the sprint branch, skips issues already committed, and counts a dirty diff as attempt 1.

## Usage-window brake (optional)

Claude Code gives your **statusline** the plan usage (`rate_limits.five_hour.used_percentage`, `resets_at`). Add the block from `references/autopilot/hooks.md` to your statusline script and it writes `~/.claude/pm-usage.json`. Before each stage, the conductor reads it and **pauses before exhausting the window**, telling you the reset time, instead of a stage dying mid-way. The pause threshold depends on the profile: econ 60% · balanced 80% · max 90%. Readings older than 15 min are ignored.

## Setup checklist

1. **Guard, layer 2.** Already registered when the skill loads as a plugin (see [Installation](Installation)); needs `jq`. Otherwise copy `scripts/pm-guard.sh` to `.claude/hooks/` and register it as a `PreToolUse` Bash hook in `.claude/settings.local.json`.
2. **Guard, layer 1, per project.** Install the `pre-push` hook if the repo has none:
   ```bash
   h="$(git rev-parse --git-path hooks)/pre-push"; [ -e "$h" ] || { cp ~/.claude/skills/project-maker/scripts/pm-pre-push.sh "$h" && chmod +x "$h"; }
   ```
3. **Usage-window brake** — statusline block (`references/autopilot/hooks.md` § *Medidor da janela de uso*).
4. **Permissions** — auto mode or `acceptEdits` + allowlist, so a permission prompt doesn't stall a long run. Avoid `bypassPermissions` outside a sandbox.
5. **Conductor model** — the conductor does little reasoning; Sonnet is enough (`/model sonnet`).

The stage agents and the effort gate of v3.2.1 are gone: since v3.3 the conductor passes `model` and `effort` on every call, so there is nothing to install or confirm.

## Tested

End-to-end on a toy project, with the final skill version:
- break → plan → execute (16 sub-agents, depth 2) → verify → secure → ship-prep;
- 12 min, $2.98 at API prices;
- clean tree, ledger `done`, zero questions asked by stage agents.

An earlier run was interrupted twice by the usage limit and resumed with no duplicate commits.

That end-to-end run was on **v3.2**. The v3.3 and v3.4 rules were checked with harness probes and the script suites, not with a new end-to-end run.

---

← [Mode: /pause and /resume](Mode-pause-resume) · [Model Benchmark →](Model-Benchmark)
