# Daily Digest

Generate a daily reading digest from your sparks — grouped by topic, with concise summaries and must-read highlights.

## The Prompt

```
Use the Burn MCP tools to generate my daily reading digest.

1. Call `list_sparks` to get all my current sparks (unread saved articles).
2. For each spark, call `get_bookmark` to get the full details (title, URL, excerpt, category, saved date).
3. Group the articles by topic/category.
4. For each article, write a 2-sentence summary based on the title and excerpt.
5. Mark the top 3 most important articles as "Must Read" based on relevance and timeliness.

Format the output like this:

## Daily Digest — [Today's Date]

### Must Read 🔥
- **[Title]** — [2-sentence summary]

### [Topic Group 1]
- **[Title]** — [2-sentence summary]

### [Topic Group 2]
- **[Title]** — [2-sentence summary]

**Total: [X] articles across [Y] topics**
```

## MCP Tools Used

- `list_sparks` — fetch all unread articles
- `get_bookmark` — get details for each article

## Example Output

```markdown
## Daily Digest — April 17, 2026

### Must Read 🔥
- **Why RAG is Dead** — Retrieval-augmented generation is being replaced by long-context models that can process entire document sets directly. This shift means simpler architectures but higher compute costs.
- **Stripe's New Pricing API** — Stripe launched a usage-based pricing API that handles metering natively. Indie devs can now skip building billing infrastructure entirely.

### AI & Machine Learning
- **Fine-tuning vs Prompting in 2026** — The gap between fine-tuned and prompted models has narrowed significantly. For most use cases, structured prompting now matches fine-tuning quality.

### Developer Tools
- **Bun 2.0 Release Notes** — Bun 2.0 ships with native TypeScript support and a built-in test runner that's 10x faster than Jest. The package manager now handles workspaces without configuration.

**Total: 12 articles across 4 topics**
```

## Variations

### Weekly Digest

Replace step 1 with: "Call `list_sparks` and `list_vault` to get all articles from the past 7 days. Include both read and unread articles."

### Topic-Focused Digest

Add to step 1: "Filter results to only include articles related to [your topic]. Call `search_vault` with the keyword '[your topic]' to also surface relevant vault articles."
