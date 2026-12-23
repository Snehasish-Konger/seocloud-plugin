---
name: technical-audit
description: "Run on-page and technical SEO checks across the site's key pages and produce a prioritised fix list. Uses the SEOCloud connector. Use when the user asks for technical audit."
---

# Technical audit

All free.

1. Start with `site_audit` for the latest audit; use `site_audit_run` if there is none or it is over a week old. It covers every page in the sitemap and site-wide problems.
2. Then `page_audit` the context's `key_pages` and the top 10 pages by clicks from `search_performance` with their main query as `keyword`, for keyword-level checks.
3. `index_status` (or `index_status_check` if it is empty or older than a week) to find pages Google hasn't indexed; read each page's coverage state for the cause.
4. Collect issues by severity: errors (noindex on important pages, missing titles, broken canonical, 4xx/5xx links), warnings (duplicate or long titles, missing meta, multiple H1s, missing alt text, no schema), notices.
5. Group duplicates across pages so the user fixes patterns, not 40 lines.
6. Output: top 10 fixes ranked by impact × effort, each with the affected pages and exactly what to change. After the user fixes pages, offer `submit_indexnow` for them (Bing and others) and tell them to request indexing in Google Search Console.
7. `append_log` the audit date and page count.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
