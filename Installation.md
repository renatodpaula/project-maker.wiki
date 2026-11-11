# Installation

## Requirements

- [Claude Code](https://claude.ai/code) (CLI, desktop app, or IDE extension)
- Git
- `python3` for the sensors (`scripts/pm.py`) and `jq` for the autopilot guard. Without them the modes still run, with manual checks and no guard.

## Install

Clone directly into your Claude Code skills directory:

```bash
git clone https://github.com/renatodpaula/project-maker ~/.claude/skills/project-maker
```

Restart Claude Code. The skill is now available in every project as `/project-maker`.

**It also loads as a plugin (v3.4).** The repo carries `.claude-plugin/plugin.json`, so the same folder is picked up as the plugin `project-maker@skills-dir`. Check with:

```bash
claude plugin list        # → project-maker@skills-dir … ✔ loaded
```

What that gives you, with no copy step and no per-project install:
- the writers, the validator and the autopilot stage agents registered in every project as `project-maker:<name>` (for example `project-maker:validator`);
- the autopilot guard hook (`scripts/pm-guard.sh`) registered as a `PreToolUse` hook. It only acts while an autopilot run is active.

The skill name stays `/project-maker`. Install it one way only: this clone, or a marketplace install, not both.

**`scripts/install.sh` is no longer needed** when the folder loads as a plugin. It only matters on Claude Code versions that do not load a skills-dir plugin: it copies the stage agents to `~/.claude/agents/`.

**Update:**

```bash
git -C ~/.claude/skills/project-maker pull
```

Then restart Claude Code.

**Per project, optional:** the git `pre-push` hook for autopilot runs. See [Mode: /autopilot](Mode-autopilot#setup-checklist).

## Verify

Run in any project:

```
/project-maker
```

The skill will ask which stage you want to start from and explain the full workflow.

## Live development setup (symlink)

If you want to develop the skill locally while using it:

```bash
# Instead of cloning to ~/.claude/skills/, clone anywhere:
git clone https://github.com/renatodpaula/project-maker ~/Projects/project-maker

# Then symlink:
ln -s ~/Projects/project-maker ~/.claude/skills/project-maker
```

Changes to the skill take effect on the next Claude Code session, in **every** project that uses it, including ones with a sprint in progress. Avoid changing artifact formats while a project is mid-sprint.

## Optional companion skills

Project Maker integrates with other skills when available. Install for enhanced features:

| Skill | Purpose |
|---|---|
| `firecrawl` | Web research and scraping in `/break` and `/plan` |
| `playwright-skill` | Browser automation so `/verify` checks what a machine can before asking you |
| `code-review` | Diff review before the PR in `/ship` |
| `mermaid-studio` | Architecture and ER diagrams |
| `security-review` | Deep security analysis delegated from `/secure` |
| `context7` MCP | Up-to-date library documentation |

These are optional — the skill falls back gracefully when they're not installed.

---

← [Home](Home) · [Workflow Overview →](Workflow-Overview)
