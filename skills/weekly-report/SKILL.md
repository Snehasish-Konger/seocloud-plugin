---
name: weekly-report
description: "Produce a weekly SEO report for the project: clicks, impressions, rankings, wins, losses and next actions. Uses the SEOCloud connector. Use when the user asks for weekly seo report."
---

# Weekly SEO report

Free unless the user asks for competitor data.

1. Context first, so the report speaks to the business goal. `weekly_report` builds a data-complete draft in one call (and saves it); start from it and add the analysis below.
2. `search_performance` dimension `query`, days 7, then `page`, days 7. Each row includes change against the previous 7 days.
3. `rank_tracking` for tracked keywords: biggest gains and drops by `change`. If Google Analytics is connected, `google_analytics` (days 7) for organic sessions and key events, so wins and losses are tied to conversions.
4. Summarise in this order:
   - **Headline**: clicks and impressions this week vs last, one sentence on why.
   - **Wins**: top 5 queries/pages that grew.
   - **Losses**: top 5 that dropped, with a likely cause.
   - **New**: queries appearing for the first time (`is_new`).
   - **Next actions**: 3 specific tasks for this week, linked to other workflows (quick-wins, content-refresh, ctr-optimization).
5. Keep it to one screen. `append_log` "Weekly report <date>".

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
