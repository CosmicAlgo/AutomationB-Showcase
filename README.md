# EtsyBot — Automated Digital Products Pipeline

> End-to-end autonomous pipeline: trend research → AI image generation → SEO copywriting → Etsy listing. Zero manual steps.

**[Live Demo](https://cosmicalgo.github.io/AutomationB-Showcase/)** · Built by [CosmicAlgo](https://github.com/CosmicAlgo)

---

## What it does

EtsyBot runs a fully automated weekly cycle to research trending Etsy niches, generate print-ready digital art, write SEO-optimised listings, and publish them directly to Etsy via the v3 API — with no human in the loop.

**5 pipeline stages. 3 AI integrations. 0 manual steps.**

---

## Pipeline

```
SCHEDULER (APScheduler / Cron)
│
├── Mon 08:00 → Research     — Google Trends + Gemini niche discovery
├── Tue 09:00 → Assets       — Leonardo.ai / HuggingFace FLUX image gen + 3 mockups
├── Every 6h  → SEO          — Gemini 2.0 Flash copywriting (title, 13 tags, description)
├── Wed 10:00 → Upload       — Etsy v3 API (draft → files → activate)
└── Sun 20:00 → Analytics    — Stats pull + niche score recalculation

Database: Supabase (PostgreSQL)    Logs: Rotating file (5 MB × 3)
```

---

## Tech Stack

| Layer | Tools |
|---|---|
| Language | Python 3.12 |
| AI / Generation | Gemini 2.0, Leonardo.ai, HuggingFace FLUX |
| Platform API | Etsy v3 (OAuth2 PKCE) |
| Database | PostgreSQL via Supabase |
| Scheduling | APScheduler |
| Reliability | Tenacity (exponential backoff) |
| Deployment | Docker + Railway |

---

## Key Features

- **OAuth2 PKCE** — Full browser-based auth flow with local callback server; tokens auto-refresh and persist to environment
- **AI Niche Discovery** — Gemini expands beyond seed keywords each cycle, surfacing emerging trends automatically
- **Multi-Mockup Generation** — 3 styled variations per product (cream, dark, multi-size) to fill Etsy's image gallery slots
- **Draft → Active Flow** — Listings created as drafts, files uploaded, then explicitly activated per Etsy's recommended workflow
- **Self-Improving** — Analytics feedback loop recalculates niche scores from real sales data; profitable niches get prioritised next cycle

---

## Showcase

The live page at [cosmicalgo.github.io/AutomationB-Showcase](https://cosmicalgo.github.io/AutomationB-Showcase/) documents the full architecture, pipeline steps, and feature set.

---

*Built by [Rahul Surya](https://github.com/CosmicAlgo) — Python, AI automation, and systems that run without babysitting.*
