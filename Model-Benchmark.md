# Model Benchmark

> The per-stage model routing comes from measurements, with the limits listed right below. Harness and raw results live in the repo at `evals/model-bench/`. **Full report** (every run, per-judge scores, defects, incidents, limitations): [Benchmark Report 2026-09](Benchmark-Report-2026-09).

Reference run: **2026-09-25/26**, Claude Code **2.1.282**.

## Limits of what was measured

Read this before quoting any number on this page.

- **No control run.** No run has measured the same input **without** the skill. The numbers compare models *inside* the skill; they do not show that the skill beats a plain Claude Code session in plan mode. v3.4 added a `baseline` command for this (below). **It has not been run.**
- **Ceiling effect on `/execute`.** Both models measured scored 88/88 on the hidden tests, so the suite does not separate them, and probably would not separate the control either.
- **One fixture:** a small greenfield Node project with zero dependencies, no database and no UI framework. Nothing here covers brownfield, a framework-heavy front end, or a monorepo.
- **One run per cell** in most of the matrix. The LLM judges disagreed by up to 11 points on the same artifact, and the same model moved 6 points between rounds. A gap under ~5 points is noise.
- **Judges from the same model family** as the candidates.
- **Versions:** measured on Fable 5.1, Opus 5.5, Sonnet 5/5.5 and Haiku 4.5. Fable 5.2 and Haiku 5.5 have configs in `bench.py` and no run. The skill's aliases resolve to newer versions that inherit the profile by analogy.

### The control, ready to run

```bash
# src = the golden snapshot right before /execute (spec, data-model, contracts, sprint, enriched issues)
python3 evals/model-bench/bench.py baseline --src "$PM_BENCH_WORK/golden/plan-golden/work" \
  --arg docs/sprints/SPRINT-001-<slug>.md --configs sonnet55-high --reps 2
python3 evals/model-bench/bench.py hidden --src <workdir of an execute with the skill>
```

Same input, same hidden suite, a plain session with the skill removed. It costs about one `/execute` per repetition. If the control ties on correctness for a fraction of the cost, the implementer → validator loop does not pay for itself **on this fixture**, which would be a result, not a defect of the test.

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

## Cost profiles — econ, balanced, max

A **profile** is not Claude Code's effort level (low … max). It sets three things:
1. the model and effort for each stage (table above);
2. whether issues tagged `Model hint: Opus/Fable` escalate to a stronger model;
3. the [autopilot](Mode-autopilot)'s consumption brakes.

| | **econ** | **balanced** (default) | **max** |
|---|---|---|---|
| Model per stage | Sonnet 5 · high everywhere | Sonnet 5 · high everywhere | Sonnet 5 · high, but **Fable 5.1 on break** and **Opus 5.5 xhigh on init** |
| Issue with `Model hint: Opus/Fable` | not escalated (stays on Sonnet) | Opus 5.5 · high | Fable 5.1 · high |
| Autopilot pauses when the 5h window passes | **60%** | 80% | 90% |
| Autopilot max stages per run | 12 (~1 sprint) | 30 | 60 |
| 3-sprint project, end to end | ~$33, 1 window split in 2 blocks | ~$33–36, ~1 window | ~$40–43, ~1.2 windows |

**econ and balanced use the same model.** The benchmark found no cheaper model worth using: Haiku broke the skill's rules and fabricated progress. So econ doesn't save by using a weaker model. It saves in three ways:
- it never escalates hard issues to Opus;
- it pauses earlier (60%), leaving headroom in the window for your other work;
- it caps each autopilot run at about one sprint.

**balanced** is the recommendation: top quality at the lowest measured cost. It escalates to Opus only for the rare issues flagged as hard (system prompts, agents, core algorithms).

**max** spends where the benchmark measured a gain, and the gain is small:
- break on Fable: +3 points at 2.7× the cost (~$8.6 vs $3.2);
- init on Opus xhigh: 95 vs 89 at ~5× the cost;
- about +$7 per project in total.

Executing one sprint costs ~20% of the window on **any** profile, because execute runs on Sonnet in all three.

**Where you pick it:**
- **Autopilot:** `/project-maker autopilot --profile econ|balanced|max`. Without the flag, the T0 screen asks.
- **Manual mode:** the Handoff Block's `Model:` line always follows balanced. For max, switch the model yourself before `/break` (`/model fable`, `/effort high`).

**Rule of thumb:**
- **balanced** day to day;
- **econ** when the window is tight, or when you want headroom for other work in the same period;
- **max** only when planning quality (the break) is worth ~3× that stage's cost.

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

## Re-measure 2026-10: Sonnet 5.5 medium vs high

Reduced matrix (discover, init, spec, plan; one run per cell; three blind judges; rubric written for this round, so not comparable with 2026-09).

| Stage | Sonnet 5 high | Sonnet 5.5 medium | Sonnet 5.5 high |
|---|---|---|---|
| discover | 90.0 · $0.20 | 93.3 · $0.16 | **94.0** · $0.16 |
| init | 85.0 · $0.54 | 82.0 · $0.29 | **89.3** · $0.36 |
| spec | 79.7 · $0.58 | 84.7 · $0.30 | **93.0** · $0.44 |
| plan | 81.7 · $1.62 | 92.3 · $1.03 | **93.3** · $1.61 |
| mean | 84.1 · $2.94 | 88.1 · $1.78 | **92.4** · $2.57 |

Medium cost 30% less and took ~60% of the time, but lost 8 points on spec and 7 on init. No routing change: high stays the default. `/break`, `/execute`, `/secure` and `/verify` were not re-measured.

## Bug the benchmark caught

The Agent tool runs sub-agents **in the background by default**. In a headless `/execute`, the orchestrator ended its turn "waiting for notifications" and lost 5 background sub-agents, delivering only 2 of 10 issues. v3.2 made **foreground dispatch** a hard rule (`run_in_background: false`). With the fix, the same sprint delivered 7 issues in 8 minutes. Since v3.3 the rule is **dispatch and wait**, because the parameter no longer exists on every surface: see [Harness Engineering](Harness-Engineering#sub-agent-delegation).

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
