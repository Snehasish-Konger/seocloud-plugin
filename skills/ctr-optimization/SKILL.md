---
name: ctr-optimization
description: "Find queries and pages with low click-through rate for their position and rewrite titles and meta descriptions. Uses the SEOCloud connector. Use when the user asks for ctr optimisation."
---

# CTR optimisation

All free.

1. `search_performance` by `query` and by `page`, 28 days.
2. Expected CTR by position (rough): 1 → 28%, 2 → 15%, 3 → 10%, 4 → 7%, 5 → 5%, 6–10 → 2–4%. Flag rows in positions 1–10 with at least 100 impressions and CTR under half the expectation.
3. For each flagged page, `page_audit` it to read the current title and description.
4. Write 2 alternatives each: title under 60 chars with the main query near the start and a concrete hook (number, year, benefit, differentiator from the context's `positioning`); description 140–155 chars that answers the intent and ends with a reason to click.
5. Never promise what the page doesn't deliver. Keep the brand voice from `notes`.
6. Present as a before/after table with the expected click gain (impressions × (expected − actual CTR)).
7. `append_log` the pages you rewrote so a later run can measure the effect.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
