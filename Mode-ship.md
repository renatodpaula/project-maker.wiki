# Mode: /ship

**When to use:** After `/execute` (and `/verify` + `/secure` when applicable). Creates the pull request.

## Arguments

```
/project-maker ship docs/sprints/SPRINT-001-auth.md
```

## The ship flow

### Step 1 — Preflight gate (blocks if any item fails)

Checks before creating the PR:

| Check | Condition |
|---|---|
| Milestone gate | Sprint passed the gate in `/execute` |
| UAT | `/verify` has no open gaps (or was not required for this scope) |
| Security | `/secure` verdict is PASS (or was not required for this scope) |
| Branch | Sprint branch exists and is ahead of base |
| Clean working tree | No uncommitted changes |

If any check fails → stops with a clear error message pointing to what needs to be resolved.

### Step 2 — Push

```bash
git push origin sprint/SPRINT-001-auth --set-upstream
```

If the push is refused by the `pm-pre-push` hook, there is an autopilot run active or paused in this project. The hook's message carries the command with the run token; it is used only after you confirm the push.

### Step 3 — Build PR body

Assembles a rich PR body from sprint artifacts:

- **Summary** — Sprint Goal
- **What changed** — list of completed issues with their outcomes
- **Spec Deviations** — aggregated from all issue summaries
- **Test coverage** — gate results summary
- **UAT results** — from `SPRINT-NNN-uat.md`, next to the sprint (if exists)
- **Security** — from the `SPRINT-NNN-SECURITY.md` verdict, next to the sprint (if exists)
- **Decisions made** — relevant entries from `DECISIONS.md`

Uses `references/pr-body-template.md` as the base structure.

### Step 4 — Create PR

```bash
gh pr create \
  --title "feat: SPRINT-001 — Auth service" \
  --body "$(cat pr-body.md)" \
  --base main \
  --head sprint/SPRINT-001-auth
```

`--base` is `main`, or the branch of the sprint this one depends on when that PR is not merged yet (stacked PRs).

### Step 5 — Review and tracking

- Posts PR URL to the conversation
- Updates `STATE.md` with PR URL and status
- Updates `PRD.md` sprint entry with PR link

### Fallback: no remote

If no git remote is configured, `/ship` produces:
- A ready-to-paste PR body in the conversation
- Instructions to push and open the PR manually

---

← [Mode: /secure](Mode-secure) · [Mode: /build →](Mode-build)
