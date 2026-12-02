# 01 · Low CTR title rewrite

Find pages that already rank but get few clicks, and rewrite their title and meta description.

**Use it when:** A page shows up on page 1 for real queries but almost nobody clicks it.

**You provide:** Search Console Performance export (Queries.csv and Pages.csv, last 3 months), the current title and meta description of each page if the agent can't read the site

**You get:** A short list of pages worth fixing, the queries each one actually shows for, and 3 title + description options per page with character counts.

## Prompt
```
You are an SEO editor. I'm giving you a Google Search Console Performance export (Queries.csv, Pages.csv).
1. List pages with average position 1-10, at least [100] impressions and CTR clearly below other pages at a similar position in the same export. Use only numbers from the files.
2. For each page, list the top 5 queries it shows for (from the data, not guessed).
3. Write 3 title options (max 60 characters) and 1 meta description (max 155 characters) per page. Put the main query near the start, promise exactly what the page delivers, no clickbait, no year unless the page is dated.
4. Show the character count next to every title and description.
Rules:
- Don't invent clicks, CTR or "expected uplift". If a number isn't in the export, don't write one.
- If the page content doesn't answer the top query, say so instead of writing a better title for it.
```

## Tips
- Export at least 3 months, a week of data is too noisy for CTR.
- Change one batch of titles, then wait 2-4 weeks before judging. Search Console needs time to show the new CTR.
- If the top query and the page topic don't match, the fix is a new page, not a new title.

---
[All prompts](../README.md) · [gorkemkara.net/ai/seo-prompts](https://gorkemkara.net/ai/seo-prompts)
