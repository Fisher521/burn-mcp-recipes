[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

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

---

Built for [Burn 451](https://burn451.cloud?ref=burn-mcp-recipes) — Read it or let it burn.
