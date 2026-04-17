# Reading Report

Weekly reading analytics — track your reading habits with hard numbers, not vibes.

## The Prompt

```
Generate my weekly reading report using Burn MCP tools.

1. Call `list_vault` to get all articles I've read (moved to vault) this week.
2. Call `list_sparks` to get articles saved but not yet read.
3. Call `list_categories` to get category breakdown.
4. For articles from this week, call `get_bookmark` to get details (dates, categories, domains).

Calculate and present:

**Volume Metrics**
- Articles read this week (moved to vault)
- Articles saved this week (new sparks)
- Read-through rate (read / saved as percentage)
- Average per day (read and saved separately)
- Comparison to last week if possible

**Category Breakdown**
- Articles per category this week
- Which category grew most

**Reading Velocity**
- Average time from save to read (based on spark date vs vault date)
- Fastest read, slowest read

**Backlog Health**
- Total unread sparks
- Oldest unread spark (how stale is your backlog?)

Format everything as markdown tables:

## Weekly Reading Report — Week of [Date]

### Summary
| Metric | This Week | Last Week | Trend |
|--------|-----------|-----------|-------|
| Articles Read | X | — | — |
| Articles Saved | X | — | — |
| Read-through Rate | X% | — | — |
| Avg/Day (Read) | X | — | — |

### By Category
| Category | Read | Saved | Total |
|----------|------|-------|-------|
| [Cat 1] | X | X | X |

### Backlog
| Metric | Value |
|--------|-------|
| Total Unread | X |
| Oldest Spark | [date] |
| Avg Age of Sparks | X days |

### Top Sources
| Domain | Count |
|--------|-------|
| [domain] | X |
```

## MCP Tools Used

- `list_vault` — articles read this week
- `list_sparks` — unread backlog
- `list_categories` — category breakdown
- `get_bookmark` — individual article details and dates

## Example Output

```markdown
## Weekly Reading Report — Week of April 14, 2026

### Summary
| Metric | This Week |
|--------|-----------|
| Articles Read | 23 |
| Articles Saved | 31 |
| Read-through Rate | 74% |
| Avg/Day (Read) | 3.3 |
| Avg/Day (Saved) | 4.4 |

### By Category
| Category | Read | Saved | Total |
|----------|------|-------|-------|
| AI/ML | 9 | 12 | 21 |
| Dev Tools | 6 | 8 | 14 |
| Business | 5 | 6 | 11 |
| Design | 2 | 3 | 5 |
| Other | 1 | 2 | 3 |

### Backlog
| Metric | Value |
|--------|-------|
| Total Unread | 47 |
| Oldest Spark | March 28, 2026 (20 days) |
| Avg Age of Sparks | 6 days |

### Top Sources
| Domain | Count |
|--------|-------|
| simonwillison.net | 5 |
| arxiv.org | 4 |
| blog.pragmaticengineer.com | 3 |
| github.com | 3 |
```

## Variations

### Monthly Report

Same structure but aggregate across 4 weeks. Add a "week over week" trend line for read-through rate.

### Category Deep Dive

Focus on a single category: "Generate a reading report for only my [CATEGORY] articles this week."
