# Harness Engineering

> The model is just the LLM. The harness is everything around it — on-disk state, verification sensors, delegation rules, and gates that make the model's output trustworthy.

Every mode follows these rules. Each one exists because its absence already caused a concrete failure.

---

## Living Docs — separate roles

Three live files with different churn rates and purposes. **Never mix content between them.**

| File | Churn | Purpose | When to update |
|---|---|---|---|
| `STATE.md` | High | Volatile session state — current issue, active blockers, todos, handoff note | End of `/execute`, on `/pause`, whenever a blocker is detected |
| `DECISIONS.md` | Low | Architectural decisions with context/options/reason/consequences. **Append-only — never delete.** | When a new decision is made in /spec, /break, /execute. On reassess if a decision changed. |
| `KNOWLEDGE.md` | Medium | Validated patterns, discovered anti-patterns, gotchas, cross-sprint insights | End of sprint (reassess phase) when something reusable was learned |

**Routing rule:** blockers and current session lessons → `STATE.md`. If a blocker revealed a reusable pattern, move the learning to `KNOWLEDGE.md` when resolved. If the solution involved an architectural decision, also append to `DECISIONS.md`.

---

## Canonical artifact locations

Every artifact has exactly one home — two sessions must never create the same artifact in different directories.

- **Project root:** `STATE.md`, `DECISIONS.md`, `KNOWLEDGE.md`, `PRD.md`, `Constitution.md`, `brief.md`, `steering/`.
- **Specs:** the project spec (`/spec new`) is `Spec.md` at the root, with `context.md` next to it. Each feature (`/spec feature`) gets a folder, `docs/specs/FEAT-NNN-slug/`, with `spec.md` and `context.md` inside (v3.5). A new feature never overwrites `Spec.md` or another feature's spec.
- **Sprints and issues live with the spec that produced them (v3.5).** A spec in a feature folder: `docs/specs/FEAT-NNN-slug/sprints/` and `docs/specs/FEAT-NNN-slug/issues/`. The root `Spec.md`, a PRD backlog, or a single-file feature spec from v3.4 (`docs/specs/FEAT-NNN-slug.md`): `docs/sprints/` and `docs/issues/`. Both layouts live in the same project and nothing already written is moved, so an existing project is never migrated. Sprint numbers are unique across the project, because the branch, the commits and the autopilot ledger use them.
- **`docs/` (default):** project planning artifacts — `docs/research.md`, `docs/data-model.md`, `docs/contracts/`.
- **Per sprint:** UAT and SECURITY reports sit in the same folder as their sprint file — `SPRINT-NNN-uat.md`, `SPRINT-NNN-SECURITY.md`. In `--quick`, next to the issue.

**Existing convention wins:** if the project already keeps these artifacts elsewhere, follow what exists and record the location in `steering/structure.md` (`/init` writes it; every other mode reads it). When in doubt, `ls`/Glob before creating — **never create a second directory for an artifact that already exists**.

---

## Session Loading Order

At the start of every command, before any step:

1. Read `STATE.md` — session state, blockers, handoff notes
2. Read `DECISIONS.md` — relevant architectural decisions
3. Read `KNOWLEDGE.md` — applicable patterns and gotchas
4. Read `Constitution.md` + `steering/` (product, structure, tech) — base load
5. Read `PRD.md` when planning or working on a feature
6. Load `steering/CONCERNS.md` **only if** the active feature/issue touches a file or area listed in it
7. Load specific spec/sprint/issue/contract on-demand — never preemptively

**The project's `CLAUDE.md`** is already in the context of every session and sub-agent. `Constitution.md` and `steering/` do not repeat it, and `/init` leaves a short pointer block in it.

Most of the window stays free for work, reasoning and output. The model cannot count its own tokens, so the practical rule is: load only what the current task consumes, and pass **paths**, not content, to sub-agents.

---

## Context Loading Strategy

**Base load:** Constitution.md, steering/, STATE.md, PRD.md when relevant.

