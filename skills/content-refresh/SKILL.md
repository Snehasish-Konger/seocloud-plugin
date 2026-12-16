---
name: content-refresh
description: "Find pages losing clicks or rankings and plan how to refresh them. Uses the SEOCloud connector. Use when the user asks for content refresh."
---

# Content refresh

1. `search_performance` dimension `page`, days 90. Flag pages with the biggest negative `click_change`, and pages whose position worsened by more than 3.
2. For the top 5–8, `search_performance` dimension `query` to see which queries fell (compare `position_change`).
3. `page_audit` each page with its main query as `keyword`: outdated year in the title, thin sections, missing schema, broken links, slow or missing meta.
4. If budget allows, `serp_results` (PAID) for the 2–3 most valuable lost queries to see what now outranks the page and why (fresher, more complete, different format).
5. For each page: diagnosis in one line, then a refresh plan (sections to add or rewrite, title/meta update, internal links to add, whether to merge with a cannibalising page).
6. `track_keywords` the lost queries (free) and `append_log` the plan.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
