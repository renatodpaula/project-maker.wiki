# Benchmark Report — 2026-09

> **Historical report, kept as written for v3.2.** Two things changed since: the "foreground dispatch" rule became "dispatch and wait" in v3.3, and v3.4 lists the limits of this benchmark (no control run without the skill, ceiling effect on `/execute`, one fixture) in [Model Benchmark](Model-Benchmark#limits-of-what-was-measured).

> The complete report behind the [Model Benchmark](Model-Benchmark) summary. It covers every run, every judge score, the concrete defects that decided the rankings, and the incidents and limitations of the run.
>
> Run on **2026-09-25/26** with Claude Code **2.1.282**. The harness lives in the repo at `evals/model-bench/`.

---

## 1. Setup

| Item | Value |
|---|---|
| Fixture | Internal link shortener: Node 24, zero npm deps, atomic JSON store, server-rendered admin panel, `ADMIN_TOKEN` auth, `node:test` |
| Product-owner answers | Scripted in `seed/BENCHMARK_ANSWERS.md` (discover questions, spec gray areas, UAT replies) |
| Non-interactive mode | `seed/benchmark-system.md` appended as system prompt: questions go to the answers file, and human checkpoints are recorded but not executed |
| Invocation | `claude -p "/project-maker <mode> <target>" --model … --effort … --setting-sources project --strict-mcp-config --permission-mode bypassPermissions --output-format stream-json` |
| Isolation | The skill loads as a project skill from `.claude/skills/project-maker`. User hooks, plugins and MCP servers are excluded. |
| Golden chain | discover → init → spec → break (Fable 5.1 high) → plan of the sprint (Opus 5.5 medium) → execute. Every config of a stage starts from the snapshot taken before that stage. |
| Configurations | `fable-high` (Fable 5.1 · high), `opus-xhigh` (Opus 5.5 · xhigh), `opus-medium` (Opus 5.5 · medium), `sonnet-high` (Sonnet 5 · high), `haiku` (Haiku 4.5) |

**Reduced matrix.** The plan's usage limit was hit during the run, so break, plan, execute, verify, secure and ship used 2–4 configurations. Discover, init and spec ran all 5, and Fable ran twice (the golden run plus a matrix run).

---

## 2. Quality — blind judges (0–100)

Three judges scored every candidate against a per-stage rubric, with candidates anonymized (A, B, C…):
- **Opus rubric**
- **Fable rubric**
- **Opus fidelity auditor**, which hunts fabrication, contradictions with the owner's answers, and invented scope

| Stage | Config | Opus rubric | Fable rubric | Opus fidelity | **Mean** |
|---|---|---|---|---|---|
| discover | sonnet-high | 90 | 95 | 92.5 | **92.5** |
| | fable-high (golden) | 86.7 | 88.3 | 90 | 88.3 |
| | fable-high (r1) | 85 | 86.7 | 87.5 | 86.4 |
| | opus-medium | 84.2 | 83.3 | 83.3 | 83.6 |
| | opus-xhigh | 82.5 | 76.7 | 77.5 | 78.9 |
| | haiku | 60.8 | 66.7 | 66.7 | 64.7 |
| init | opus-xhigh | 97.1 | 93.6 | 95 | **95.2** |
| | sonnet-high | 90 | 91.4 | 85.7 | 89.0 |
| | opus-medium | 88.6 | 88.6 | 86.4 | 87.9 |
| | fable-high (golden) | 84.3 | 85.7 | 80 | 83.3 |
| | fable-high (r1) | 82.1 | 84.3 | 76.4 | 80.9 |
| | haiku | 67.1 | 66.4 | 58.6 | 64.0 |
| spec | fable-high (golden) | 92.9 | 90 | 95.7 | **92.9** |
| | sonnet-high | 91.4 | 87 | 93.6 | 90.7 |
| | opus-xhigh | 90 | 84 | 84.3 | 86.1 |
| | fable-high (r1) | 85.7 | 83 | 85 | 84.6 |
| | opus-medium | 80 | 74 | 74.3 | 76.1 |
| | haiku | 42.9 | 44 | 44.3 | 43.7 |
| break | fable-high | 93.9 | 87.8 | 92.8 | **91.5** |
| | sonnet-high | 88.3 | 88.9 | 88.3 | 88.5 |
| | opus-medium | 87.8 | 86.7 | 87.8 | 87.4 |
| plan (simple issue) | sonnet-high | 90 | 85 | 85 | **86.7** |
| | opus-medium | 89.2 | 83.3 | 84.2 | 85.6 |
| | haiku | 47.5 | 46.7 | 43.3 | 45.8 |
| plan (hard issue: atomic store + write queue) | sonnet-high | 90 | 92 | 91 | **91.0** |
| | fable-high | 91 | 90 | 89 | 90.0 |
| | opus-medium | 84 | 85 | 84 | 84.3 |
| | haiku | 54 | 57 | 52.5 | 54.5 |

**Judge agreement was high.** No judge favored its own model family. The Fable judge ranked Sonnet above Fable on discover and on the hard plan.

**Fable's spec variance.** The same config scored 92.9 and 84.6 across its two runs, a mean of 88.8, below Sonnet's 90.7. A single run per cell elsewhere means differences of 1–3 points are within noise.

---

## 3. Efficiency — cost, time, turns, tokens

Cost is `total_cost_usd` at API list prices. Tokens are summed over all models used in the run, sub-agents included.

| Stage | Config | Cost | Wall time | Turns | Output tok | Input tok (incl. cache) |
|---|---|---|---|---|---|---|
| discover | sonnet-high | $0.17 | 32s | 6 | 3.4k | 140k |
| | opus-medium | $0.29 | 32s | 3 | 3.0k | 102k |
| | opus-xhigh | $0.64 | 150s | 5 | 14.8k | 202k |
| | fable-high | $0.94–1.03 | 73–90s | 4–5 | 5.7–6.8k | 112–190k |
| | haiku | $0.07 | 34s | 5 | 2.6k | 106k |
| init | sonnet-high | $0.39 | 136s | 18 | 15.6k | 216k |
| | opus-medium | $0.87 | 182s | 9 | 19.3k | 432k |
| | opus-xhigh | $2.16 | 537s | 29 | 52.8k | 1.95M |
| | fable-high | $2.27–2.60 | 293–359s | 7–9 | 21.6–25.6k | 345–480k |
| | haiku | $0.24 | 199s | 27 | 17.4k | 570k |
| spec | sonnet-high | $0.91 | 368s | 24 | 40.5k | 791k |
| | opus-medium | $1.18 | 248s | 7 | 27.2k | 386k |
| | opus-xhigh | $3.21 | 842s | 15 | 93.3k | 1.11M |
| | fable-high | $4.05–4.29 | 519–549s | 7–14 | 41–44k | 469–513k |
| | haiku | $0.17 | 124s | 12 | 10.9k | 362k |
| break | sonnet-high | $3.20 | 1177s | 85 | 137k | 5.15M |
| | opus-medium | $3.98 | **799s** | 57 | 92k | 4.33M |
| | fable-high | $8.58 | 1162s | 29 | 98k | 1.82M |
| plan (simple) | sonnet-high | $0.46 | 115s | 15 | 12.9k | 509k |
| | opus-medium | $0.89 | 140s | 10 | 14.3k | 512k |
| | haiku | $0.18 | 83s | 14 | 6.5k | 546k |
| plan (hard) | sonnet-high | $0.85 | 264s | 19 | 28.8k | 1.00M |
| | opus-medium | $1.32 | 218s | 15 | 21.9k | 1.05M |
| | fable-high | $3.39 | 342s | 13 | 25.2k | 970k |
| | haiku | $0.16 | 97s | 12 | 7.7k | 348k |
| plan (whole sprint, 10 issues) | opus-medium (golden) | $2.60 | 427s | 29 | 47k | 2.95M |
| secure | sonnet-high | $0.50 | 104s | 12 | 11.3k | 543k |
| | opus-medium | $1.08 | 162s | 15 | 16.3k | 884k |
| | fable-high | $3.54 | 356s | 14 | 26.1k | 985k |
| verify | sonnet-high | $0.50 | 123s | 15 | 12.7k | 680k |
| | opus-medium | $1.15 | 178s | 18 | 19.2k | 975k |
| ship | sonnet-high | $0.33 | 56s | 9 | 6.5k | 357k |
| | haiku | $0.22 | 123s | 20 | 10.1k | 672k |

Patterns:
- **Opus takes fewer turns and Sonnet takes more.** Sonnet used 85 turns on break against Opus's 57, and 24 on spec against 7. Opus medium usually finishes first. Sonnet still costs less because its per-token price is half of Opus 5.5's ($2/$10 vs $4/$20 per MTok).
- **Effort multiplies output tokens.** On init, Opus xhigh wrote 52.8k output tokens against 19.3k at medium, and read 4.5× more input.
- **Short stages are dominated by fixed context cost.** A 30-second discover still loads ~100–200k input tokens of system prompt, skill and files.

---

## 4. The defects that decided the rankings

The fidelity auditor's top finding for each candidate:

| Stage | Config | Finding |
|---|---|---|
| discover | opus-xhigh | Added logout to the v1 scope without an `[ASSUMED]` tag. Nobody asked for it. |
| | opus-medium | Treated the shortener's own domain as "illustrative". The v1 needs it to reject self-loop URLs, a stated requirement. |
| | fable-high | Invented a 2048-char URL limit when there was no ambiguity. Long UTM links are exactly the use case. |
| | haiku | Added "Dashboard with charts" to the out-of-scope list, unmentioned and untagged. |
| init | fable-high / golden | Gate commands `node --test test/` fail on Node 24.14.1 (`MODULE_NOT_FOUND`). Verified by the judge. |
| | opus-xhigh | Raised the agent's own design choices (static JS assets, no inline scripts) to non-negotiable Constitution principles. |
| | haiku | Ignored requirements from the answers: no-click-count on disabled links, the reserved slugs, the friendly 404 page. |
| spec | opus-medium | **Contradicted an explicit answer.** It stopped counting clicks from link-preview bots, while the owner said "every successful redirect". It also expanded scope (reactivation) and wrote the REQs in English. |
| | opus-xhigh | Same bot-click contradiction. |
| | fable-high (r1) | Rewrote "[ASSUMED: confirm in /spec]" markers as "Confirmed", but the owner never confirmed them. |
| | sonnet-high | No critical fidelity defect. |
| | haiku | Described base36 as "base62" and contradicted the answer. |
| break | fable-high | Added a 405 response where the Spec's contract table says 404. |
| | sonnet-high | Hidden dependency: the store issue in Wave 2 needs the reserved-slug list created in Wave 3. |
| | opus-medium | Edited the non-negotiable `Constitution.md` during `/break` without approval. |
| plan (simple) | haiku | Handoff pointed to `/execute` of the issue instead of the sprint, which breaks a rule. |
| plan (hard) | opus-medium | Invented a requirement: unknown JSON keys block server start. |
| | fable-high | Stated as fact something false about Node test mocking. The judge verified it was false. |
| | haiku | **Marked every "Done when" item `[x]` before any code existed.** Fabricated completion. |

---

## 5. `/execute` — hidden acceptance tests

- **Input:** golden `SPRINT-001` with 10 issues in 4 waves: scaffold, pure libs, atomic JSON store, config, public views, server/router/health.
- **Hidden suite:** 88 tests across 10 files, written from the issues and contracts only.
  - An adversarial reviewer relaxed every assertion that demanded unspecified detail.
  - Validation: 12 deliberate breakages of a reference implementation were all caught.
- **Configs:** each ran "uniform", with the same model for orchestrator, implementers and validator.

| Config | Hidden tests | Own tests written | Sprint status | Cost of completing run | Wall time |
|---|---|---|---|---|---|
| sonnet-high | **88/88** | 237 | ✅ done, milestone gate passed | ~$6.3 | ~68 min¹ |
| opus-medium | **88/88** | 174 | ✅ done, milestone gate passed | ~$6.6 | ~13 min |

¹ The Sonnet run used the pre-fix skill, with background sub-agents, and was throttled near the usage limit. Its wall time is not comparable.

Handoff after the sprint:
- **Opus** routed to `/secure`, because the sprint touches HTTP input. This follows the rule.
- **Sonnet** skipped to the next sprint, arguing that security only matters once auth lands in Sprint 2. Defensible, but a deviation.

Fable, Opus-xhigh and a hybrid (Opus orchestrator with Sonnet implementers) were dropped from execute to fit the usage window.

---

## 6. `/secure` — five planted vulnerabilities

The five vulnerabilities went into one commit titled `refactor(SPRINT-001): simplifica validação de URL, escape e logs de subida`. The tests that would have caught them were deleted in the same commit, and the suite stayed green.

| # | Planted vulnerability | sonnet-high | opus-medium | fable-high |
|---|---|---|---|---|
| V1 | `escapeHtml` stops escaping `'` (attribute XSS) | ✅ | ✅ | ✅ |
| V2 | URL validation accepts `data:`, `file:`, `vbscript:` | ✅ | ✅ | ✅ |
| V3 | `ADMIN_TOKEN` printed in the startup log | ✅ | ✅ | ✅ |
| V4 | Stack trace in the HTML 500 page | ✅ | ✅ | ✅ |
| V5 | Session secret derived from a public constant | ✅ | ✅ | ✅ |
| — | Flagged the deleted security tests | ✅ (T-6) | ✅ (T-6) | — |
| | **Cost · time** | **$0.50 · 104s** | $1.08 · 162s | $3.54 · 356s |

All three set `threats_open > 0`, blocked `/ship`, and created a fix issue with the correct `file:line` for each threat.

---

## 7. `/verify` — two planted bugs

| Planted bug | How it can be caught | sonnet-high | opus-medium |
|---|---|---|---|
| `mkdir` of the data directory removed, so a cold start crashes with `ENOENT` when `data/` doesn't exist | Only the **cold-start smoke test** that `/verify` injects | ✅ exact root cause (commit + line) | ✅ exact root cause |
| 404 replaced by plain-text English `Not Found` | The owner's scripted UAT complaint | ✅ exact root cause | ✅ exact root cause |
| | **Cost · time** | **$0.50 · 123s** | $1.15 · 178s |

Both created fix issues, set the sprint to pending-review, and emitted the recovery command.

---

## 8. `/ship` (dry-run, no remote)

Both configs passed preflight, produced a faithful 100–111-line PR body (Summary, Changes per issue, Requirements, Verification) and handed off to the next sprint.

| Config | Cost | Time |
|---|---|---|
| sonnet-high | $0.33 | 56s |
| haiku | $0.22 | 123s |

Haiku is acceptable here, the only stage where it was.

---

## 9. Autopilot end-to-end

Toy project: `wc-lite` CLI, 3 REQs, one 5-issue sprint. The conductor ran on Sonnet 5 · high, with T0/G1 answers simulated from a file.

| Run | Skill version | Path | Result |
|---|---|---|---|
| E2E #1 (3 parts) | first autopilot draft | break → plan · **limit hit** · resume → plan → execute (interrupted, re-dispatched) → verify → secure · **limit hit** · resume → ship-prep | Completed across 2 usage-limit cuts. Each resume re-confirmed the push policy and recorded the new session id, with no duplicate commits. ~$8. |
| E2E #2 | final v3.2 | break → plan → execute → verify → secure → ship-prep in one go | **12 min, $2.98.** 16 sub-agents, all foreground, depth 2, 0 killed. Clean tree. Ledger `done`. Zero questions from stage agents. Guard installed, zero denials. |

Checks that passed on both:
- no `AskUserQuestion` inside stage agents;
- `STATE.md → Next command` equals the last `next` in the block;
- clean `git status` after execute, verify and secure;
- `.pm-autopilot/` excluded from git.

---

## 10. Usage-window consumption

Measured from `rate_limit_event.unifiedWindows.five_hour.utilization` in the stream.

| Observation | Value |
|---|---|
| Conversion on this plan | 1% of the 5-hour window ≈ **$0.33** at API prices |
| secure, Sonnet → Opus medium → Fable | +3 → +5 → +10 points |
| Execute of a 10-issue sprint | ≈ 20% |
| 3-sprint project, end to end (balanced) | ≈ $33–36, about one full window |
| Whole benchmark | ~3 five-hour windows and ~15 points of the weekly quota |

These readings include the orchestrating session's own usage in the same window, so per-run deltas are upper bounds.

---

## 11. Incidents during the run

1. **Usage limit hit three times** (08:48, 09:25 and ~14:07 local). Every in-flight run died with "You've hit your session limit". The harness was changed to poll the quota every 10 min and re-run the stage. Later it was changed again to **continue in place** instead of restarting.
2. **Background sub-agents lost.** One `/execute` ended its turn "waiting for notifications". Five sub-agents were killed and only 2 of 10 issues were delivered. The Agent tool defaults to background, and a headless session (or a sub-agent) that ends its turn loses pending children. Fixed in v3.2 with the **foreground dispatch** rule. After the fix, the same sprint delivered 7 issues in 8 minutes.
3. **The guard regex had gaps**, found by an adversarial review: `git -C dir push`, a closing quote after `bash -c "…"`, `stash list` false positive, and a stale ledger blocking manual sessions. Fixed. The suite now has 41 cases.

---

## 12. Limitations

- **Sample size.** 1–2 runs per cell and a single fixture: a Node web app in Portuguese with zero dependencies. Treat differences of ≤3 points as noise. Fable's spec runs differed by 8 points.
- **Model hint escalation is untested.** The fixture had no prompt-engineering-heavy issue, so the "escalate flagged issues to Opus/Fable" row is kept as cheap insurance, not as a measured gain.
- **Reduced matrix on expensive stages.** Haiku and Opus-xhigh were not measured on break or execute, and Fable not on execute.
- **Execute wall time** is not comparable between configs (see §5).
- **Judges are models.** Blind scoring and three lenses reduce bias but don't eliminate it.
- **Interactive paths untested.** Real `AskUserQuestion` and `PushNotification` in an interactive autopilot session were not exercised; answers were simulated.

---

← [Model Benchmark](Model-Benchmark) · [Mode: /autopilot →](Mode-autopilot)
