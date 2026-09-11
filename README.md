# Mudra

Mudra is a Generative Engine Optimization (GEO) platform. It measures how often a brand gets
mentioned in answers from ChatGPT, Claude, Perplexity and other AI assistants, explains why
competitors are being cited instead, and turns that into a ranked list of fixes for the brand's
website. It is built for early-stage startups and marketing teams who can see that AI assistants
have become a real discovery channel but have no way to measure or influence their position in it.

## What I built

This repository contains one application: `mudra-app`, a Next.js 16 app that is my own work. It was
developed incrementally over roughly 1,090 commits between May 2025 and April 2026 — the analysis
pipeline, scoring services, Prisma schema, API routes and dashboard were all written here rather
than adapted from a starter.

Being precise about what is not mine:

- **UI primitives.** `mudra-app/components/ui/` is [shadcn/ui](https://ui.shadcn.com) — generated
  components copied into the project by the CLI, as that library intends. About 33 of the current 38
  files arrived that way in the initial dashboard commit. The dashboard layouts, charts and
  feature components built on top of them are mine.
- **A collaborator.** Hong Xu contributed ~17 commits in October–November 2025, concentrated on the
  Content Lab campaign-generation feature. Everything else is mine (two git identities,
  `emirivero2006@gmail.com` and `ecolindiaz`, are both me; the `Nano`/`EmiCorleone` account is my
  own second account and appears mostly on merge commits).

Two things named in older documentation are **no longer in this repository**, and I want to be
explicit rather than leave stale references implying more code than exists:

- **`firegeo/`** was [FireGEO](https://github.com/mendableai/firegeo), an open-source SaaS starter.
  It was vendored in wholesale in a single commit (151 files, ~42k lines, August 2025) and removed
  in January 2026 once its useful pieces had been reimplemented in `mudra-app`. It was third-party
  boilerplate; I do not claim it. A vestigial `lib/firegeo-client.ts` and `/api/firegeo` route remain.
- **`llm/`** was a small Python FastAPI service doing FAISS semantic search over a scraped
  growth-marketing corpus. It was mine, and it was removed in the same January 2026 cleanup. Nothing
  in the current app calls it.

## Architecture

The app is a single Next.js deployment: React Server Components and client dashboard in the same
project as the API routes, with PostgreSQL underneath and several external APIs called from the
analysis services.

```
   Browser (dashboard / onboarding)
            │
            ▼
   Next.js App Router  ──  app/api/*  (auth, brand-profile, analysis, prompts, issues, cron)
            │
            ▼
   triggerAnalysisPipeline()      lib/services/analysis-pipeline.service.ts
            │
            ├──────────────┬──────────────────┐
            ▼              ▼                  ▼
      GEO analysis   Technical analysis   Competitor extraction
      (prompts run   (Firecrawl scrape →  (parse mentions and
       against LLM    DOMParser → 12-      citations out of the
       providers)     component scoring)   model responses)
            │              │                  │
            └──────────────┴──────────────────┘
                           ▼
              Prisma ORM  →  PostgreSQL
                           ▼
              Scores, deltas, ranked issues
                           ▼
                    Dashboard reads
```

A run starts when a user onboards a brand or a scheduled cron job fires. The pipeline generates
brand-specific test prompts, sends them to the AI providers, and in parallel scrapes and scores the
brand's site. Mentions and citations are extracted from the model responses to compute share of
voice against competitors. Everything is persisted through Prisma, so the dashboard renders from
stored runs and can compare a run against previous ones rather than recomputing on page load.

## Tech stack

- **Framework:** Next.js 16 (App Router)
- **Database:** PostgreSQL with Prisma ORM
- **Auth:** Custom auth system
- **UI:** React, Tailwind CSS, shadcn/ui
- **Agents:** Mastra for agent orchestration, E2B for sandboxed code execution
- **External APIs:** DirectGEO (AI visibility testing), Firecrawl (web scraping)

Key features: AI visibility testing across OpenAI, Anthropic and Google models; 12-component
technical health scoring (SEO, performance, accessibility); brand-specific prompt generation;
a parallel GEO + technical analysis pipeline; and a dashboard with historical comparisons.

## Running it locally

Requires Node.js 22+ and a PostgreSQL database.

```bash
cd mudra-app
npm install --force
npx prisma generate && npx prisma db push
npm run dev   # http://localhost:3000
```

Environment variables are documented in [docs/mudra-app/SETUP.md](docs/mudra-app/SETUP.md). The app
needs `DATABASE_URL` plus API keys for the AI providers and Firecrawl to run a full analysis.

## Documentation

Deeper documentation lives in [/docs](docs):

- [Architecture](docs/architecture) — system design and diagrams
- [Setup](docs/mudra-app/SETUP.md) — environment variables and first run
- [Implementation notes](docs/implementation) — per-feature write-ups
- [Deployment](docs/deployment) — Docker and Vercel guides
- [Troubleshooting](docs/mudra-app/DEV_TROUBLESHOOTING.md)
