# Research Assistant

Research a topic by synthesizing everything in your vault — find what you know, identify gaps, and figure out what to read next.

## The Prompt

```
I want to research the topic: [YOUR TOPIC]

Use Burn MCP tools to help me:

1. Call `search_vault` with the keyword "[YOUR TOPIC]" to find all related articles I've saved.
2. Call `list_categories` to see if I have a dedicated category for this topic.
3. For each relevant article, call `get_bookmark` to get the full details.
4. Synthesize the findings:
   - What are the main arguments/perspectives across these articles?
   - Where do the authors agree?
   - Where do they disagree?
   - What subtopics are well-covered vs. barely touched?
5. Identify gaps — what important aspects of [YOUR TOPIC] am I missing based on what's NOT in my vault?
6. Suggest 3-5 specific things I should read next to fill those gaps.

Format the output as:

## Research: [YOUR TOPIC]

### What I Know (from [X] articles)
[Synthesized summary of key insights]

### Key Perspectives
- **[Perspective 1]** — [Which articles support this]
- **[Perspective 2]** — [Which articles support this]

### Agreements
[Where multiple sources converge]

### Disagreements
[Where sources contradict each other]

### Gaps in My Reading
[Topics/angles not covered in my vault]

### Suggested Next Reads
1. [Specific topic to search for]
2. [Specific topic to search for]
```

## MCP Tools Used

- `search_vault` — find articles matching the topic
- `list_categories` — check for relevant categories
- `get_bookmark` — get full article details

## Example Output

```markdown
## Research: AI Agents

### What I Know (from 8 articles)
Your vault covers AI agents primarily from the developer tooling angle — how to build them, which frameworks exist, and early production experiences. You have strong coverage of LangChain and CrewAI but little on the business/strategy side of agent deployment.

### Key Perspectives
- **Agents are overhyped** — 3 articles (mostly from experienced ML engineers) argue that simple chains outperform agents in production.
- **Agents are the future** — 4 articles (from framework creators and VCs) argue that autonomous agents will replace most SaaS workflows.

### Agreements
All sources agree that reliability is the #1 blocker for production agent deployment.

### Gaps in My Reading
- No articles on agent security/safety
- Nothing on agent economics (cost per task)
- Missing the enterprise buyer perspective

### Suggested Next Reads
1. Search for "AI agent security risks" or "prompt injection attacks"
2. Look for case studies on "AI agent cost optimization"
3. Find enterprise perspectives on "AI agent procurement"
```

## Variations

### Compare Two Topics

```
I want to compare [TOPIC A] and [TOPIC B].

1. Call `search_vault` for "[TOPIC A]" and then for "[TOPIC B]".
2. For each result set, call `get_bookmark` to get details.
3. Compare: How do these topics relate? Where do they overlap? What can one teach me about the other?
```

### Find Contrarian Views

```
I want to find contrarian perspectives on [TOPIC].

1. Call `search_vault` with "[TOPIC]" to find all related articles.
2. Identify the dominant narrative across these articles.
3. Flag any articles that challenge the mainstream view.
4. If there are few contrarian takes, suggest what counter-arguments I should seek out.
```
