# Setup Record — Agency Agents Installed into Claude Code

**Date:** 2026-04-28
**Branch:** `claude/setup-agency-agents-OARRe`
**Installer used:** `scripts/install.sh --tool claude-code`
**Destination:** `~/.claude/agents/`
**Total agents installed:** 184

## What this does

Every `.md` file under the category folders in this repo is a Claude Code
subagent (YAML frontmatter + system prompt). The installer copies all of them
into `~/.claude/agents/`, where Claude Code auto-discovers them. When a user
asks a question, Claude reads each agent's `description` and routes the task
to the best-matching specialist.

## Agents by category

| Category          | Count |
| ----------------- | ----- |
| marketing         | 30    |
| engineering       | 29    |
| specialized       | 11    |
| sales             | 10    |
| testing           | 8     |
| design            | 8     |
| paid-media        | 7     |
| support           | 6     |
| project-management| 6     |
| product           | 5     |
| finance           | 5     |
| academic          | 5     |
| game-development  | 6 (unreal, unity, godot, roblox, game-*) |
| spatial-computing | 4 (xr, visionos, macos-spatial, terminal) |
| legal             | 3     |
| healthcare        | 2     |
| misc (zk, supply-chain, etc.) | remainder |

Total: **184 agents**.

## How to reinstall / update

From the repo root:

```bash
./scripts/install.sh --tool claude-code
```

This re-copies every agent from the category folders into
`~/.claude/agents/`, overwriting any older versions.

## How to use

Just ask Claude a normal question. Examples that will auto-route to a
specialist:

- "Review this pull request for security issues" → `engineering-code-reviewer`
- "Write a cold sales email for B2B SaaS" → `sales-outbound-strategist`
- "Optimize this slow Postgres query" → `engineering-database-optimizer`
- "Audit my landing page for accessibility" → `specialized-accessibility-auditor`
- "Plan an Instagram launch campaign" → `marketing-instagram-curator`

To invoke a specific agent explicitly, mention it by name in the prompt.

## Notes

- The integration is purely a local-config copy. No source code in this repo
  was modified — this branch only adds this setup record.
- The agent files themselves live on `main` under the category directories.
