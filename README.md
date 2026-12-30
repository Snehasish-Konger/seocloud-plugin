# SEOCloud for Claude

SEO work on your own data, in plain words. This plugin connects Claude to [SEOCloud](https://app.seocloud.dev) and adds 13 workflows that run on your Search Console, Analytics and market data.

## What you need

- A SEOCloud account with at least one project (one website). Sign up at [app.seocloud.dev](https://app.seocloud.dev).
- For Search Console and Analytics data, connect them in the project's Integrations page.

When you first use the plugin, Claude asks you to sign in to SEOCloud. Your data stays in your SEOCloud account; the plugin stores nothing itself.

## Install

In Claude Code:

```
/plugin marketplace add Snehasish-Konger/seocloud-plugin
/plugin install seocloud-dev@seocloud
```

## Use with any MCP client

SEOCloud is a hosted MCP server, so any client that supports remote servers can use it without this plugin:

- URL: `https://app.seocloud.dev/api/mcp`
- Transport: Streamable HTTP
- Auth: OAuth. Your client opens a SEOCloud sign-in the first time.

Example config:

```json
{
  "mcpServers": {
    "seocloud": { "url": "https://app.seocloud.dev/api/mcp" }
  }
}
```

### Cursor

[Add SEOCloud to Cursor](https://cursor.com/install-mcp?name=seocloud&config=eyJ1cmwiOiJodHRwczovL2FwcC5zZW9jbG91ZC5kZXYvYXBpL21jcCJ9), then sign in when Cursor asks. This repo is also a Cursor plugin with the same workflows as skills.

### Gemini CLI

```
gemini extensions install https://github.com/Snehasish-Konger/seocloud-plugin
```

Then sign in to SEOCloud when Gemini CLI asks.

## Workflows

| Skill | What it does |
| --- | --- |
| `seo-onboarding` | Learns the business, audience, goals, competitors and key pages, and saves them to the project |
| `keyword-research` | Finds and scores keywords for a topic, then saves the best to a list |
| `quick-wins` | Pages ranking 4–20 that a small change could push to page one |
| `ctr-optimization` | Pages with impressions but few clicks, with new titles and descriptions |
| `content-plan` | A prioritised list of pages to write next |
| `content-brief` | A brief for one page: intent, outline, questions, internal links |
| `content-refresh` | Pages losing traffic and what to update |
| `competitor-analysis` | How the site compares with its competitors, and what to do about it |
| `keyword-gap` | Keywords competitors rank for that the site doesn't |
| `backlink-analysis` | The site's backlink profile against competitors, with outreach ideas |
| `technical-audit` | Crawl and indexing problems, ranked by impact |
| `rank-tracking-setup` | Picks the keywords worth tracking and starts tracking them |
| `weekly-report` | What changed this week and what to do next |

Ask in plain words, for example:

- "Find quick wins for my site"
- "Run a keyword gap against example.com"
- "Write a content brief for \"technical seo audit\""

Docs: https://seocloud.dev/docs · Support: https://seocloud.dev/contact

## Free and paid tools

Search Console, Analytics, autocomplete ideas, page and site audits, rank tracking from Search Console and saved keywords are free. Market data (keyword volumes, domain overview, keyword gap, backlinks, live SERPs) uses your plan's credits; the workflows check your balance first and ask before larger spends. Free accounts see only the free tools.

## Privacy

See the [SEOCloud privacy policy](https://seocloud.dev/privacy).

## License

MIT
