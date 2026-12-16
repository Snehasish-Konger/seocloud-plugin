---
name: content-plan
description: "Read every page's queries from Google Search Console (Page ⇄ Query map) and turn them into a prioritised plan: overlaps to resolve, pages to expand, snippets to rewrite and pages to create. Uses the SEOCloud connector. Use when the user asks for content plan from search console."
---

# Content plan from Search Console

All free.

1. Context first, so priorities follow the business goal.
2. `page_query_map` view pages (90 days). Each page lists its queries by bucket: winning, page_one, striking, low_ctr, weak, and the queries it shares with other pages.
3. `page_query_map` view overlaps: searches where two of your pages split impressions. For each, pick the page that should own it; merge, redirect or re-target the other and fix internal links.
4. Then work page by page: **striking** queries (11–20) → expand the page for them; **low_ctr** → rewrite title and description; **weak** queries with real impressions and no good page → a new page.
5. For the top 10 items, say exactly which page to change or create, the main query, secondary queries from the map, and the search intent the page must match.
6. Offer `content-brief` for each new/refreshed page and `save_keywords` for the queries.
7. Output a table: page, action, queries, why, effort (S/M/L). Save it with `save_report` (kind content-plan).

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
