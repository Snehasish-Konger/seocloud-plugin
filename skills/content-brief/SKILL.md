---
name: content-brief
description: "Write an SEO content brief for a target keyword: intent, outline, questions to answer, competitors to beat, internal links. Uses the SEOCloud connector. Use when the user asks for content brief."
---

# Content brief

1. Context first; confirm the target keyword and the page type (blog post, landing page, comparison, guide).
2. `keyword_ideas` on the keyword (free) for related questions and modifiers.
3. `serp_results` (PAID, under 1 credit) for the live top 10: note the dominant format, angle and length, and SERP features.
4. Optionally `keyword_metrics` on the main keyword plus 10–20 secondaries in one call.
5. `page_audit` the top 2–3 competing URLs only if they're on the project's domain; for external pages work from the SERP titles.
6. Check `search_performance` and `list_saved_keywords` so the brief doesn't cannibalise an existing page. If one already targets this, recommend refreshing it instead (see `content-refresh`).
7. The brief: search intent; target and secondary keywords; suggested title and meta; H1; outline of H2/H3s with what each section must cover; questions to answer (FAQ); 3–6 internal links from the context's `key_pages` and ranking pages; the angle that beats the current top 3 given the business's `positioning`; word count range; schema type.
8. `append_log` the brief's keyword.

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
