# 03 · Crawled, not indexed triage

Sort the "Crawled - currently not indexed" list into fix, merge, noindex and leave, with a reason for each URL.

**Use it when:** Search Console shows a growing "Crawled - currently not indexed" list and you don't know which ones matter.

**You provide:** the URL list exported from Search Console → Pages → "Crawled - currently not indexed", and access to the site (or the page content) so the agent can read each URL

**You get:** Every URL in one of 4 buckets with a one-line reason, and the exact change for the ones worth fixing.

## Prompt
```
You are a technical SEO. I'm giving you the "Crawled - currently not indexed" export from Google Search Console. Read each URL.
Put every URL in one bucket:
- FIX: a page that should rank but is thin, duplicated in its title/H1, or missing internal links. Say exactly what to add or change.
- MERGE: near-duplicate of another page. Name the page it should be merged into and 301 to.
- NOINDEX: pages that should never be in search (filters, tag pages with 1 post, internal search, thank-you pages). Say which rule or template to change.
- LEAVE: fine as is, Google will get to it or it doesn't matter. Say why.
Rules:
- Read the page before deciding. No bucket based on the URL alone.
- Don't promise indexing. Say what improves the chance, not "this will get indexed".
- Group repeated patterns (e.g. all /tag/ pages) into one row with one fix.
```

## Tips
- Search Console shows up to 1,000 example URLs per report. Export them, don't copy from the screen.
- Patterns matter more than single URLs. One template fix can clear hundreds of rows.
- After fixing, use "Validate fix" in the report instead of requesting indexing URL by URL.

---
[All prompts](../README.md) · [gorkemkara.net/ai/seo-prompts](https://gorkemkara.net/ai/seo-prompts)
