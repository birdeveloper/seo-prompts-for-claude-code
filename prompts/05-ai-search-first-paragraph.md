# 05 · First paragraph for AI search

Rewrite the opening of a page so AI answers and featured snippets can quote it directly.

**Use it when:** A page answers a question well but the answer is buried under an intro, so AI answers and snippets quote someone else.

**You provide:** the page (URL or text) and the question it should answer (ideally a real query from Search Console)

**You get:** A new first paragraph that answers the question in the first 1-2 sentences, plus what to move or cut from the old intro.

## Prompt
```
You are an editor optimizing a page for AI answers (ChatGPT, Perplexity, Google AI Overviews) and featured snippets.
Page: [URL or pasted text]. Question it should answer: [question].
1. Write a new first paragraph, 40-60 words. The first sentence answers the question directly. The second gives the one detail or condition that matters most.
2. Use the exact terms from the question once, naturally.
3. Say what to cut or move from the current intro (anecdotes, "in this article we will", history).
4. Suggest the H2 structure below it in max 5 headings, each answering one follow-up question.
Rules:
- Only facts that are already on the page. If the page doesn't actually answer the question, say so.
- No "In today's world", no "Great question", no filler.
```

## Tips
- Pick the question from real Search Console queries, not from your head.
- Keep the paragraph self-contained: it should make sense if it's the only thing quoted.
- Schema should match what the page is (Article, HowTo, Product). FAQ schema on every page doesn't help.

---
[All prompts](../README.md) · [gorkemkara.net/ai/seo-prompts](https://gorkemkara.net/ai/seo-prompts)
