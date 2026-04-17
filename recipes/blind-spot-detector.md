# Blind Spot Detector

Find what you're NOT reading. Analyze your reading patterns to uncover blind spots, biases, and underrepresented topics in your information diet.

No other tool does this.

## The Prompt

```
Analyze my reading blind spots using Burn MCP tools.

1. Call `list_vault` to get all my saved articles.
2. Call `list_categories` to see my category structure.
3. Call `list_sparks` to see what I've recently saved but haven't read yet.
4. For a representative sample of articles (at least 20), call `get_bookmark` to get full details.

Now analyze my reading patterns:

**Category Distribution**
- How many articles per category? Which categories dominate?
- Which categories have suspiciously few articles?

**Domain Analysis**
- Which websites/publications do I read most?
- Am I stuck in an information bubble (same 3-5 sources)?

**Topic Mapping**
- What themes appear repeatedly?
- What adjacent topics am I completely ignoring?

**Perspective Audit**
- Am I reading mostly optimistic or pessimistic takes?
- Am I only reading from builders/practitioners or also critics/academics?
- Any geographic or cultural bias in my sources?

Format the output as:

## Blind Spot Report

### Your Reading Profile
[Quick summary of reading habits]

### What Dominates
- [Top 3 categories/topics and their share]

### What's Missing
- **[Blind Spot 1]** — Why it matters: [explanation]
- **[Blind Spot 2]** — Why it matters: [explanation]
- **[Blind Spot 3]** — Why it matters: [explanation]

### Source Diversity Score: [X/10]
[Assessment of how diverse the information sources are]

### Recommendations
1. [Specific action to diversify reading]
2. [Specific action to diversify reading]
3. [Specific action to diversify reading]
```

## MCP Tools Used

- `list_vault` — get all vault articles for pattern analysis
- `list_categories` — understand category structure
- `list_sparks` — see recent saves for trend detection
- `get_bookmark` — get details for deeper analysis

## Example Output

```markdown
## Blind Spot Report

### Your Reading Profile
You've saved 147 articles over the past 3 months. You read heavily about AI/ML and developer tools, with a strong bias toward English-language tech blogs. Your reading peaks on weekday mornings.

### What Dominates
- AI & Machine Learning — 42% of all articles
- Developer Tools — 23% of all articles
- Startups & Business — 18% of all articles
- Everything else shares the remaining 17%

### What's Missing
- **Design & UX** — Why it matters: You're building products but reading nothing about how users actually experience them. Technical excellence without design thinking leads to powerful tools nobody wants to use.
- **Policy & Regulation** — Why it matters: AI regulation is accelerating globally. If you're building in this space and not tracking the regulatory landscape, you could build something that's illegal in 6 months.
- **Non-tech perspectives on tech** — Why it matters: You're only reading what builders think. Sociologists, economists, and journalists often spot consequences that builders miss.

### Source Diversity Score: 4/10
82% of your articles come from 5 sources: Hacker News, Twitter links, TechCrunch, personal blogs, and Substack. You're missing academic papers, international publications, and industry-specific outlets.

### Recommendations
1. Save 2 articles per week from a non-tech source (The Atlantic, Aeon, or a domain-specific publication)
2. Search for "[your main topic] criticism" or "[your main topic] problems" once a week
3. Follow one writer who consistently disagrees with your views
```

## Why This Matters

Everyone has reading blind spots. The problem is that you don't know what you don't know. Your Burn vault is a uniquely honest record of what you actually consume (not what you say you read). This recipe turns that data into self-awareness.
