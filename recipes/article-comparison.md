# Article Comparison

Compare two saved articles side by side — find where they agree, disagree, and what a synthesized view looks like.

## The Prompt

```
Compare these two articles from my vault using Burn MCP tools.

Article 1: [TITLE OR SEARCH TERM]
Article 2: [TITLE OR SEARCH TERM]

1. Call `search_vault` to find each article. If the search term is ambiguous, list matches and let me pick.
2. Call `get_bookmark` for both articles to get their full details (title, URL, excerpt, category).
3. Analyze and compare them:

**Arguments**
- What is Article 1's main argument or thesis?
- What is Article 2's main argument or thesis?

**Agreements**
- Where do both articles converge?

**Disagreements**
- Where do they contradict each other?
- What assumptions differ between them?

**Synthesized View**
- If you had to write a single, balanced take incorporating both perspectives, what would it be?

**Who Should You Believe?**
- Based on the authors' credentials, data cited, and reasoning quality, which article makes a stronger case? Why?

Format the output as:

## Comparison: [Article 1 Title] vs [Article 2 Title]

### Article 1: [Title]
**Core Argument:** [1-2 sentences]
**Key Evidence:** [What data/reasoning supports it]

### Article 2: [Title]
**Core Argument:** [1-2 sentences]
**Key Evidence:** [What data/reasoning supports it]

### Where They Agree
- [Point of agreement]

### Where They Clash
| Point | Article 1 | Article 2 |
|-------|-----------|-----------|
| [Topic] | [Position] | [Position] |

### Synthesized View
[A balanced 3-4 sentence take that incorporates both perspectives]

### Verdict
[Which makes the stronger case and why — or why both are valid in different contexts]
```

## MCP Tools Used

- `search_vault` — find the articles by title or keyword
- `get_bookmark` — get full details for both articles

## Example Output

```markdown
## Comparison: "RAG is Dead" vs "RAG in Production: Lessons Learned"

### Article 1: RAG is Dead
**Core Argument:** Long-context models (1M+ tokens) make RAG unnecessary for most use cases. Just dump the documents into the prompt.
**Key Evidence:** Benchmarks showing Gemini 1.5 Pro outperforming RAG pipelines on QA tasks with up to 500 pages of context.

### Article 2: RAG in Production: Lessons Learned
**Core Argument:** RAG is essential for production systems because it provides source attribution, cost control, and works with dynamic data.
**Key Evidence:** 18 months of production experience at a Fortune 500 company. Showed 60% cost reduction vs long-context approaches.

### Where They Agree
- Both acknowledge that simple RAG (naive chunking + vector search) is insufficient
- Both agree long-context models are improving rapidly

### Where They Clash
| Point | RAG is Dead | RAG in Production |
|-------|------------|-------------------|
| Cost | "Compute is getting cheaper" | "10x more expensive at scale" |
| Accuracy | "Context > retrieval" | "Retrieval + reranking still wins for precision" |
| Dynamic data | Not addressed | "RAG handles real-time data; fine-tuning can't" |

### Synthesized View
RAG isn't dead — it's evolving. For small-scale or prototyping use cases, long-context models are simpler and often sufficient. For production systems with cost constraints, dynamic data, or auditability requirements, RAG remains the practical choice. The future is likely hybrid: long context for understanding, retrieval for precision.

### Verdict
"RAG in Production" makes the stronger practical case because it's grounded in real deployment data. "RAG is Dead" makes a valid theoretical point but ignores production realities like cost and data freshness.
```

## Variations

### Multi-Article Comparison

```
Compare these 3+ articles on [TOPIC]:
- [Title/Search 1]
- [Title/Search 2]
- [Title/Search 3]

Create a comparison matrix showing each article's position on the key debate points.
```
