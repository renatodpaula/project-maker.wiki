# Mode: /verify

**When to use:** After `/execute`, for user-facing features. Conducts structured user-acceptance testing.

## What it produces: `SPRINT-NNN-uat.md`, next to the sprint file

A resumable UAT script, one per sprint, saved next to the sprint file (in `--quick`, next to the issue). Survives `/clear` and session restarts — progress is stored in its frontmatter.

## The UAT flow

### Step 0 — Session loading + check active session

Reads the sprint's UAT file if it exists. If there's an active UAT session with pending tests, resumes from where it left off.

### Step 1 — Cold-start smoke test

Before running individual test cases, verifies the environment is actually working:
- App starts without errors
- Auth flow works (if applicable)
- Database connects (if applicable)

If smoke test fails → diagnose → fix → re-verify smoke test before continuing.

### Step 1.5 — Automate first (v3.4)

Before asking you anything, the agent runs every test a machine can check: CLI and HTTP directly; for a web UI, an automated browser (the `playwright-skill` skill or the project's own Playwright) to navigate, fill, click, read the result and take a screenshot. Each one is marked `auto-pass` or recorded as a gap with evidence.

Only **perception** tests are left for you (looks, spacing, tone of error messages), ideally with the screenshot already attached. A UAT that asks a human what a script could check wastes attention and misses what was not tested carefully.

### Step 2 — Run tests one at a time

Presents one test scenario to the user at a time:

```
Test 3/8: User can reset password via email link

Steps:
1. Go to /login
2. Click "Forgot password"
3. Enter email: test@example.com
4. Check email and click the reset link
5. Enter a new password
6. Confirm you can log in with the new password

Expected result: Login succeeds with new password.

→ [pass] / [fail] / [skip]
```

Waits for user response before moving to the next test.

### Step 3 — Gap closure loop

If any test fails:

```
diagnose → fix → re-verify
```

1. **Diagnose** — agent analyzes the failure, checks logs, identifies root cause
2. **Fix** — implements the fix (creates a sub-issue if complex)
3. **Re-verify** — runs the specific failing test again

The loop continues until the test passes or is escalated.

### Step 4 — Close

When all tests pass:
- Updates the UAT file with final status
- Reports pass/fail counts
- Lists any open gaps with severity
- If no open gaps: `/verify` is cleared → `/secure` and `/ship` can proceed

---

## Resumability

UAT state is stored in the UAT file's frontmatter:

```yaml
---
status: in_progress
last_test: 3
session_id: abc123
---
```

Running `/verify` again after a `/clear` or session restart picks up from `last_test`.

---

← [Mode: /execute](Mode-execute) · [Mode: /secure →](Mode-secure)