**On-demand load:**
- `references/modes/[mode].md` — only the mode about to run (since v3.1, `SKILL.md` is a lean router; each mode's full playbook lives in `references/modes/` — progressive disclosure)
- `steering/CONCERNS.md` — only when the issue touches a flagged area
- `Spec.md` — only the active feature's spec
- `docs/data-model.md` + `docs/contracts/` — only when planning/implementing data or API work
- `docs/research.md` — only in /plan and /execute of the issue that depends on it
- One issue at a time

**Never load simultaneously:**
- Multiple feature specs
- All contracts at once
- Issues from other epics
- Archived files
- Mode files that won't run in this session

---

## Knowledge Verification Chain

When researching, designing, or making any technical decision, follow this order:

1. **Codebase** — existing code and conventions already in use
2. **Project docs** — README, docs/, inline comments, steering/
3. **Context7 MCP** (if installed) — resolve library ID and fetch current API
4. **Web search** — official docs, reputable sources, community standards
5. **Flag as uncertain** — "I'm not sure about X, here's my reasoning, but verify"

**Rules:**
- Step 5 only applies when 1–4 did not settle it, and it is flagged as uncertain, not presented as fact.
- No answer found: say "I don't know" or "I didn't find documentation for this." An invented API or behaviour contaminates design, issues and implementation in cascade; declared uncertainty costs one question.

---

## Sub-Agent Delegation

The orchestrator stays lean. Heavy work runs in isolated sub-agents that start clean. This defeats context rot.

| Activity | Delegate? | Reason |
|---|---|---|
| Research (design, brownfield mapping) | Yes | Large output; only the summary matters for main context |
| Implement an issue | Yes | File reads, edits, and test output consume context |
| Parallel issues `[P]` | Yes (1 sub-agent per issue) | Only way to achieve real parallelism |
| Sequential issues | Yes | Keeps implementation artifacts out of main context |
| Planning, task creation, validation reports | No | Need accumulated context for coherence |
| `/plan` of a **sprint** | Yes (1 sub-agent per issue, in parallel) | Issues are independent after the one-off external research |
| Tasks in `--quick` mode | No | Overhead doesn't pay off |

**Minimum context each sub-agent receives:**
- The specific issue definition (Description, Scenarios, Done when, Tests, Gate, Files, Patterns)
- Relevant conventions (Constitution.md, steering/structure.md)
- CONCERNS.md if the issue touches a flagged area
- Specific spec/contract referenced by the issue

**Does NOT receive:** other issues' definitions, accumulated conversation history, full STATE.md, other specs.

**What the sub-agent returns:**
- **Status**: Complete | Blocked | Partial
- **Files changed**: every file touched, including lockfiles and config. The validator checks it against `git status`
- **Red proof**: for each new test, the command and the failing line seen before implementing
- **Gate check result**: pass/fail + counts (a claim; the validator re-runs the gate)
- **Spec Deviations**: list or `none`
- **Issues found**: friction points

**Registered agents vs. pasted prompts:** the skill's specialized agents (`references/agents/`) carry Claude Code frontmatter (`name`, `tools`, `model`). With the plugin (v3.4) they are registered in every project as `project-maker:<name>`; without it, `/init` copies them into the project's `.claude/agents/`. Either way they are native subagents: tool restrictions are enforced by the harness (the validator has no Write/Edit; it keeps Bash to run the gate, so harden further with project permission rules if needed). Not registered? Fallback: read the `.md` and use it as the prompt of a generic sub-agent.

**Dispatch and wait (v3.3, replaces "foreground dispatch").** The Agent tool delivers results by notification, and an agent may be in the background even when you did not ask for it.

1. Parallelism = several Agent calls in one message.
2. If the Agent tool's schema has `run_in_background`, pass `false`. If it does not, don't invent the parameter.
3. Wait for each sub-agent's notification before using its result. Count: N dispatched, N received.
4. No closing with a child pending: the Handoff Block and `PM_STAGE_RESULT` only go out after all children returned.
5. **A child that does not come back (v3.4):** before declaring it dead or redispatching, watch the disk (`git log`, `git status`) for a few minutes. Commits or files changing mean it is alive. When giving up on a child, stop it: an abandoned agent keeps spending.

**Explicit dispatch (v3.3).** Every Agent call carries `model` and `effort` from the routing table, even with a registered agent. Without `model`, the generic agent inherits the session's model (a session on Fable would run a whole sprint on Fable); without `effort`, it inherits the dispatcher's. The per-call value wins over the agent's frontmatter.

**Depth.** Maximum chain: session → sub-agent → sub-agent. In the autopilot that is conductor → stage agent → implementer/validator, so the last level explores directly with Grep/Glob/Read instead of delegating.

The probes behind these rules, with the Claude Code version each was checked on, are in the repo at `references/harness-notes.md`.

**Workflow tool (opt-in only):** if the session has the Workflow tool and the user **explicitly asked** for multi-agent orchestration, `/execute` waves can run via `pipeline()`. Never without that opt-in. Don't use Workflow for the autopilot: in the last probe, workflow agents lacked the Agent tool.

---

## Gate Check 0/1 (external sensor)

Every issue has a `Gate` field with a shell command. An issue only closes when:

1. The **validator** ran the gate command itself. The result the implementer reported is a claim, not evidence
2. It got exit code **0**
3. It checked `git status` against the declared `Files changed`. A changed file that was not declared fails the issue
4. The result is recorded in the issue Summary

If the gate fails → fix → max **3 attempts** (the third one model tier up) → if still failing → write a blocker to STATE.md with the error and the last hypothesis → ask for human intervention.  
**Never fabricate a "pass".**

The validator's verdict has no score. Until v3.3 it was a 0–100 number with a threshold of 80, which let one criterion compensate another. Now every criterion must be met, and there is a third verdict, `inconclusive`, for a gate broken only by a sibling issue's half-written file.

---

## Deterministic sensors — `scripts/pm.py`

Added in v3.4. Rules that were prose ("never emit a placeholder", "check that issues in a wave don't collide") are now commands with an exit code. Python standard library only, read-only, run from the project root.

| Command | Checks | Used by |
|---|---|---|
| `pm.py next [--expect "<cmd>"]` | The `Next command` in `STATE.md` has no placeholder, every path in it exists, and a mode that needs a target has one | every mode before the Handoff Block; the autopilot conductor after each stage |
| `pm.py status` | Sprints, issue counts by status, how many are planned, UAT and SECURITY state, and whether the next command is valid | when deciding the next step |
| `pm.py coverage [spec]` | Every `REQ-N` in the spec has an issue whose `Implements` cites it, and no issue cites a requirement that does not exist | `/break` |
| `pm.py waves <sprint.md>` | No two issues of the same wave list the same file, every issue of the sprint is in a wave, wave references match real issue files | `/break`, `/plan` of a sprint |
| `pm.py paths [spec]` (v3.5) | Not a check: prints the layout of that spec (`feature` or `flat`), the folders for its sprints and issues, and the next SPRINT and FEAT numbers | `/spec feature`, `/break` |

Since v3.5 the sensors do not descend into a nested repository (a folder with its own `.git`, such as a clone or worktree kept inside the project). `coverage` on a feature folder counts only that folder's issues.

Since v3.5.1: in the flat layout, where several specs can share `docs/issues/`, `coverage` skips an issue whose `Spec relacionada` names another spec, and an issue that names none covers only requirements that exist in the spec being checked. `waves` and `status` take the issue list from the sprint's `## Issues` section only, so a `.md` mentioned in the notes is not an issue. `status` reads the SECURITY state (`threats_open`) from the yaml block in the file body.

Exit 0 = ok. Exit 1 = the sensor failed, with the reason in one line. Suite: `bash scripts/test-pm.sh`.

---

## Nyquist — every criterion needs a sensor

Every `Done when` criterion needs an **automated test that proves it**. If the test doesn't exist yet, creating the test is the **first sub-task** (Wave 0 of the issue), before implementation.

- The `Tests` field of the issue lists the sensors. Missing sensor = `MISSING — create first`.
- The `Gate` field runs those tests. A gate without a real test behind it is a theater gate.
- **Red proof (v3.4):** a test created in an issue must be seen failing before the implementation; the implementer returns the command and the failing line. A test that never failed proves nothing: it may pass with an empty function.
- Automation-first: if the agent **can** verify via CLI/API, it **must** — human checkpoint confirms *after* automation, never replaces it. This applies to `/verify`: what an automated browser can check does not become a question to the user.

---

## Package Legitimacy Gate (anti-slopsquatting)

Models **hallucinate package names** — 2025 research documents ~20% of AI-generated package references as non-existent names, and attackers register those hallucinated names on purpose (*slopsquatting*). A hallucinated name that passes `npm view` *looks* legitimate: the registry only proves someone registered the name, not that the package does what the AI said.

**Every external package recommendation (npm/pip/cargo/etc.) goes through legitimacy tags.** `/break` generates the `## Package Legitimacy Audit` table in `research.md`; `/execute` respects the tags before installing.

| Tag | Means | Action |
|---|---|---|
| `[OK]` | Verified in registry: exists, consistent downloads, real source repo, maintained | Install normally |
| `[SUS]` | Suspicious: newly registered, few downloads, no repo, name close to popular package | **Human checkpoint** before installing |
| `[ASSUMED]` | Came from web search, not verified directly in registry | **Human checkpoint** — `npm view`/`pip index`/link + confirmation |
| `[SLOP]` | Doesn't exist / high confidence of hallucination or malicious registration | **Blocked.** Never install, never silently substitute |

**Iron rules:**
- Preferred verification: `npm view <pkg>` / `pip index versions <pkg>` / the package's registry page.
- A web search package is **always** `[ASSUMED]`, even if `npm view` works — registry ≠ legitimacy.
- On `[SLOP]`: stop and report. **Never** invent another package name to "fix" it — that just swaps one hallucination for another. Ask for human direction.

---

## Parallel Write Safety (waves)

When `[P]` issues run in parallel in the same wave:
- **Only the orchestrator writes** to `STATE.md`, `PRD.md`, `DECISIONS.md`, `KNOWLEDGE.md`. Sub-agents **return** what changed; the orchestrator serializes the writes. Sub-agents never edit living docs directly (avoids read-modify-write races).
- Issues in the same wave **cannot touch the same source files**. If they collide, they go to different waves or become one issue.
- **Sub-agents do not commit** when they share the tree: the orchestrator commits each issue after the validator's pass, with `git add` limited to that issue's files (1 commit per issue). Exception: an implementer in an opt-in isolated worktree commits there and the orchestrator cherry-picks.

---

## Skill Integrations

Project Maker coexists with other Claude Code skills. Before a task in the table, check if the companion is installed and delegate; otherwise use the fallback.

| Task | Preferred (if installed) | Fallback |
|---|---|---|
| Web research | `firecrawl` | WebSearch / WebFetch |
| Up-to-date lib docs | `Context7` MCP | Web search |
| Codebase exploration | `code-explorer` agent (feature-dev) | native `Explore` agent + Grep/Glob |
| Diagrams | `mermaid-studio` | Mermaid inline in markdown |
| Security review | `security-review` | the checklist in `references/security-template.md` |
| Diff review before the PR | `code-review` | per-issue validator |

Show an install recommendation at most **once per session**.

---

## Model Advisor — model and effort per stage

Default: **Sonnet · high on every stage** (profile `balanced`). The skill uses the aliases `sonnet`, `opus` and `fable`, which Claude Code resolves to the latest version.

The routing comes from a benchmark ([Model Benchmark](Model-Benchmark)). **Read its limits before quoting a number:** one small greenfield fixture, mostly one run per cell, and no control run without the skill.

| Stage | econ | balanced (default) | max |
|---|---|---|---|
| discover, spec, plan, verify, secure, ship | Sonnet · high | Sonnet · high | Sonnet · high |
| init | Sonnet · high | Sonnet · high | Opus · xhigh |
| break | Sonnet · high | Sonnet · high | Fable · high |
| execute (orchestrator, implementers, validator) | Sonnet · high | Sonnet · high | Sonnet · high |
| issue with `Model hint: Opus/Fable` | Sonnet (no escalation) | Opus · high | Fable · high |
| 3rd attempt of an issue (escalation on failure) | one tier up | one tier up | one tier up |
| autopilot `max_stages` / usage-window brake | 12 / 60% | 30 / 80% | 60 / 90% |

Escalation goes `sonnet` → `opus` → `fable`, only on the third attempt of the fix loop. Escalation by hint and by failure were **not measured**: they are cheap insurance, not a result.

Profiles explained (what econ saves, what max buys, cost per project): [Model Benchmark → Cost profiles](Model-Benchmark#cost-profiles--econ-balanced-max).

**Where it shows up:**
- **Manual mode:** the `Model:` line of the Handoff Block, with the effort, e.g. `Sonnet · effort high (/model sonnet)`.
- **[Autopilot](Mode-autopilot):** the conductor routes by the table on its own, passing `model` and `effort` on every call.

**Model Routing inside `/execute`:** an issue with `Model hint: Opus/Fable` is dispatched with the model from the matching row; the rest go out with `model: "sonnet"`. Every call carries `model` and `effort`, so there is no session switching mid-sprint and nothing inherits the session's model.

Rules:
- **Recommend, don't force.** One line in the handoff.
- Cite the per-issue caveat **only** when an issue has `Model hint` ≠ default.
- If the user asks "which model should I run?", answer from the table, including the effort.

---

← [Mode: /pause and /resume](Mode-pause-resume) · [Artifacts Reference →](Artifacts-Reference)
