---
name: seo-onboarding
description: "Set up a project's SEO context: learn the business, audience, goals, competitors and key pages, and save them to SEOCloud. Uses the SEOCloud connector. Use when the user asks for seo onboarding."
---

# SEO onboarding

Goal: a complete project context, so every later workflow is grounded in the business.

1. `list_projects`, then `get_project_context` for the chosen site.
2. Audit the home page with `page_audit` (free) to read the title, headings and copy. Use it to draft `business` and `positioning` yourself instead of asking blank questions.
3. Pull `search_performance` (query, 90 days) if Search Console is connected: the top queries show who actually arrives.
4. Ask the user only what you can't infer, in one short message: audience, the SEO goal (signups, sales, leads, readers), and 2–5 competitors they know.
5. If they don't know competitors and budget allows, call `serp_competitors` once (PAID, ~1–2 credits) and propose the 3–5 most relevant (skip marketplaces, Wikipedia, YouTube, Reddit unless they're true rivals).
6. Identify 3–8 key pages (home, pricing, main product/category pages, top blog posts from Search Console) with a one-line purpose each.
7. Save everything with one `update_project_context` call, `append_log: "Onboarding: context filled"`.
8. Show the user the saved summary and suggest the next workflow (usually `quick-wins`).

## Ground rules (every SEOCloud workflow)
- Start with `get_project_context`. If `missing` lists `business`, `audience` or `goal`, ask the user briefly (or run the `seo-onboarding` workflow) before spending anything.
- Read the `research_log` in the context. Don't buy research that's already there unless the user asks for fresh data.
- Prefer free tools: `search_performance`, `google_analytics`, `keyword_ideas`, `page_audit`, `site_audit`, `rank_tracking`, `list_saved_keywords`. When Google Analytics is connected, rank fixes by key events (conversions) as well as clicks. Tools marked PAID spend the user's plan credits.
- Before paid calls, check `budget_status`. If a plan would use more than about a quarter of what's left, say what it will cost and ask first.
- Paid results with `demo` set are sample data: say so and don't draw conclusions from them.
- Write back what you learn with `update_project_context` (competitors, key pages, notes) and log what you did with `append_log`.
- Finish with concrete actions the user can take, ranked by impact, not a data dump.
- Save the finished result with `save_report` (kind = this workflow's name, Markdown body with headings and tables) so it appears on the project's Reports page. Use `list_reports` first to compare with the previous run when there is one.
