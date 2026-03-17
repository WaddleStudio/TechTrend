# TechTrend Briefing 📰

AI-driven weekly tech intelligence newsletter for engineering leaders — turning fragmented updates into actionable business insights.

> 400+ sources, 4 NotebookLM knowledge bases, 13 prompt templates — one briefing every Tuesday.

---

## What It Does

TechTrend Briefing saves CTOs and tech leads 5–10 hours per week of information tracking. Instead of monitoring hundreds of blogs, release notes, and pricing pages, subscribers get a curated weekly briefing with analysis and action items.

**Four knowledge domains** — AI models & tools, development frameworks, DevOps & infrastructure, and commercial/product trends. Each domain backed by a dedicated NotebookLM knowledge base (370+ curated sources total).

**Actionable, not just informative** — Every section includes concrete action items. "Cohere Embed v4 dropped" isn't useful; "Cohere Embed v4 dropped — here's how it affects your similarity search pipeline and what to do this week" is.

**Structured prompt system** — 13 battle-tested prompt templates ensure consistent, high-quality output across weekly reports, project impact analysis, competitor tracking, and monthly summaries.

**Zero-cost LLM strategy** — Runs entirely on existing subscriptions (Claude Pro + Gemini Pro + GPT Plus). No incremental API costs.

---

## Content Pipeline

```
400+ curated sources (docs, blogs, GitHub, reports)
  │
  ▼
4 NotebookLM Notebooks
  NB1: AI Models & Tools (130+ URLs)
  NB2: Dev Frameworks & Languages (70+ URLs)
  NB3: DevOps & Infrastructure (80+ URLs)
  NB4: Commercial & Product (90+ URLs)
  │
  ▼
13 Prompt Templates → Generate structured drafts
  │
  ▼
Human review + Claude refinement
  │
  ▼
Publish: Newsletter (Buttondown) + Web (Next.js) + Audio (optional)
```

---

## Weekly Briefing Structure

```
TechTrend Briefing — Week XX, 2026
├── 🔥 Top 3 This Week (< 2 min read)
├── 📊 AI Models & Tools (from NB1)
├── ⚙️ Frameworks & DevOps (from NB2 + NB3)
├── 💼 Commercial Insights (from NB4) [Pro only]
├── 🔮 Next Week Watch
└── 📎 Curated Links (5-10)
```

Target: 1,500–2,500 words, 5–8 minute read. Published every Tuesday.

---

## Tech Stack

| Layer | Choice |
|-------|--------|
| Knowledge Base | NotebookLM (4 notebooks) |
| Content Generation | Claude Sonnet (refinement) · Gemini Flash (drafts via NotebookLM) |
| Newsletter | Buttondown (free tier → paid) |
| Web Dashboard | Next.js (App Router) · Supabase |
| Payments | Stripe Billing |
| Deploy | Vercel |

---

## Prompt System

13 templates organized by knowledge domain:

| Domain | Prompts | Coverage |
|--------|---------|----------|
| NB1 AI | 1-A, 1-B, 1-C | Weekly trends, project impact analysis, competitor comparison |
| NB2 Frameworks | 2-A, 2-B | Version updates + security alerts, technical decision references |
| NB3 DevOps | 3-A, 3-B | Infrastructure changes + cost optimization, deployment strategy |
| NB4 Commercial | 4-A, 4-B, 4-C | SaaS trends, market deep-dives |
| Monthly | M-1 | Monthly summary + predictions + gap analysis |
| Audio | AO-1 | Podcast-style overview (English, 10–15 min) |

All prompts enforce: structured output, context injection, negative confirmation ("no impact = say no impact"), actionable recommendations, Traditional Chinese with English technical terms.

Full templates: [`fleet-command/NotebookLM-Weekly-Briefing-Prompts.md`](https://github.com/WaddleStudio/fleet-command)

---

## Business Model

| Plan | Price | Content |
|------|-------|---------|
| Free | $0 | Monthly summary (1/month), selected public articles |
| Pro | $9/mo | Full weekly briefing, archive search, audio version |
| Team | $29/mo (5 seats) | Pro + custom watchlists, Slack/Discord push, API access |
| Enterprise | $99–199/mo | Team + custom vertical reports, dedicated analyst time |

---

## Roadmap

```
Phase 0 ✅  Knowledge bases built, prompt system complete, internal pilot
Phase 1     50 free subscribers, public launch
Phase 2     10 paying users, Pro plan validation
Phase 3     $500 MRR, agent automation (SourceMonitor, DraftWriter, Publisher, FeedbackBot)
Phase 4     $2K MRR, Team/Enterprise plans, vertical expansion
```

---

## Agent Automation (Phase 3)

Four agents to be built on the Discord + Notion orchestration layer:

| Agent | Trigger | Function |
|-------|---------|----------|
| SourceMonitor | Daily cron | Detect new content from RSS + GitHub releases |
| DraftWriter | Weekly cron (Sun) | Generate structured draft from NotebookLM outputs |
| Publisher | Manual approval | Format → Newsletter API → Web deploy → Discord |
| FeedbackBot | Weekly cron (Fri) | Collect open rates, click rates, reader feedback |

---

## Content Calendar

| Day | Action |
|-----|--------|
| Monday | Generate draft + editorial review |
| Tuesday AM | Publish newsletter + web |
| Tuesday PM | Generate audio overview (optional) |
| Friday | Collect reader feedback + log gaps |
| Month-end | Monthly summary + source cleanup |

---

## Cross-Product Integration

Part of the [Waddle Studio](https://github.com/WaddleStudio) product portfolio.

TechTrend is a standalone B2B product. As a secondary benefit, intelligence gathered during content production feeds back into other Waddle Studio projects' technical decisions (framework updates, pricing changes, security alerts).

Full spec: [`fleet-command/TechTrend-Briefing-Spec.md`](https://github.com/WaddleStudio/fleet-command)

---

## Development

```bash
# Prerequisites
Node.js 20+

# Web Dashboard
npm install
cp .env.example .env  # fill in Supabase, Stripe, Buttondown keys
npm run dev
```

---

## Legal

- All analysis is original editorial content
- Source citations via links, no verbatim reproduction
- AI-generated content reviewed by human editor before publication
- Financial information (CardSense-related) includes disclaimers

---

## License

Proprietary. All rights reserved.

---

*Maintained by [Waddle Studio](https://github.com/WaddleStudio) | Spec: [TechTrend-Briefing-Spec.md](https://github.com/WaddleStudio/fleet-command)*
