# Morning Brief

A 5-minute morning reading brief. Check what came in overnight, get the highlights, and know exactly what to read first.

## The Prompt

```
Generate my morning reading brief using Burn MCP tools. Keep it short — I have 5 minutes.

1. Call `list_sparks` to get all unread articles.
2. Filter to articles saved in the last 24 hours (overnight saves).
3. For each overnight article, call `get_bookmark` to get details.
4. Prioritize by relevance:
   - Time-sensitive content first (news, announcements, launches)
   - High-signal content second (deep dives from trusted sources)
   - Everything else last
5. For each article, write a 3-sentence max summary.
6. Suggest a reading order optimized for a 5-minute window.

Format the output as:

## Morning Brief — [Today's Date]

**New overnight: [X] articles**
**Estimated read time: [X] min for all, [X] min for top picks**

### Read First (time-sensitive)
1. **[Title]** (~[X] min read)
   [3-sentence summary]

### Read When You Can
2. **[Title]** (~[X] min read)
   [3-sentence summary]

3. **[Title]** (~[X] min read)
   [3-sentence summary]

### Save for Later
- [Title] — [1-line description]
- [Title] — [1-line description]

---
**If you only have 2 minutes:** Read #1 and skim #2.
```

## MCP Tools Used

- `list_sparks` — get all unread articles
- `get_bookmark` — get details for prioritization and summarization

## Example Output

```markdown
## Morning Brief — April 17, 2026

**New overnight: 6 articles**
**Estimated read time: 25 min for all, 8 min for top picks**

### Read First (time-sensitive)
1. **OpenAI Launches GPT-5 API** (~3 min read)
   OpenAI released the GPT-5 API overnight with significant pricing changes — 50% cheaper than GPT-4 for most use cases. The new model supports native tool use without function-calling syntax. If you're building on OpenAI, this changes your cost calculations today.

### Read When You Can
2. **How Linear Built Their Real-time Sync Engine** (~5 min read)
   Linear open-sourced their sync engine architecture. It uses CRDTs with a custom conflict resolution layer that handles offline-first editing. Worth studying if you're building any collaborative feature.

3. **The Case Against Microservices in 2026** (~4 min read)
   A senior Shopify engineer argues that monoliths with good module boundaries outperform microservices for teams under 50 engineers. Backed by internal data showing 3x faster deployment cycles after consolidating services.

### Save for Later
- A Visual Guide to Transformer Attention — Interactive explainer, best consumed on desktop
- Podcast Notes: Acquired Episode on NVIDIA — 45-min summary, good for commute
- Three Years of Running a One-Person SaaS — Indie hacker retrospective, long read

---
**If you only have 2 minutes:** Read #1 (GPT-5 pricing affects your stack) and skim #2's architecture diagram.
```

## Variations

### Weekend Catch-Up Brief

```
Same as morning brief, but look at all articles from the past 48 hours.
Group by "what happened" (news) vs "what to learn" (evergreen).
Suggest a 30-minute weekend reading session.
```

### Category-Filtered Brief

```
Generate a morning brief but only for articles in the [CATEGORY] category.
I want to focus my morning reading on one domain today.
```
