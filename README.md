# Kitforge Tech Stack Lookup — MCP server

A remote [MCP](https://modelcontextprotocol.io) server that tells an AI agent what any website runs on:
CMS, ecommerce platform, frameworks, analytics, payments, hosting/CDN, plus DNS, email provider, SPF/DMARC,
registrar and domain age — from one call.

- **Endpoint (Streamable HTTP):** `https://kitforge-techstack-api.kitforgelabs.workers.dev/mcp`
- **Auth:** optional — without a key you get **3 trial lookups per day**; with a key, `Authorization: Bearer <API key>`
- **Free key (50 lookups, no sign-up):** https://kitforge-techstack.pages.dev/
- **Pricing:** prepaid credits that never expire — 2,000 lookups $5 · 10,000 $19 · 50,000 $79. Failed lookups are not charged.
- **Docs, HTTP API and key dashboard:** https://kitforge-techstack.pages.dev/

## Use it in Claude Desktop / Cursor

```json
{
  "mcpServers": {
    "kitforge-techstack": {
      "type": "http",
      "url": "https://kitforge-techstack-api.kitforgelabs.workers.dev/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

Then ask: *"What tech stack does example-shop.com use?"* or *"Which of these 20 domains run Shopify?"*

## What it reads
Only public pages and public DNS/RDAP records. Registrant contact data and personal profiles are never returned.
Detection uses the open-source webappanalyzer fingerprints (GPL-3.0).

This repo holds the [MCP Registry](https://registry.modelcontextprotocol.io) listing (`server.json`) and the GitHub
Action that publishes it. Built and operated with AI assistance.

---

# Kitforge Chart API — MCP server (`chart/`)

Turn numbers into a clean chart image (bar, line, pie, doughnut, sparkline) with a permanent public URL you can put in an
email, Slack/Discord message, PDF or README — from any AI agent.

- **Endpoint (Streamable HTTP):** `https://kitforge-chart-api.kitforgelabs.workers.dev/mcp` · tools `make_chart`, `check_credits`
- **Auth:** optional — **10 trial charts per day** without a key; with a key, `Authorization: Bearer <key>` (the same Kitforge key and credits as the Tech Stack API)
- **Docs + free in-browser playground:** https://kitforge-charts.pages.dev/
- **Pricing:** 2,000 charts $5 · 10,000 $19 · 50,000 $79 (one-time, never expire). The same chart again is free.

Listing: [`chart/server.json`](chart/server.json), published by `.github/workflows/publish-chart.yml`.
