# 06 · Content gaps from Search Console

Find queries you already show up for but have no page about, and turn them into a content plan.

**Use it when:** You don't know what to write next and you're about to buy a keyword tool or a course.

**You provide:** Search Console Performance export for the last 12 months (Queries.csv and Pages.csv)

**You get:** Queries where you show up with a page that doesn't really match, grouped into planned pages, sorted by impressions.

## Prompt
```
You are a content strategist. I'm giving you 12 months of Search Console data (Queries.csv, Pages.csv).
1. Find queries I show up for but have no page about: the ranking page covers a different topic, or the query only matches a passing mention.
2. Group them. One group = one page I should write.
3. For each group: working title, the 3-5 queries it covers with their impressions from the file, the existing page it should link from.
4. Sort by total impressions.
Rules:
- Don't invent numbers. Every number comes from the files.
- Skip groups that are just my brand name or navigational queries.
- One page per group, not one post for all of them.
```

## Tips
- Search Console → Performance → Last 12 months → Export → CSV, then drag the zip contents into the chat or into the repo.
- Start with the top 3 groups, publish, then rerun in a month.
- Pair it with 02 Long question page plan for the long, question-shaped queries.

---
[All prompts](../README.md) · [gorkemkara.net/ai/seo-prompts](https://gorkemkara.net/ai/seo-prompts)
