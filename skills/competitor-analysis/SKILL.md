---
name: competitor-analysis
description: "Analyse competitors' organic search: their traffic, top keywords and pages, and what the project can learn. Uses the SEOCloud connector. Use when the user asks for competitor analysis."
---

# Competitor analysis

1. Use competitors from the context. If none, `serp_competitors` (PAID, ~1–2 credits) and confirm 3–5 with the user, then save them with `update_project_context`.
2. `domain_overview` (PAID, ~2 credits each) for the project's site and each competitor.
3. For the 2 strongest competitors, `ranked_keywords` (PAID) with limit 100 to see their top keywords and pages.
4. Compare: traffic, keyword count, position spread; which topics and page types drive their traffic; where they're weak.
5. Report: a comparison table, the 3 biggest strategic takeaways, and 5 concrete moves (topics to cover, page types to build, SERPs to target).
6. Suggest running `keyword-gap` against the closest competitor next.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
