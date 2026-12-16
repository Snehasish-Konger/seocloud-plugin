---
name: quick-wins
description: "Find striking-distance queries in Search Console (positions 4–20 with real impressions) and say exactly how to push each to page 1 top 3. Uses the SEOCloud connector. Use when the user asks for quick wins (striking distance)."
---

# Quick wins (striking distance)

All free.

1. `search_performance` dimension `query`, days 28 (use 90 for low-traffic sites), limit 500.
2. Keep queries with position 4–20 and impressions above the site's median. Rank by impressions × (21 − position).
3. For the top 10–15, find the ranking page: `search_performance` dimension `page`, and match on topic. If unclear, say so.
4. `page_audit` each ranking page with the query as `keyword`. Note whether the query is in the title, H1, first paragraph and meta description; check word count, internal links and schema.
5. For each query give a specific fix: new title (under 60 chars), meta description, the H2 or section to add, and 2–3 internal links to add from named pages.
6. Offer to `track_keywords` the chosen queries (free) so progress shows up in rank tracking.
7. `append_log` a one-liner and save the queries with `save_keywords` (list "Quick wins").

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
