# Harness Engineering

> The model is just the LLM. The harness is everything around it — on-disk state, verification sensors, delegation rules, and gates that make the model's output trustworthy.

These rules are non-negotiable. Every mode follows them.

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

- **Project root:** `STATE.md`, `DECISIONS.md`, `KNOWLEDGE.md`, `PRD.md`, `Spec.md`, `Constitution.md`, `brief.md`, `context.md`, `steering/`.
- **`docs/` (default):** planning artifacts — `docs/research.md`, `docs/data-model.md`, `docs/contracts/`, `docs/sprints/`, `docs/issues/`.
- **Per sprint:** UAT and SECURITY reports sit next to their sprint — `docs/sprints/SPRINT-NNN-uat.md`, `docs/sprints/SPRINT-NNN-SECURITY.md`. In `--quick`, next to the issue.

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

**Target:** <40k tokens of active context. **Reserve:** 160k+ for work, reasoning, and output.

---

## Context Loading Strategy

**Base load (~15k tokens):** Constitution.md, steering/, STATE.md, PRD.md when relevant.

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

When researching, designing, or making any technical decision, follow this strict order. **Never skip steps.**

1. **Codebase** — existing code and conventions already in use
2. **Project docs** — README, docs/, inline comments, steering/
3. **Context7 MCP** (if installed) — resolve library ID and fetch current API
4. **Web search** — official docs, reputable sources, community standards
5. **Flag as uncertain** — "I'm not sure about X, here's my reasoning, but verify"

**Rules:**
- Never jump to step 5 if 1-4 are available
- Step 5 is ALWAYS flagged as uncertain, never presented as fact
- **NEVER assume or fabricate.** If you didn't find an answer, say "I don't know" or "I didn't find documentation for this." Inventing APIs, patterns, or behaviors causes cascading failures in design → tasks → implementation. **Uncertainty is always preferable to fabrication.**

---

## Sub-Agent Delegation

The orchestrator stays lean (<40k tokens). Heavy work runs in isolated sub-agents that start clean. This defeats context rot.

| Activity | Delegate? | Reason |
|---|---|---|
| Research (design, brownfield mapping) | Yes | Large output; only the summary matters for main context |
| Implement an issue | Yes | File reads, edits, and test output consume context |
| Parallel issues `[P]` | Yes (1 sub-agent per issue) | Only way to achieve real parallelism |
| Sequential issues | Yes | Keeps implementation artifacts out of main context |
| Planning, task creation, validation reports | No | Need accumulated context for coherence |
| Tasks in `--quick` mode | No | Overhead doesn't pay off |

**Minimum context each sub-agent receives:**
- The specific issue definition (Description, Scenarios, Done when, Tests, Gate, Files, Patterns)
- Relevant conventions (Constitution.md, steering/structure.md)
- CONCERNS.md if the issue touches a flagged area
- Specific spec/contract referenced by the issue

**Does NOT receive:** other issues' definitions, accumulated conversation history, full STATE.md, other specs.

**What the sub-agent returns:**
- **Status**: Complete | Blocked | Partial
- **Files changed**: list
- **Gate check result**: pass/fail + counts
- **Spec Deviations**: list or `none`
- **Issues found**: friction points

**Registered agents vs. pasted prompts:** the skill's specialized agents (`references/agents/`) carry Claude Code frontmatter (`name`, `tools`, `model`). When installed into the project's `.claude/agents/` (done by `/init` Step 4), they become native subagents: tool restrictions are enforced by the harness (the validator has no Write/Edit — direct file edits are blocked; it keeps Bash to run gate commands, so harden further via project permission rules if needed) and each agent gets a default model. Not installed? Fallback: read the `.md` and use it as the prompt of a generic sub-agent. Prefer the registered agent whenever it exists.

**Foreground dispatch (hard rule, v3.2):** the Agent tool runs sub-agents **in the background by default**. Every sub-agent the skill dispatches uses `run_in_background: false`, and wave parallelism comes from several Agent calls in one message. Never end the turn "waiting for a notification": in headless sessions (`claude -p`) and inside autopilot stage agents, that kills pending sub-agents. The [benchmark](Model-Benchmark) caught an `/execute` losing 5 of them.

**Stage agents (autopilot):** `pm-stage-workhorse` (Sonnet · high) and `pm-stage-reasoning` (Fable · high) carry `model` **and** `effort` in their frontmatter. See [Mode: /autopilot](Mode-autopilot).

**Workflow tool (opt-in only):** if the session has the Workflow tool and the user **explicitly asked** for multi-agent orchestration ("ultracode", "use a workflow"), `/execute` waves can run via `pipeline()` (implementer → validator per issue, no barrier between issues). Never without that opt-in — the plain Agent tool covers the default case. Don't use Workflow for the autopilot: workflow agents lack the Agent tool.

---

## Gate Check 0/1 (external sensor)

Every issue has a `Gate` field with a shell command. The agent **CANNOT** mark an issue as done without:

1. Running the gate command
2. Getting exit code **0**
3. Recording the result in the issue Summary

If gate fails → try to fix → max **3 attempts** → if still failing → write blocker to STATE.md with the error + last hypothesis → ask for human intervention.  
**Never fabricate a "pass".**

---

## Nyquist — every criterion needs a sensor

Every `Done when` criterion needs an **automated test that proves it**. If the test doesn't exist yet, creating the test is the **first sub-task** (Wave 0 of the issue), before implementation.

