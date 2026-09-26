# Mode: /execute

**When to use:** All scopes. Orchestrates implementation of a sprint or issue.

## Arguments

```
/project-maker execute docs/sprints/SPRINT-001-auth.md
/project-maker execute docs/issues/functional/05-auth-service.md   # --quick, isolated issue
```

---

## Execution loop

### Step 0 — Session loading

Reads living docs before any work:
1. `STATE.md` — current session state, blockers, handoff notes
2. `DECISIONS.md` — relevant architectural decisions
3. `KNOWLEDGE.md` — applicable patterns and gotchas
4. `Constitution.md` + `steering/` — base project context

**Model Advisor / Routing:** scans each issue's `Model hint`. If any is `Opus/Fable`: with per-agent model override available, those issues are auto-dispatched with the model from the routing table (balanced `opus`, max `fable`) and the skill just informs it; otherwise it warns the user to consider switching model for those issues. Never blocks ([Model Advisor](Harness-Engineering#model-advisor--model-and-effort-per-stage-measured)).

### Step 1 — Isolated branch

Creates a branch for the sprint:

```bash
git checkout sprint/SPRINT-001-auth 2>/dev/null || git checkout -b sprint/SPRINT-001-auth
```

**Idempotent (v3.2):**
- An existing sprint branch is reused, never recreated.
- Uncommitted planning artifacts are committed first as `docs(SPRINT-NNN): planning`.
- Issues already delivered (✅ in the PRD, or a `feat(SPRINT-NNN/<slug>)` commit) are skipped.
- A dirty diff from an interrupted issue counts as attempt 1.
- Closing the sprint commits the living docs (`chore(SPRINT-NNN): close`), so the tree ends clean.

### Step 2 — Wave-based implementation loop

For each wave in the sprint:

**Parallel issues `[P]`** — spawned as independent sub-agents simultaneously: all implementers of the wave in **one message**, each Agent call with `run_in_background: false` (foreground), then all validators the same way.  
**Sequential issues `[S]`** — run one at a time.

For each issue, the loop is:

```
Implementer sub-agent
  → reads issue definition + minimal context
  → implements
  → returns: status, files changed, gate result, spec deviations

Validator sub-agent (independent, fresh context)
  → reads issue + implementation
  → runs gate command
  → scores: threshold 80, gate 0/1
  → reports: pass / fail + gaps

If fail → implementer tries again (max 3 attempts)
If fail after 3 attempts → STUCK → write to STATE.md → ask human
```

**Dispatch (preference order):**
1. **Registered agent** — if the agent exists in the project's `.claude/agents/` (installed by `/init` Step 4), dispatch via `subagent_type` (e.g. `component-writer`). Frontmatter handles tools and default model.
2. **Fallback** — read `references/agents/[name].md` from the skill and use it as a generic sub-agent's prompt.

**Model Routing:** if the issue has `Model hint: Opus/Fable` and the Agent tool supports a `model` override, pass the model from the routing table's "issue with Model hint" row (balanced `opus`, max `fable`, econ none) for *this issue's* dispatch only. `Sonnet` or no hint → no override, inherits the session default. Applies to both dispatch modes. The per-call override wins over the registered agent's frontmatter `model:`.

### Sub-agent context

Each implementer sub-agent receives only:
- The specific issue definition
- Relevant conventions (Constitution.md, steering/structure.md)
- CONCERNS.md if the issue touches a flagged area
- Specific spec/contract referenced by the issue

Does NOT receive: other issues, full conversation history, full STATE.md, other specs.

### Step 3 — Reassess phase

After all issues in the sprint are complete:
- Reviews spec deviations from all issues
- Updates `DECISIONS.md` if architectural decisions changed
- Updates `KNOWLEDGE.md` with reusable patterns discovered
- Flags issues whose deviations affect other planned work

### Step 4 — Milestone validation gate

Checks Sprint Success Criteria:
- All P0 issues passed their gates
- No open blockers in STATE.md
- No critical spec deviations unresolved

If gate fails → sprint is blocked → write to STATE.md → ask human.

### Step 5 — Close sprint

Updates:
- `PRD.md` with completed issues and their actual outcomes (if it exists — a `--quick` isolated issue without a prior `/break` has no PRD, and one is not created just for this)
- `STATE.md` with handoff note for next session
- Sprint file with completion status

---

## Stuck detection

If the validator rejects the same issue **3 times in a row**, or the implementer tries the same fix **2 times without progress**:

1. **Stop the loop immediately.** Never attempt a 4th/3rd time.
2. Write to `STATE.md` → `Blockers`:
   - Affected issue
   - Detected pattern (e.g., "validator always rejects due to stub in `service.ts`")
   - Last 3 attempts (or 2) with validator gaps
   - Agent's hypothesis
3. Mark issue as `⏸ blocked` in PRD.md and sprint
4. Ask for human intervention with explicit context

Never continue trying with minor variations. Infinite loops consume tokens and mask design problems that only a human can resolve.

---

## Gate Check rule

Every issue has a `Gate` field with a shell command. The agent **cannot** mark an issue as done without:

1. Running the gate command
2. Getting exit code **0**
3. Recording the result in the issue Summary

Gate failure → try to fix → max 3 attempts → if still failing → blocker + human intervention.  
**Never fabricate a "pass".**

---

## Spec Deviations (mandatory reporting)

If during implementation anything differs from the Spec or issue plan — different library, extra file, changed API signature, added dependency — it **must** be recorded in `## Spec Deviations` of the issue Summary:

- What was done differently
- Why (concrete technical reason)
- Impact (affects other issues? contracts? data-model?)

If nothing diverged, write `none` explicitly.

---

← [Mode: /plan](Mode-plan) · [Mode: /verify →](Mode-verify)
