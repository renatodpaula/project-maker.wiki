# Model Benchmark

> New in **v3.2**. The per-stage model routing is **measured, not guessed**. Harness and raw results live in the repo at `evals/model-bench/`.

Reference run: **2026-09-25/26**, Claude Code **2.1.282**.

## Method

- **Fixture:** an internal link shortener (Node 24, zero dependencies, atomic JSON storage, HTML admin panel, admin token). The "product owner" answers are scripted, so interactive modes can run headless.
- **Golden chain:** discover → init → spec → break → plan → execute, with a snapshot before each stage. Every configuration of a stage starts from the **same** frozen input.
- **Real runs:** each mode runs as `claude -p "/project-maker <mode> …"`, with the skill loaded as a project skill, user hooks/plugins isolated, and the effort set explicitly.
- **Configurations:** Fable 5.1 · high, Opus 5.5 · xhigh, Opus 5.5 · medium, Sonnet 5 · high, Haiku 4.5. The expensive stages used a reduced matrix.
- **Quality:**
  - three **blind judges** per stage for text artifacts: Opus rubric, Fable rubric, and an Opus fidelity auditor hunting fabrication and contradictions;
  - **hidden acceptance tests** for `/execute`;
  - **5 planted vulnerabilities** for `/secure`, hidden in an innocent-looking "refactor" commit with the matching tests deleted;
  - **2 planted bugs** for `/verify`: one only a cold-start smoke test catches, one reported by the user during UAT.
- **Cost:** `total_cost_usd` from the CLI. **Usage window:** `rate_limit_event.five_hour.utilization` from the stream.

## Results

Blind-judge mean on a 0–100 scale · cost at API prices · wall time.

| Stage | Fable 5.1 high | Opus 5.5 xhigh | Opus 5.5 medium | Sonnet 5 high | Haiku 4.5 |
|---|---|---|---|---|---|
| discover | 87 · $1.0 | 79 · $0.64 | 84 · $0.29 | **93** · $0.17 | 65 · $0.07 |
| init | 82 · $2.4 | **95** · $2.16 · 9 min | 88 · $0.87 | 89 · $0.39 | 64 · $0.24 |
| spec | 89 (93 / 85, two runs) · $4.2 | 86 · $3.21 · 14 min | 76 · $1.18 | **91** · $0.91 | 44 · $0.17 |
| break | **91.5** · $8.58 · 19 min | — | 87.4 · $3.98 · **13 min** | 88.5 · $3.20 · 20 min | — |
| plan (simple issue) | — | — | 85.6 · $0.89 | **86.7** · $0.46 | 45.8 |
| plan (hard issue) | 90 · $3.39 | — | 84 · $1.32 | **91** · $0.85 | 54.5 |
| execute (10-issue sprint) | — | — | **88/88** hidden tests · ~$6.6 | **88/88** hidden tests · ~$6.3 | — |
| secure (5 planted vulns) | 5/5 · $3.54 | — | 5/5 · $1.08 | **5/5** · $0.50 | — |
| verify (2 planted bugs) | — | — | 2/2 · $1.15 | **2/2** · $0.50 | — |
| ship (dry-run) | — | — | — | ok · $0.33 | ok · $0.22 |

## What it showed

- **Sonnet 5 · high is 1st or 2nd on every stage** at the lowest cost among the models that got it right. The old rule "Opus/Fable for spec and break" did not hold up.
- **Effort matters more than the model.** Opus 5.5 at xhigh cost 2–3× and took 3–5× longer than at medium, with no consistent quality gain. It only won init, at 5.5× the cost of Sonnet.
- **Opus 5.5 · medium is the fastest**, but it lost fidelity in requirements capture. In the spec it contradicted an explicit user answer and expanded scope. Use it for speed on break/execute, not on spec.
- **Fable 5.1 only won break**, by +3 points at 2.7× the cost. On spec it varied a lot between runs (92.9 and 84.6), with a mean below Sonnet.
- **Haiku fabricates.** In `/plan` it marked "Done when" criteria as met on an issue with no code. It is kept out of every stage that decides or writes code.
- **All models caught the planted security issues and bugs**, including the deleted tests. The difference was cost.

## Routing that came out of it

| Stage | econ | balanced (default) | max |
|---|---|---|---|
| discover, init | Sonnet · high | Sonnet · high | init: Opus 5.5 · xhigh |
| spec, plan, execute, verify, secure, ship | Sonnet · high | Sonnet · high | Sonnet · high |
| break | Sonnet · high | Sonnet · high | Fable 5.1 · high |
| issue with `Model hint: Opus/Fable` | no escalation | Opus 5.5 · high | Fable 5.1 · high |

The profiles apply to manual mode (in the handoff's `Model:` line) and to the [autopilot](Mode-autopilot).

## Consumption

These numbers come from the plan used in the benchmark. There, 1% of the 5-hour window ≈ **$0.33** at API prices.

| Stage (balanced) | Cost | ≈ 5h window |
|---|---|---|
| discover · init | $0.2 · $0.4 | ~1% |
| spec | $0.9 | ~3% |
| break | $3.2 | ~10% |
| plan (10-issue sprint) | ~$1.5–2.6 | ~5–8% |
| execute (10-issue sprint) | ~$6.5 | ~20% |
| verify · secure · ship | $0.3–0.5 each | ~1–1.5% each |
| **3-sprint project, end to end** | **~$33–36** | **≈ one full window** |

The full benchmark used about three 5-hour windows and ~15 points of the weekly quota. Plan any re-run accordingly, with a reduced matrix for break and execute.

## Bug the benchmark caught

The Agent tool runs sub-agents **in the background by default**. In a headless `/execute`, the orchestrator ended its turn "waiting for notifications" and lost 5 background sub-agents, delivering only 2 of 10 issues. v3.2 made **foreground dispatch** a hard rule: `run_in_background: false`, with parallelism coming from several Agent calls in one message. With the fix, the same sprint delivered 7 issues in 8 minutes.

## Re-run it

Model names change. When a new model ships, **re-measure instead of assuming**:

```bash
export PM_BENCH_WORK=/tmp/pm-bench
python3 evals/model-bench/bench.py base     # snapshot 00-base with the skill at HEAD
# run the golden chain and per-stage matrices via run_stage()/run_with_retry()
python3 evals/model-bench/blind.py <stage>  # anonymize candidates for the judges
```

The harness waits out the usage limit by itself: it polls the quota every 10 min and re-runs the stage.

---

← [Mode: /autopilot](Mode-autopilot) · [Harness Engineering →](Harness-Engineering)