- The `Tests` field of the issue lists the sensors. Missing sensor = `MISSING — create first`.
- The `Gate` field runs those tests. A gate without a real test behind it is a theater gate.
- Automation-first: if the agent **can** verify via CLI/API, it **must** — human checkpoint confirms *after* automation, never replaces it.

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
- Each sub-agent commits only the files of its own issue.

---

## Skill Integrations

Project Maker coexists with other Claude Code skills. Before specific tasks, check if a companion skill is installed and delegate when available.

| Task | Preferred skill (if installed) | Fallback |
|---|---|---|
| Web research, scraping | `firecrawl` / `firecrawl-search` / `firecrawl-scrape` | WebSearch / WebFetch |
| Up-to-date lib docs | `Context7` MCP | Web search |
| Codebase exploration | `codenavi` | `code-explorer` agent + Grep/Glob |
| Architecture/flow/ER diagrams | `mermaid-studio` | Mermaid inline in markdown |
| Security review | `security-review` | Validator + manual checklist |
| Explicit plan-based work | `claude-mem:make-plan` + `claude-mem:do` | Direct execution |

Show an install recommendation at most **once per session** — not on every command.

---

## Model Advisor — model and effort per stage (measured)

The recommendation is **measured**. A benchmark ran every mode of the skill on a frozen fixture, with blind judges, hidden tests and planted vulnerabilities/bugs (full results: [Model Benchmark](Model-Benchmark)). Model names change, so re-measure with `evals/model-bench/` instead of assuming.

| Stage | econ | balanced (default) | max |
|---|---|---|---|
| discover, init | Sonnet 5 · high | Sonnet 5 · high | init: Opus 5.5 · xhigh |
| spec, plan, execute, verify, secure, ship | Sonnet 5 · high | Sonnet 5 · high | Sonnet 5 · high |
| break | Sonnet 5 · high | Sonnet 5 · high | Fable 5.1 · high |
| issue with `Model hint: Opus/Fable` | no escalation | Opus 5.5 · high | Fable 5.1 · high |
| autopilot `max_stages` / usage-window brake | 12 / 60% | 30 / 80% | 60 / 90% |

Profiles explained (what econ saves, what max buys, cost per project): [Model Benchmark → Cost profiles](Model-Benchmark#cost-profiles--econ-balanced-max).

What drove it:
- Sonnet 5 · high was 1st or 2nd on every stage at the lowest cost.
- **Effort mattered more than the model.** Opus xhigh cost 2–3× more than Opus medium with no consistent gain.
- Opus 5.5 · medium was the fastest but lost fidelity on spec.
- Fable only won break (+3 points at 2.7× the cost).
- Haiku fabricated "done" markers.

**Where it shows up:**
- **Manual mode:** the `Model:` line of the Handoff Block, with the effort, e.g. `Sonnet 5 · effort high (/model sonnet)`.
- **[Autopilot](Mode-autopilot):** the conductor routes by the table on its own.

**Automatic Model Routing (inside `/execute`):** the Agent tool accepts a per-call `model` override. An issue with `Model hint: Opus/Fable` is dispatched with the model from the matching row (balanced `opus`, max `fable`, econ none), so there is no session switching mid-sprint. The per-call override **wins** over the registered agent's frontmatter `model:`.

Rules:
- **Recommend, don't force.** One line in the handoff.
- Cite the per-issue caveat **only** when an issue has `Model hint` ≠ default.
- If the user asks "which model should I run?", answer from the table, including the effort.

---|---|---|
| **Heavy reasoning** | Opus, Fable | Architectural decisions, ambiguous trade-offs, **prompt engineering** (system prompts, agents, DSLs), new domains, hard debugging |
| **Balanced (workhorse)** | Sonnet | Implementing well-specified issues, mechanical refactors, writing tests — the bulk of `/execute` |
| **Fast/cheap** | Haiku | Trivial edits, lookups, formatting |

Per-mode heuristic:

| Mode | Default | Reason |
|---|---|---|
| `/discover`, `/spec` | **Reasoning** | High ambiguity; few tokens, but defines everything downstream |
| `/break` | **Reasoning** | Research + decomposition + issue design is pure reasoning |
| `/plan` | **Sonnet** | Enriches one issue; escalate if architecturally loaded |
| `/execute` | **Sonnet** | Well-specified issues. **Exception:** issues with `Model hint` ≠ Sonnet |
| `/verify`, `/secure` | **Sonnet** | Escalate if the security surface is critical |
| `/ship` | **Sonnet/Haiku** | Mechanical |

**Per-issue exception:** prompt-engineering-heavy issues (system prompts, agent/DSL design) or reasoning-heavy ones (core algorithm, embedded architectural decision) deserve the reasoning tier **even inside `/execute`**. That signal comes from the `Model hint` field `/break` writes into every issue.

**Automatic Model Routing (inside `/execute`):** the Agent tool accepts a per-call `model` override. When available, the per-issue caveat stops being a warning and becomes routing: the orchestrator runs on Sonnet and dispatches sub-agents with the issue's `Model hint` model — no session switching mid-sprint. The per-call override **wins** over the registered agent's frontmatter `model:` — passing `model: opus` to an agent declared with `model: sonnet` works. The session-level recommendation still applies to the **orchestrator** and to modes without sub-agents (`/spec`, `/break`).

Rules:
- **Recommend, don't force.** A short note at the end of the mode. If the user already picked a model, don't repeat.
- Cite the per-issue caveat **only** when an issue has `Model hint` ≠ default.
- Explicit trigger: if the user asks "which model should I run?", apply this heuristic and answer directly.

---

← [Mode: /pause and /resume](Mode-pause-resume) · [Artifacts Reference →](Artifacts-Reference)
