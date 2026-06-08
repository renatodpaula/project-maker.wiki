# Mode: /pause and /resume

Cross-session continuity — saves and restores work state via `STATE.md`.

---

## /pause

**When to use:** Anytime you need to stop mid-sprint and continue in a future session.

### What it does

Takes a snapshot of current session state and writes it to `STATE.md`:

```markdown
## Current Session

**Active sprint:** SPRINT-001-auth  
**Active issue:** ISSUE-003-user-service  
**Status:** in_progress

## Completed this session
- ISSUE-001 ✅ DB schema migration
- ISSUE-002 ✅ Environment config

## Blockers
- None

## Next step
Continue from ISSUE-003. The user service skeleton is created; 
needs the password hashing logic in `hashPassword()`.

## Handoff note
Remember to run `npm run migrate` before testing — migration was added in ISSUE-001.
```

### When STATE.md is updated automatically

`/pause` is the explicit command, but STATE.md is also updated automatically:
- At the end of every `/execute` and `/build`
- When a blocker is detected
- When a critical decision is made

---

## /resume

**When to use:** Start of a new session to continue work from where you left off.

### What it does

1. Reads `STATE.md` — loads current session state, blockers, handoff notes
2. Reads `DECISIONS.md` — loads architectural context
3. Reads `KNOWLEDGE.md` — loads applicable patterns
4. Reads `Constitution.md` + `steering/` — base project context
5. Reports to the user: what was completed, what's next, any open blockers

This is also the **Session Loading Order** that runs at the start of every command — `/resume` just makes it explicit and presents a summary.

---

← [Mode: /build](Mode-build) · [Harness Engineering →](Harness-Engineering)
