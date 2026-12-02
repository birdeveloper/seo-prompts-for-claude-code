<p align="center"><img src="assets/banner.png" alt="SEO prompts for Claude Code: 6 prompts that work on your Search Console data" width="100%"></p>

# SEO Prompts for Claude Code

Six SEO prompts that work on your own Google Search Console exports: low CTR titles, long question pages, "crawled, not indexed" cleanup, internal links, first paragraphs for AI answers and content gaps. Use them as Claude Code slash commands or paste them into any chat assistant.

**Full guide and updates:** [gorkemkara.net/ai/seo-prompts](https://gorkemkara.net/ai/seo-prompts)

## What's inside

| # | Prompt | What it does | Input |
|---|---|---|---|
| 01 | [Low CTR title rewrite](prompts/01-low-ctr-title-rewrite.md) | Finds pages on page 1 with few clicks and rewrites title + meta description | Queries.csv, Pages.csv |
| 02 | [Long question page plan](prompts/02-long-question-page-plan.md) | Turns 8+ word queries into one page per real question | regex-filtered Queries.csv, your URLs |
| 03 | [Crawled, not indexed triage](prompts/03-crawled-not-indexed-triage.md) | Sorts every URL into fix, merge, noindex or leave, with a reason | "Crawled - currently not indexed" export |
| 04 | [Internal link suggestions](prompts/04-internal-link-suggestions.md) | Finds the pages and exact sentences that should link to a target page | target URL, Pages.csv, site content |
| 05 | [First paragraph for AI search](prompts/05-ai-search-first-paragraph.md) | Rewrites the opening so AI answers and snippets can quote it | page + the question |
| 06 | [Content gaps from Search Console](prompts/06-content-gaps-from-search-console.md) | Finds queries you show up for with no page about them | 12 months Queries.csv, Pages.csv |

Every prompt says: use only numbers from the files, no invented search volume, no "expected uplift".

## Quick start

**1. Export from Search Console**
- Performance → Search results → pick the date range → Export → Download CSV. Unzip, you need `Queries.csv` and `Pages.csv`.
- For long questions (02): Add filter → Query → Custom (regex) → `^(?:\S+\s+){7,}\S+$` → Export.
- For 03: Indexing → Pages → "Crawled - currently not indexed" → Export.

**2a. Claude Code (slash commands)**
```bash
# project-level
mkdir -p .claude/commands
cp claude-code-commands/*.md .claude/commands/

# or user-level, every project
mkdir -p ~/.claude/commands
cp claude-code-commands/*.md ~/.claude/commands/
```
Put the CSV files in your project folder, then run for example:
```
/low-ctr-title-rewrite exports/Queries.csv exports/Pages.csv, min 100 impressions
/long-question-page-plan exports/long-queries.csv, sitemap at https://example.com/sitemap.xml
```
Whatever you type after the command is passed in as `$ARGUMENTS`.

**2b. Any chat assistant (Claude, ChatGPT, Gemini…)**
Open a file in [`prompts/`](prompts/), copy the block under **Prompt**, attach the CSV.

## Examples

- **01 Low CTR:** attach 3 months of Queries.csv + Pages.csv. Expect a short table of pages at position 1-10 with low CTR, their top queries from the file, and 3 title options with character counts.
- **02 Long questions:** attach the regex-filtered export and your sitemap URL. Expect question groups, "existing page X already answers this" or a planned page with H1, direct answer and H2s.
- **03 Crawled, not indexed:** attach the export. Expect patterns first ("all /tag/ pages: noindex the tag template"), then single URLs with a reason.

## Tips

- One question = one page. A single post that tries to answer 20 questions answers none of them well.
- The first paragraph is what gets quoted. Answer the question there, no intro.
- Schema should match what the page actually is. FAQ schema on every page isn't a strategy.
- Link new pages from the 3 pages that already get the most clicks, that's how they get crawled fast.
- Change one batch, wait 2-4 weeks, then look at Search Console again.

## Works with

Claude Code (custom slash commands in `.claude/commands/`) and any chat assistant that accepts file uploads. The input is always a plain Search Console CSV export, no paid SEO tool needed.

## More

App development prompts (sketch to screen, screen transitions, App Review precheck): [birdeveloper/ai-prompts-for-app-developers](https://github.com/birdeveloper/ai-prompts-for-app-developers)

## Contributing

Better wording or a new SEO use case? Open an issue or a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---
Made by [Gorkem Kara](https://gorkemkara.net) · new prompt sets every week: X / Instagram / Threads [@gorkemkaranet](https://x.com/gorkemkaranet)
