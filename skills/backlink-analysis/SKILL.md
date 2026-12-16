---
name: backlink-analysis
description: "Review the site's backlink profile against competitors and find link opportunities. Uses the SEOCloud connector. Use when the user asks for backlink analysis."
---

# Backlink analysis

1. Context first; budget check: this workflow costs about 9 credits per domain.
2. `backlinks` (PAID) for the project's site, limit 50.
3. `backlinks` for the 1–2 closest competitors.
4. Compare referring-domain counts, dofollow share, anchor text mix (branded vs exact match vs generic) and spam signals.
5. Opportunities: referring domains that link to competitors but not to the site, grouped by type (directories, reviews/comparisons, resource pages, publications, communities). Suggest an outreach angle for each group based on the business's `positioning`.
6. Flag risks in the site's own profile (spammy domains, over-optimised anchors).
7. `append_log` the domains analysed.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
