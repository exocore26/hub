# 🚀 MicroSaaS Opportunity Engine (MOE)

A small, local-first toolkit that **finds software pain points, scores them, drafts tiny MicroSaaS ideas, and launches and monitors the prototypes** it creates. It runs on a modest laptop with Python's standard library plus `requests`, and a free dashboard on GitHub Pages shows what is running.

> **Status: working proof of concept.** The pipeline runs end to end and has been hardened and tested. None of the prototype apps has a real customer yet, so the next milestone is validation, not more features.

## What it does

1. **Research:** pulls posts from Reddit and Hacker News (configured in `niches.json`) and keeps only those that show a real pain signal.
2. **Score:** ranks pain points by intent (1 to 5) plus community engagement, and scores each niche's feasibility (0 to 10).
3. **Ideate:** a local dashboard turns a pain point into a MicroSaaS concept (with an optional local LLM, otherwise a built-in rules engine).
4. **Scaffold:** one click exports a project folder and gives it a free port.
5. **Run and monitor:** a hub launches every registered project and reports live status to the dashboard below.

## The moving parts

| Part | Where | What it is |
| :--- | :--- | :--- |
| Discovery dashboard | `localhost:8080` | Add pain points, solve, export scaffolds |
| Hub launcher + status API | `127.0.0.1:9100` | Starts child apps, reports status |
| Child apps | `127.0.0.1:9000` and up | The prototype MicroSaaS apps |
| This page | GitHub Pages | Static status board that talks to *your own* machine's hub |

Everything that does work binds to **loopback only**. See `RUNBOOK.md` for exact commands, file layout, troubleshooting, and the safety model.

## The prototype apps

| App | Niche | Pain point |
| :--- | :--- | :--- |
| Notion PDF Exporter | Freelancers and agencies | Turning Notion records into clean, print-ready invoices |
| CleanUI Helper | Shopify merchants | Dashboard clutter from third-party upsell banners |
| LensFlow Studio | Freelance photographers | Scattered shoot management and call sheets |
| SyncBot Engine | Notion power users | Manual sync and notification chores (placeholder page so far) |

These are demonstrations with sample data. There is no real Notion integration, hosting, or payment layer yet.

## Roadmap

- ✅ **Foundation:** research pipeline, scoring, local dashboard, project scaffolding
- ✅ **Hardening:** loopback binding, output escaping, CSRF protection, input limits, security headers
- ✅ **Operations:** project registry, hub launcher, live status page, config-driven niches
- ⏭️ **Validation:** talk to five real people in one niche, pre-sell before building more
- ⏭️ **Packaging and payments:** a hosted or downloadable product with a free-tier payment link
- ⏭️ **Engine upgrades:** recurrence tracking across posts, Reddit OAuth, automated tests

## Credits

Developed in collaboration with Gemini by John Stokes.  
<sub>Security-audited, hardened &amp; extended with Claude &middot; 3 Oct 2026</sub>
