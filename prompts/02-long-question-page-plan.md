# 02 · Long question page plan

Turn the long questions people type (the same ones they ask AI) into a one-page-per-question content plan.

**Use it when:** You want to show up in AI answers (ChatGPT, AI Overviews, Perplexity) and in long-tail search with pages that answer real questions.

**You provide:** Search Console queries filtered with the regex `^(?:\S+\s+){7,}\S+$` (8+ words), exported as CSV, plus your sitemap or a list of existing URLs

**You get:** Questions grouped by intent, one planned page per group (or the existing page that should answer it), a draft H1 and the direct answer sentence for each.

## Prompt
```
You are a content strategist. I'm giving you Search Console queries with 8 or more words (Queries.csv) and a list of my existing URLs.
1. Group the queries by the question behind them. Same intent = same group, even if the wording differs.
2. For each group: does an existing URL already answer it? If yes, name the URL and what's missing on it. If no, plan one new page.
3. For each planned page give: the H1 written as the question, a 1-2 sentence direct answer for the first paragraph, 3-5 H2s, and which existing page should link to it.
4. Sort by impressions of the group, highest first.
Rules:
- One page per real question. Never one big post for all of them.
- Use only queries and numbers from the file. Don't invent search volume.
- If a group is too thin (one query, few impressions), put it in a "later" list instead of planning a page.
```

## Tips
- Search Console → Performance → Search results → Add filter → Query → Custom (regex) → paste `^(?:\S+\s+){7,}\S+$`.
- The first paragraph is what AI answers quote. Answer the question in it, no intro.
- Link every new page from your strongest existing pages, otherwise it can take weeks to get crawled.

---
[All prompts](../README.md) · [gorkemkara.net/ai/seo-prompts](https://gorkemkara.net/ai/seo-prompts)
