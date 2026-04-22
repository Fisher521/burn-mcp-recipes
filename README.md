[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Fisher521/burn-mcp-recipes?style=social)](https://github.com/Fisher521/burn-mcp-recipes)

# burn-mcp-recipes

**Ready-to-use prompts for Burn 451 MCP**

Copy-paste recipes to make your AI agent work with your reading list. Works with Claude, Cursor, Windsurf, or any AI agent that supports MCP.

## Quick Start

1. Install the Burn MCP server:
   ```bash
   npx burn-mcp-server@latest
   ```
2. Open any recipe below, copy the prompt, paste it into your AI agent.
3. Done. Your agent now works with your Burn 451 reading list.

## Recipes

| Recipe | What it does |
|--------|-------------|
| [Daily Digest](recipes/daily-digest.md) | Generate a daily reading digest from your sparks |
| [Research Assistant](recipes/research-assistant.md) | Research a topic by synthesizing your vault |
| [Blind Spot Detector](recipes/blind-spot-detector.md) | Find what you're NOT reading |
| [Reading Report](recipes/reading-report.md) | Weekly reading analytics as markdown tables |
| [Collection Curator](recipes/collection-curator.md) | Auto-organize your vault into collections |
| [Article Comparison](recipes/article-comparison.md) | Compare two saved articles side by side |
| [Content Ideas](recipes/content-ideas.md) | Generate content ideas from your reading patterns |
| [Morning Brief](recipes/morning-brief.md) | 5-minute morning reading brief |

## What is Burn 451?

Burn 451 is a read-it-or-burn-it system for managing information overload. You save articles, and if you don't read them in time, they burn. The MCP server lets AI agents interact with your reading list directly.

## MCP Tools Reference

These recipes use the following Burn MCP tools:

| Tool | Description |
|------|-------------|
| `list_sparks` | List recently saved (unread) articles |
| `list_vault` | List articles you've committed to your vault |
| `search_vault` | Search your vault by keyword or topic |
| `get_bookmark` | Get full details of a specific bookmark |
| `list_categories` | List all your reading categories |
| `move_bookmark` | Move a bookmark between spark/vault/burned |
| `create_collection` | Create a new collection |
| `list_collections` | List all collections |

## Part of the Burn 451 OSS ecosystem

- [burn-mcp-server](https://github.com/Fisher521/burn-mcp-server) — MCP server with 26 tools for Claude / Cursor / Windsurf
- [reading-digest](https://github.com/Fisher521/reading-digest) — turn your reading list into a daily / weekly digest
- [reading-filter](https://github.com/Fisher521/reading-filter) — AI prioritizer that scores your reading queue into MUST_READ / SKIM / SKIP tiers
- [digest-or-burn](https://github.com/Fisher521/digest-or-burn) — burn-pile CLI for your markdown hoard (absorb, act, or burn)
- [reading-routine](https://github.com/Fisher521/reading-routine) — daily triage CLI that feeds Claude Code Routines / cron / manual review
- [pocket-to-burn](https://github.com/Fisher521/pocket-to-burn) — migrate your Pocket export to Burn 451 or any format
- [readwise-to-burn](https://github.com/Fisher521/readwise-to-burn) — import your Readwise Reader library into Burn 451
- [burn451-cli](https://github.com/Fisher521/burn451-cli) — terminal UI for Burn reading queue

Learn more at [burn451.cloud](https://www.burn451.cloud/?ref=burn-mcp-recipes).

---

Built for [Burn 451](https://burn451.cloud?ref=burn-mcp-recipes) — Read it or let it burn.
