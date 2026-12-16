---
name: keyword-research
description: "Research keywords for a topic or the whole site and save a prioritised list. Uses the SEOCloud connector. Use when the user asks for keyword research."
---

# Keyword research

1. Get the context. Turn the business, audience and goal into 3–6 seed topics (or use the user's seed).
2. Free first: `keyword_ideas` for each seed (Google Autocomplete). Group the ideas by intent: informational, commercial, transactional, navigational.
3. Drop ideas that don't fit the audience or goal. Keep at most ~100 candidates.
4. If budget allows, `keyword_metrics` (PAID, ~1–2 credits) on the shortlist in one batch of up to 100. Optionally one `keyword_research` call on the strongest seed for ideas autocomplete misses.
5. Cross-check `search_performance` (query, 90 days): mark keywords the site already gets impressions for.
6. Score: volume × intent fit ÷ difficulty, boosted when the site already ranks 4–30. For a newer site prefer KD under 30.
7. `save_keywords` into a list named for the topic (e.g. "Research – <topic>").
8. Report: top 15 keywords as a table (keyword, volume, KD, intent, current position, suggested page: existing URL or new), then 3 recommended next pieces of content.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
