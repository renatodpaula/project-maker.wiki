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

**Model Advisor / Routing:** scans each issue's `Model hint`. Issues tagged `Opus/Fable` are dispatched with the model from the routing table (balanced `opus`, max `fable`, econ stays on `sonnet`). Never blocks ([Model Advisor](Harness-Engineering#model-advisor--model-and-effort-per-stage)).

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

For each wave in the sprint, all implementers are dispatched in **one message**. Sub-agents report by notification; the orchestrator waits for each one and never closes the mode with a child pending (**dispatch and wait**, v3.3). There is **no barrier between issues**: each issue's validator starts as soon as its own implementer returns.

**Before delegating an issue (phase gates):** stack and contracts respected, every `Done when` has a sensor in `Tests` (Nyquist), packages checked against the Package Legitimacy Audit, and no wall-clock criteria (a "responds in <2s" is proven by a relative measure, not a `sleep`, because a loaded machine fails a correct test).

For each issue, the loop is:

```
Implementer sub-agent
  → reads issue definition + minimal context
  → writes each new test first and runs it: RED PROOF (command + failing line)
  → implements
  → returns: status, ALL files changed, red proof, gate result, spec deviations

Validator sub-agent (independent, fresh context, no Write/Edit)
  → runs `git status --porcelain` and the diff itself
      a changed file outside the declared list (and outside sibling issues) = gap
  → runs the gate command ITSELF; its exit code is the one that counts
  → checks: Done when × diff, tests prove something, spec/contracts,
            conventions, regressions, stubs
  → verdict: pass | fail | inconclusive, with yes/no criteria and gaps

pass          → the ORCHESTRATOR commits only this issue's files (1 commit per issue)
fail          → implementer retries with the gaps (max 3 attempts; attempt 3 one model tier up)
inconclusive  → the gate broke only because of a sibling issue's half-written file:
                not an attempt; the validator is redispatched when the sibling closes
3 fails       → STUCK → write to STATE.md → ask human
```

**Why the validator runs the gate (v3.4).** Until v3.3 it received the result the implementer reported and a diff limited to the files the implementer declared. An implementer could report a pass that never happened, or change a file and leave it off the list. The reported result is now only a claim to compare against.

**No score.** The 0–100 score with a threshold of 80 is gone. Pass needs every criterion met: gate exit 0, no undeclared file, every `Done when` evidenced, tests that prove the behaviour, no stub, no loosened existing test. One "no" fails the issue.

**End of wave:** `git status --porcelain` must be empty (apart from the living docs the orchestrator writes). A leftover is a file no issue declared: its issue is re-validated; it is neither committed for convenience nor deleted.

**A sub-agent that does not come back, or returns an API error:** the orchestrator watches `git status`/`git log` for a few minutes before redispatching. Files changing means it is alive. Redispatching over a live agent puts two writers on the same files.

**Choosing the implementer:**

| Issue touches | Agent |
|---|---|
| UI components (`.tsx`, `.vue`, `.svelte`) | `component-writer` |
| Server actions, server logic | `action-writer` |
| State/effect hooks | `hook-writer` |
| Schema, migrations, models | `model-writer` |
| API routes, endpoints | `route-writer` |
| External integrations | `integration-writer` |
| Test files | `test-writer` |
| Anything else (CLI, library, script, pipeline, infra, mobile) | `general-purpose`, with the enriched issue as the prompt |

The specialized writers assume a web stack. Outside it the generic agent with the enriched issue does better than a writer carrying another stack's instructions.

**Dispatch (preference order):**
1. **Registered agent** — listed in the Agent tool, either under the plain name (copied into `.claude/agents/` by `/init`) or with the plugin prefix (`project-maker:component-writer`).
2. **Fallback** — read `references/agents/[name].md` from the skill and use it as a generic sub-agent's prompt.

**Explicit dispatch (v3.3):** every Agent call carries `model` and `effort`. An issue with `Model hint: Opus/Fable` gets the model from the routing table; the rest get `model: "sonnet"`, `effort: "high"`. Nothing inherits the session's model. The per-call value wins over the agent's frontmatter.

**Worktree isolation (opt-in, manual mode only):** by default the implementers of a wave share the sprint tree, which the file-collision check makes safe. With `isolation: "worktree"`, each implementer commits in its own worktree and the orchestrator cherry-picks after the validator's pass.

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

Every issue has a `Gate` field with a shell command. An issue only closes when:

1. The **validator** ran the gate command itself (the implementer's reported result is a claim, not evidence)
2. It got exit code **0**
3. It checked `git status` against the declared `Files changed`: an undeclared changed file fails the issue
4. The result is recorded in the issue Summary

Gate failure → fix → max 3 attempts → if still failing → blocker + human intervention.  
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
