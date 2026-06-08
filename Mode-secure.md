# Mode: /secure

**When to use:** After `/execute`, when the sprint touches authentication, user data, or external input. Blocks `/ship` if threats are open.

## What it produces: `SECURITY.md`

Security gate report for the sprint diff. Generated from `references/security-template.md`.

## The security flow

### Step 1 — Scope

Determines the diff to review:

```bash
git diff main...sprint/SPRINT-001-auth
```

### Step 2 — Delegate or checklist

If the `security-review` skill is installed → delegates to it.  
Otherwise → runs a manual checklist covering:

- Authentication and authorization logic
- Input validation and sanitization
- SQL/NoSQL injection vectors
- XSS attack surfaces
- Sensitive data exposure (tokens, PII in logs)
- Dependency vulnerabilities
- Rate limiting and abuse vectors
- Cryptography usage

### Step 3 — Record

Writes findings to `SECURITY.md`:

```markdown
## Findings

| Severity | Location | Issue | Status |
|---|---|---|---|
| HIGH | src/auth/service.ts:45 | JWT secret read from env without validation | open |
| LOW | src/api/users.ts:120 | User ID exposed in error message | resolved |
```

### Step 4 — Verdict

- **PASS** — no open HIGH or CRITICAL findings → `/ship` is unblocked
- **BLOCKED** — open HIGH or CRITICAL findings → `/ship` is blocked until resolved

The verdict is written to `SECURITY.md` and to `STATE.md`.

---

## Closing loop rule

`/ship` checks `SECURITY.md` before creating the PR. If the verdict is BLOCKED, it refuses to proceed.

---

← [Mode: /verify](Mode-verify) · [Mode: /ship →](Mode-ship)
