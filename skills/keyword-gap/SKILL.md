---
name: keyword-gap
description: "Find keywords competitors rank for where the project's site doesn't, and pick the ones worth targeting. Uses the SEOCloud connector. Use when the user asks for keyword gap."
---

# Keyword gap

1. Context first. Pick 1–3 competitors from `competitors` (or ask).
2. `keyword_gap` (PAID, ~4 credits each) per competitor, limit 200.
3. Merge results. Keywords several competitors share are stronger signals.
4. Filter out branded terms of competitors, off-audience topics and very high KD (over 70) unless the site is strong.
5. Cluster by topic. For each cluster: total volume, best keyword, whether an existing page could rank (from `search_performance`) or a new page is needed.
6. `save_keywords` into "Gap – <competitor>" and report the top 5 clusters with a recommended page for each.
7. `append_log` which competitors were compared.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
