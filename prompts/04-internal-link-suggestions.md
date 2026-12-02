# 04 · Internal link suggestions

Find where a page should be linked from on your own site, with the exact sentence and anchor text.

**Use it when:** You published a page and it gets no impressions, or an important page sits deep with few links pointing to it.

**You provide:** the target URL, Search Console Pages.csv (to know your strongest pages), and access to the site or its content files

**You get:** 5-10 existing pages that should link to the target, the sentence on each where the link fits, and the anchor text.

## Prompt
```
You are a technical SEO. Target page: [URL]. I'm giving you Pages.csv from Search Console and access to my site content.
1. Read the target page and write its main topic in one sentence.
2. Find 5-10 existing pages on my site that are about a related topic AND have the most clicks or impressions in Pages.csv.
3. For each one, quote the exact sentence where a link to the target fits naturally and give the anchor text (3-6 words, describes the target, not "click here").
4. If no natural sentence exists on a page, propose one new sentence instead of forcing the link.
Rules:
- Only pages that really are related. No links from the footer or sidebar.
- Max one link to the target per page.
- Don't change the meaning of the existing text.
```

## Tips
- Links from pages that already get clicks get the new page crawled faster.
- Vary the anchor text a little, the same exact phrase on 10 pages looks automated.
- Run it again for every new page, it takes a minute and it's the cheapest SEO there is.

---
[All prompts](../README.md) · [gorkemkara.net/ai/seo-prompts](https://gorkemkara.net/ai/seo-prompts)
