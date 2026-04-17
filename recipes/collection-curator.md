# Collection Curator

Auto-organize your vault into collections. Stop manually sorting — let your AI agent analyze your articles and suggest groupings.

## The Prompt

```
Help me organize my vault into collections using Burn MCP tools.

1. Call `list_vault` to get all my vault articles.
2. Call `list_collections` to see what collections I already have.
3. For each vault article, call `get_bookmark` to get full details (title, excerpt, category, URL).
4. Analyze all articles and suggest collection groupings based on:
   - Shared themes or topics across articles
   - Natural clusters that emerge from the content
   - Practical utility (e.g., "Reference Guides", "Case Studies", "Tutorials")
5. For each suggested collection:
   - Name it clearly
   - List which articles belong in it
   - Explain why this grouping is useful
6. After I approve, use `create_collection` to create each new collection and `move_bookmark` to assign articles.

Format the suggestions as:

## Suggested Collections

### 1. [Collection Name]
**Why:** [One-sentence rationale]
**Articles:**
- [Title 1]
- [Title 2]
- [Title 3]

### 2. [Collection Name]
**Why:** [One-sentence rationale]
**Articles:**
- [Title 1]
- [Title 2]

[Continue for all suggestions]

**Uncategorized:** [Articles that don't fit any collection]
```

## MCP Tools Used

- `list_vault` — get all vault articles
- `list_collections` — see existing collections
- `get_bookmark` — get article details for clustering
- `create_collection` — create new collections (after approval)
- `move_bookmark` — assign articles to collections

## Example Output

```markdown
## Suggested Collections

### 1. "AI Agent Patterns"
**Why:** You have 7 articles about building AI agents — consolidating them makes a reusable reference.
**Articles:**
- Building Reliable AI Agents with LangGraph
- The Agent Loop Pattern
- Why My Agent Keeps Hallucinating (And How I Fixed It)
- CrewAI vs AutoGen: A Practical Comparison
- Agent Memory: Short-term, Long-term, and Episodic

### 2. "Indie Hacker Playbooks"
**Why:** 5 articles about solo founder strategies — useful for quick motivation and tactic reference.
**Articles:**
- How I Got My First 1000 Users
- Pricing for Solo Founders
- The One-Person SaaS Stack in 2026

### 3. "Technical Deep Dives"
**Why:** Long, dense articles you'll want to revisit — worth their own shelf.
**Articles:**
- How SQLite Scales to 1M Concurrent Readers
- Understanding the V8 Garbage Collector
- A Deep Dive into WebSocket Performance

**Uncategorized:** 4 articles didn't fit a clear group — consider reading them to decide.
```

## Variations

### Merge Similar Collections

```
Review my existing collections using `list_collections`. 
Identify collections with overlapping themes that should be merged.
Suggest merges and, after approval, reorganize using `move_bookmark`.
```

### Find Orphaned Items

```
Call `list_vault` and `list_collections`.
Find articles that aren't in any collection.
Suggest which existing collection each orphan should join, or propose new collections for clusters of orphans.
```
