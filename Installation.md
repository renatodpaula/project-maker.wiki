# Installation

## Requirements

- [Claude Code](https://claude.ai/code) (CLI, desktop app, or IDE extension)
- Git

## Install

Clone directly into your Claude Code skills directory:

```bash
git clone https://github.com/renatodpaula/project-maker ~/.claude/skills/project-maker
bash ~/.claude/skills/project-maker/scripts/install.sh   # autopilot stage agents → ~/.claude/agents/
```

Restart Claude Code. The skill is now available in every project.

**Why `install.sh`:** Claude Code loads agents only when a session starts. Installing the autopilot stage agents (`pm-stage-workhorse`, `pm-stage-reasoning`) at user level ensures every stage runs at its measured model and effort. It covers every project, including those initialized before v3.2. See [Mode: /autopilot](Mode-autopilot#setup-checklist).

**Update:**

```bash
git -C ~/.claude/skills/project-maker pull
bash ~/.claude/skills/project-maker/scripts/install.sh
```

Then restart Claude Code.

## Verify

Run in any project:

```
/project-maker
```

The skill will ask which stage you want to start from and explain the full workflow.

## Keep up to date

```bash
cd ~/.claude/skills/project-maker
git pull
```

## Live development setup (symlink)

If you want to develop the skill locally while using it:

```bash
# Instead of cloning to ~/.claude/skills/, clone anywhere:
git clone https://github.com/renatodpaula/project-maker ~/Projects/project-maker

# Then symlink:
ln -s ~/Projects/project-maker ~/.claude/skills/project-maker
```

Changes to the skill take effect on the next Claude Code session.

## Optional companion skills

Project Maker integrates with other skills when available. Install for enhanced features:

| Skill | Purpose |
|---|---|
| `firecrawl` / `firecrawl-search` | Web research and scraping in `/break` and `/plan` |
| `mermaid-studio` | Architecture and ER diagrams |
| `security-review` | Deep security analysis delegated from `/secure` |
| `context7` MCP | Up-to-date library documentation |

These are optional — the skill falls back gracefully when they're not installed.

---

← [Home](Home) · [Workflow Overview →](Workflow-Overview)
