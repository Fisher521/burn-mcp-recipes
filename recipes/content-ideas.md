# Content Ideas

Generate content ideas from your reading patterns. Your Burn vault is a goldmine of material for blog posts, tweets, and threads — if you know how to mine it.

## The Prompt

```
Generate content ideas from my reading using Burn MCP tools.

1. Call `list_vault` to get my recently read articles (last 2 weeks).
2. Call `list_sparks` to see what I've recently saved.
3. For the most recent 15-20 articles, call `get_bookmark` to get full details.
4. Analyze patterns:
   - What topics am I consuming most right now?
   - What recurring themes or debates keep showing up?
   - Which articles triggered strong reactions (saved quickly, or saved multiple articles on the same topic)?
5. Generate content ideas in three formats:

**Blog Post Ideas** (long-form, 800-1500 words)
- Based on synthesizing multiple articles into a unique take
- Fill a gap you noticed in the conversation

**Tweet/Post Ideas** (short-form, punchy)
- Hot takes or contrarian views based on what you've read
- "TIL" moments from surprising findings
- Patterns you've noticed that others haven't articulated

**Thread Ideas** (structured multi-post)
- "I read X articles about [topic] this week. Here's what I learned."
- Compare-and-contrast threads based on conflicting articles
- "The best [topic] articles I read this month, ranked"

Format the output as:

## Content Ideas from Your Reading

### Blog Posts
1. **[Title Idea]** — [1-sentence pitch]. Based on: [Article 1], [Article 2]
2. **[Title Idea]** — [1-sentence pitch]. Based on: [Article 1], [Article 3]

### Tweets / Posts
1. "[Draft tweet text]" — Inspired by: [Article]
2. "[Draft tweet text]" — Inspired by: [Article]

### Threads
1. **[Thread Title]** — [Hook + structure outline]. Based on: [3+ articles]
```

## MCP Tools Used

- `list_vault` — recently read articles
- `list_sparks` — recently saved articles
- `get_bookmark` — full article details for pattern mining

## Example Output

```markdown
## Content Ideas from Your Reading

### Blog Posts
1. **"The Unbundling of RAG"** — Three different architectures are replacing the standard RAG pipeline. Here's when to use each. Based on: "RAG is Dead", "GraphRAG Explained", "Hybrid Search in Practice"
2. **"Why Every Indie Hacker Should Have a Reading System"** — Most founders read a lot but retain nothing. A structured system changes that. Based on: "Building a Second Brain", "How I Learn From What I Read"

### Tweets / Posts
1. "Hot take: The best AI product isn't the one with the best model. It's the one with the best data pipeline. Every article I've read this week confirms this." — Inspired by: 4 articles on AI infrastructure
2. "TIL: SQLite can handle 1M concurrent readers. Your side project doesn't need Postgres." — Inspired by: "How SQLite Scales"
3. "Everyone's talking about AI agents. Nobody's talking about AI agent costs. I've seen numbers from $0.02 to $4.00 per task. That's a 200x range." — Inspired by: "The Economics of AI Agents"

### Threads
1. **"I read 12 articles about AI agents this week. Here's the state of play."** — Hook: "AI agents are either the future of software or the biggest hype cycle since crypto. After reading 12 articles, I think both are true." Structure: 3 camps (believers/skeptics/pragmatists), key insights from each, my take.
```

## Why This Works

Most people stare at a blank page when creating content. But you've already done the hard part — you've been reading, filtering, and thinking about topics every day. Your Burn vault is pre-validated material. These prompts just help you extract the value that's already there.
