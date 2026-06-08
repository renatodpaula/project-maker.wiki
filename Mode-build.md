# Mode: /build

**When to use:** `--quick` and `--feature` scope. Shortcut that runs `/plan` + `/execute` for a single isolated issue.

## Arguments

```
/project-maker build issues/ISSUE-001-fix-login-button.md
/project-maker build "fix the password validation regex"
```

If given a description instead of a file path, the agent creates a minimal issue inline before executing.

## What it does

1. Reads the issue (or creates it inline)
2. Enriches it with relevant context (quick `/plan`)
3. Executes: implementer → validator loop
4. Reports result

## When to use /build vs /execute

- `/build` — single isolated issue, Small/Medium scope
- `/execute` — full sprint with multiple issues and waves, Large/Complex scope

## Safety valve

Even in `/build`, the agent always starts by listing atomic steps inline. If the list reveals >5 steps or complex dependencies, it stops and recommends creating a proper sprint via `/break` + `/execute`.

---

← [Mode: /ship](Mode-ship) · [Mode: /pause and /resume →](Mode-pause-resume)
