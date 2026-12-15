# EMAVema Production MCP Servers & n8n Automation Pack

[![Official MCP Registry](https://img.shields.io/badge/Official%20MCP%20Registry-5%20Servers%20Live-22c55e)](https://registry.modelcontextprotocol.io/v0/servers?search=popzigo-droid)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-Zero--Proxy%20PPE-4f8cff)](https://apify.com/emavema)

Production **Streamable HTTP MCP Servers** (indexed in the [Official Model Context Protocol Registry](https://registry.modelcontextprotocol.io/v0/servers?search=popzigo-droid)) and **ready-to-import n8n workflow templates** powered by zero-proxy Apify APIs.

---

## 1. Live Streamable HTTP MCP Servers (Official MCP Registry)

Connect directly from **Claude Desktop, Cursor, VS Code, Windsurf, or OpenAI Agents** using your Apify Bearer token:

| Official Registry ID | Capabilities | Streamable HTTP `/mcp` Endpoint |
|---|---|---|
| `io.github.popzigo-droid/llms-txt-geo-ai-readiness-mcp` | Audit `robots.txt` for GPTBot/ClaudeBot/PerplexityBot, check `/llms.txt` & JSON-LD, auto-generate `/llms.txt` | `https://emavema--llms-txt-geo-ai-readiness-mcp.apify.actor/mcp` |
| `io.github.popzigo-droid/seo-keyword-research-mcp` | Google, YouTube & Amazon autocomplete keywords, long-tail A-Z expansion & topic demand | `https://emavema--ema-vies-private-trial-20261206.apify.actor/mcp` |
| `io.github.popzigo-droid/eu-company-web-intel-mcp` | EU-27 VAT (VIES) validation, Czech ARES company lookup & Web-to-Markdown | `https://emavema--eu-company-web-intel-mcp.apify.actor/mcp` |
| `io.github.popzigo-droid/apple-appstore-podcast-reviews-mcp` | Live Apple App Store reviews, ratings, top charts & Apple Podcasts metadata | `https://emavema--apple-appstore-podcast-reviews-mcp.apify.actor/mcp` |
| `io.github.popzigo-droid/global-sports-scores-odds-mcp` | Live ESPN scores, odds & Polymarket prediction market probabilities | `https://emavema--global-sports-scores-odds-mcp.apify.actor/mcp` |

### Quick MCP Config (Claude Desktop / Cursor / VS Code)

```json
{
  "mcpServers": {
    "eu-company-web-intel": {
      "url": "https://emavema--eu-company-web-intel-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "seo-keyword-research": {
      "url": "https://emavema--ema-vies-private-trial-20261206.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "geo-llms-txt-auditor": {
      "url": "https://emavema--llms-txt-geo-ai-readiness-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

## 2. Ready-to-Import n8n Workflow Templates (Zero-Proxy)

Import any workflow JSON directly into n8n (**Workflows → Import from File**) and set `APIFY_TOKEN`:

- **`01_n8n_remote_tech_ai_jobs_digest.json`** — Daily remote software/AI jobs digest from 5 live boards ([Remote Tech & AI Jobs Aggregator](https://apify.com/emavema/remote-jobs-live-aggregator), `$0.002/job`).
- **`02_n8n_b2b_domain_techstack_enricher.json`** — Webhook B2B enricher extracting 40+ tech stack signatures, MX/SPF/DMARC, RDAP dates & contacts ([Website Tech Stack & Contacts API](https://apify.com/emavema/website-techstack-dns-contact-intel), `$0.005/domain`).
- **`03_n8n_eu_eaa_wcag_gdpr_audit.json`** — Weekly European Accessibility Act (WCAG 2.1 AA) & pre-consent GDPR tracker scanner ([EU EAA & GDPR E-Shop Auditor](https://apify.com/emavema/eu-eaa-gdpr-eshop-auditor)).

---

## 3. 100% Offline Desktop & Android Utilities (One-Time License, Zero Telemetry)

Prefer lightweight local tools with no monthly subscriptions? Available directly via **Polar.sh** (instant ZIP download + SHA-256 checksums):

- **EMA ClipOCR AI v1.0 (EN/SK/CZ — €6.90):** Ultra-fast offline clipboard manager & screen-region OCR via Windows WinRT OCR — [Get Instant Download](https://buy.polar.sh/polar_cl_SU1RPU8sQHU8xgWrLzg3us85QzFIAgebZLuVl0G10d0)
- **EMA TurboCore AI v1.0 (EN/SK/CZ — €4.90):** 541 KB Windows RAM & foreground CPU optimizer — [Get Instant Download](https://buy.polar.sh/polar_cl_VpYS2MyAiYZkEaIZcDMmUgncgIqiGJaBor7bs1Kx2l8)
- **EMA Android Pro Sensor Toolkit 6-in-1 (€4.90):** Compass, Spirit Level, Wi-Fi Radar, Battery, Decibel & Magnifier APKs — [Get Instant Download](https://buy.polar.sh/polar_cl_OLhmPi5EAqCVn729ANOH8sxJSEqHPwmr5s1lz0SzqXp)
- **EMA Pets 3D v11.0 (€2.90):** Talking Safari & Lagoon Android + HTML5 edition — [Get Instant Download](https://buy.polar.sh/polar_cl_QcW8m9n88JbfBrIFi90jOuVkrWM13XPWaA1os0qVSgp)
