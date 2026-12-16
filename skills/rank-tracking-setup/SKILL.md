---
name: rank-tracking-setup
description: "Choose which keywords to track for a site and set them up in SEOCloud rank tracking. Uses the SEOCloud connector. Use when the user asks for rank tracking setup."
---

# Rank tracking setup

1. Context first. `rank_tracking` to see what's already tracked.
2. Candidates: top queries by clicks and impressions from `search_performance` (90 days), saved lists (`list_saved_keywords`), and the main money keywords implied by the context's `goal`.
3. Pick 20–50: a mix of money keywords, striking-distance queries (positions 4–20) and brand terms. Avoid near-duplicates.
4. Explain the cost model: keywords Search Console covers are tracked free daily; the rest get paid checks on the user's chosen schedule.
5. After the user agrees, `track_keywords` (free to add).
6. `append_log` how many keywords are now tracked.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
