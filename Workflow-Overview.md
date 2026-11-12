# Workflow Overview

## The full loop

```
/discover  → brief.md                              guided brainstorming        (Complex)
/init      → steering/ + Constitution.md           project memory bank         (Medium+)
             + STATE.md + DECISIONS.md + KNOWLEDGE.md
             + pointer block in CLAUDE.md
/spec      → Spec.md, or docs/specs/FEAT-NNN-*/    structured requirements,     (Medium+)
             spec.md for a feature (EARS)           approved before /break
/break     → docs/research.md + docs/data-model.md decompose into work         (Large+)
             + docs/contracts/ + sprints/
             + issues/ + PRD.md
/plan      → enriched issue                        research + planning         (all)
/execute   → wave-based orchestration              implementer → validator     (all)
/verify    → resumable UAT (per sprint)            user-acceptance testing     (user-facing)
/secure    → SECURITY report (per sprint)          security gate               (auth/data/input)
/ship      → pull request                          push + rich auto-PR         (when remote exists)
/build     → shortcut: plan + execute              isolated small issues       (Small/Medium)
/pause /resume → STATE.md snapshot                cross-session continuity    (anytime)
/autopilot → conductor, 1 sub-agent per stage       hands-off, stops only for   (opt-in, Large+)
                                                   your decisions
```

**Two ways to run the same loop:** **manual** (default — each mode ends with the Handoff Block; you `/clear` and paste the next command) or **[autopilot](Mode-autopilot)** (opt-in — the session conducts every stage in a fresh sub-agent with the [measured model per stage](Model-Benchmark); it burns the usage window faster).

**Hierarchy:** `Project → Sprint → Issue`. An issue must fit in one context window — if it doesn't, it's two issues.

**Canonical locations:** planning artifacts live under `docs/` by default; living docs, the project `Spec.md` and `Constitution.md` stay at the project root; each feature has its own folder in `docs/specs/`, with its spec, sprints and issues inside (v3.5). Sprints and issues of the project spec stay in `docs/sprints/` and `docs/issues/`, and projects written before v3.5 are read as they are, with no migration. An existing project convention wins and is recorded in `steering/structure.md`. See [Harness Engineering](Harness-Engineering#canonical-artifact-locations).

**State from disk, not from memory (v3.4):** `python3 <skill-dir>/scripts/pm.py status` lists sprints, issues, UAT and SECURITY; `pm.py next` validates the next command before a mode shows it. See [Harness Engineering](Harness-Engineering#deterministic-sensors--scriptspmpy).

**Closing loop rule:** After a sprint passes the milestone gate:  
`/verify` (if user-facing) → `/secure` (if touches auth/data/input) → `/ship`.  
`/ship` only creates the PR if: milestone gate passed + no open `/verify` gaps + no open `/secure` threats.

---

## Scale matrix (auto-sizing)

Complexity decides depth, not the other way around.

| Scope | What it is | discover | init | spec | break | plan | execute |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Small** `--quick` | ≤3 files, one sentence | — | — | — | — | ⚠️ inline | ✅ |
| **Medium** `--feature` | Clear feature, <10 issues, 1 sprint | — | ⚠️ | ✅ brief | ⚠️ inline | ✅ | ✅ single sprint |
| **Large** `--feature-large` | Multi-component, 2-5 sprints | — | ✅ | ✅ full | ✅ | ✅ | ✅ dual-agent |
| **Complex** `--epic` | Ambiguity, new domain | ✅ | ✅ | ✅ + discuss | ✅ + research | ✅ | ✅ + UAT |

**Closing loop stages:**

| Scope | verify | secure | ship |
|---|:-:|:-:|:-:|
| **Small** | ⚠️ if user-facing | ⚠️ if touches auth/data/input | ⚠️ if remote exists |
| **Medium** | ✅ if user-facing | ✅ | ✅ |
| **Large** | ✅ | ✅ | ✅ |
| **Complex** | ✅ | ✅ | ✅ |

**Legend:** ✅ required · ⚠️ conditional · — skipped

---

## Skip rules

- **Spec and Execute are always required** — you always need to know WHAT and to DO it.
- **Discover** only for new products (Complex).
- **Init** skipped if the project already has `steering/` and `Constitution.md`.
- **Break skipped** when ≤3 obvious steps — they become inline steps in Execute.
- **Discuss** fires inside Spec only when the agent detects critical gray areas.
- **Interactive UAT** fires inside Execute only for user-facing features with complex behavior.

**Safety valve:** Even when `/break` is skipped, `/execute` always starts by listing atomic steps inline. If that list reveals >5 steps or complex dependencies, stop and create formal sprint/issues — Break was skipped by mistake.

**Auto-detection:** if the user doesn't specify scope, infer from context.  
"change a text" → Small. "new feature in existing project" → Medium. "add billing module with Stripe" → Large. "build the product from scratch" → Complex.

---

← [Installation](Installation) · [Mode: /discover →](Mode-discover)
