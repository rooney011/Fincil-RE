# Fincil

**An AI financial council that debates your purchases before you make them.**

Tell Fincil what you want to buy. A deterministic finance engine works out whether you can afford it, two AI personas argue over it using your real transaction history, and a third delivers the verdict. You can accept, decline, or appeal with new information.

**Live app:** [fincil-re.vercel.app](https://fincil-re.vercel.app)

[![Fincil landing page introducing the Miser, the Visionary, and the Twin](docs/images/landing.png)](https://fincil-re.vercel.app)

> Fincil is not financial advice.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Local Development Setup](#local-development-setup)
  - [1. Clone and Install](#1-clone-and-install)
  - [2. Configure Supabase](#2-configure-supabase)
  - [3. Apply the Database Migrations](#3-apply-the-database-migrations)
  - [4. Set Environment Variables](#4-set-environment-variables)
  - [5. Run the App](#5-run-the-app)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
- [Data Access Matrix](#data-access-matrix)
- [Debate Pipeline](#debate-pipeline)
- [Council Memory](#council-memory)
- [Deployment](#deployment)
- [Environment Variables Reference](#environment-variables-reference)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────┐
│                   Browser / Client                   │
└──────────────────────────┬───────────────────────────┘
                           │ HTTPS (debates stream over SSE)
┌──────────────────────────▼───────────────────────────┐
│                 Next.js 16 (App Router)              │
│                                                      │
│  middleware.ts    → Session refresh, auth routing    │
│  Server Actions   → Transactions, goals, settings    │
│  /api/debate      → Finance math + streamed debate   │
│  /api/appeal      → Re-debate with new information   │
│  /api/decide      → Accept or decline a verdict      │
│  /api/analysis/*  → Questions about your spending    │
│                                                      │
│  lib/finance/     → Deterministic affordability math │
│  lib/ai/          → Personas, debate loop, memory    │
└───────┬──────────────┬───────────────┬───────────────┘
        │              │               │
    Supabase        OpenAI          Gemini
    Auth +          gpt-4o-mini     gemini-embedding-001
    Postgres        (all roles)     (768-dim vectors)
    + pgvector
        │
        ├─ profiles, transactions, savings_goals
        ├─ council_sessions, appeals
        ├─ emi_commitments, dashboard_nudges
        └─ council_memories (optional memory backend)
```

There is no separate backend service. Everything runs in one Next.js app against one Supabase project.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 16 (App Router, Server Components, Server Actions) |
| **UI** | React 19, Tailwind CSS 4, shadcn, Base UI |
| **Charts** | Recharts 3 |
| **Validation** | Zod 4 |
| **Authentication** | Supabase Auth (passwordless magic links) |
| **Database** | Supabase Postgres with Row Level Security |
| **Vector search** | pgvector, cosine similarity over 768-dim embeddings |
| **LLM** | OpenAI `gpt-4o-mini` through the Vercel AI SDK 6 |
| **Embeddings** | Google `gemini-embedding-001` |
| **Council memory (optional)** | pgvector, AgentMem, DinoMem, or Mem0 |
| **Testing** | Vitest |
| **Deployment** | Vercel |

---

## Features

### The Council
- **The Miser** argues the risk and cites your own spending back at you.
- **The Visionary** argues the long-term upside.
- **The Twin** judges the debate and returns an approved or rejected verdict with its reasoning.
- A **referee** can end the debate early, from round two onward, once one side has clearly won.
- Persona turns stream to the browser as they are written.

### Deterministic Finance Engine
- Surplus, estimated EMI (monthly installment), and a safety rating are computed in plain TypeScript before any LLM call.
- The personas are instructed to treat that math as ground truth.
- Purchases under ₹1,000, or under 5% of your monthly surplus, are approved without a debate.

### Appeals
- Challenge a verdict with new information, up to five times per debate.
- Income mentioned in an appeal is extracted automatically. One-time income is logged as a transaction. Recurring income counts toward that round's math but does not change your saved profile.

### EMI Tracking
- Accepting an EMI purchase adds the installment to your monthly expenses for 12 months.
- Matured EMIs are removed the next time you run a debate, appeal, or decision. Settings also has a manual recalculate button.

### Transactions and Goals
- Add transactions by hand or import a CSV of up to 2,000 rows. Columns are auto-detected and missing categories are guessed from the description.
- Transactions are embedded so the council can find spending related to the purchase.
- Active savings goals are included in every debate.

### Dashboard and Analysis
- **This Week** summarizes spend, top category, biggest expense, and goals on track.
- **Miser nudge**: a one-line observation, at most one per week, when your surplus is under ₹5,000 or a category is running at 1.5× last month's pace.
- Category charts, plus a question box that answers from your last 90 days of transactions.

### Shareable Verdicts
- Each debate has a public page at `/share/[sessionId]` with a generated social preview image. The owner's name and user ID are left out.

### Demo Data
- New users can start with 60 days of sample transactions and two goals, then clear them from Settings.

---

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Node.js | 22+ | The Supabase client throws on Node 20, which has no native WebSocket |
| pnpm | 10+ | pnpm 9 rejects this repo's `pnpm-workspace.yaml` |
| Supabase project | — | Provides auth, Postgres, and pgvector |
| OpenAI API key | — | Debates, verdicts, appeals, nudges, and analysis |
| Google Gemini API key | — | Embeddings |

---

## Local Development Setup

### 1. Clone and Install

```bash
git clone https://github.com/rooney011/Fincil-RE.git
cd Fincil-RE
pnpm install
```

### 2. Configure Supabase

1. Create a project at [supabase.com](https://supabase.com).
2. Under **Authentication**, make sure the **Email** provider is enabled. Fincil signs users in with magic links only.
3. Under **Authentication → URL Configuration**, set the **Site URL** to `http://localhost:3000` and add `http://localhost:3000/**` to the **Redirect URLs**. The wildcard is needed because the callback URL carries a `?next=` parameter.
4. Copy the project URL, anon key, and service role key from the project's API settings.

### 3. Apply the Database Migrations

Run each file in `supabase/migrations/` in the Supabase SQL Editor, in filename order:

| Migration | Adds |
|---|---|
| `20260515000000_init.sql` | Core tables, pgvector, transaction search, RLS policies |
| `20260515010000_appeals_finance_snapshot.sql` | Finance snapshot on appeals |
| `20260516000000_demo_data_flag.sql` | `is_demo` flag on transactions and goals |
| `20260518000000_collapse_goal_status.sql` | Goal status reduced to `active` or `done` |
| `20260518010000_share_reasoning.sql` | Stored verdict reasoning |
| `20260518020000_emi_commitments.sql` | EMI tracking and baseline expenses |
| `20260518030000_dashboard_nudges.sql` | Weekly nudge cache |
| `20260611000000_council_memories.sql` | Only needed for `MEMORY_PROVIDER=pgvector` |

### 4. Set Environment Variables

Copy the template:

```bash
cp .env.example .env.local
```

Then fill in these values:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
OPENAI_API_KEY=your-openai-key
GOOGLE_GENERATIVE_AI_API_KEY=your-gemini-key
```

All five are required, and the app throws an error if any are missing. See the [Environment Variables Reference](#environment-variables-reference) for optional settings.

### 5. Run the App

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000), sign in with your email, and complete onboarding. Choose the sample data option to try a debate right away.

| Command | Purpose |
|---|---|
| `pnpm dev` | Start the development server |
| `pnpm build` | Create a production build |
| `pnpm start` | Serve the production build |
| `pnpm test` | Run the unit tests once |
| `pnpm test:watch` | Run the unit tests in watch mode |
| `pnpm typecheck` | Type-check without emitting files |
| `pnpm lint` | Run ESLint |

---

## Project Structure

```
Fincil-RE/
├── .env.example                   # Template for .env.local
├── middleware.ts                  # Runs the session and routing rules on each request
├── docs/images/                   # README images
├── notes/                         # Memory benchmark write-ups, scripts, raw results
├── BENCHMARK_TODO.md              # Memory benchmark plan and status
├── supabase/
│   └── migrations/                # Database schema, in filename order
└── src/
    ├── app/
    │   ├── page.tsx               # Landing page
    │   ├── (auth)/                # sign-in, sign-up
    │   ├── (app)/                 # Signed-in area
    │   │   ├── dashboard/         # Weekly summary, nudge, goals, recent debates
    │   │   ├── council/           # Ask, watch the debate, appeal, decide
    │   │   ├── transactions/      # List, add, CSV import
    │   │   ├── analysis/          # Charts and question box
    │   │   ├── goals/             # Savings goals
    │   │   └── settings/          # Profile, EMI recalculation, demo data
    │   ├── onboarding/            # Profile wizard and demo data
    │   ├── share/[sessionId]/     # Public verdict page and preview image
    │   ├── auth/callback/         # Magic-link callback
    │   └── api/                   # debate, appeal, decide, analysis/ask
    ├── components/
    │   ├── shell/                 # Sidebar, topbar, page header
    │   └── ui/                    # Shared UI components
    └── lib/
        ├── env.ts                 # Validated env vars and feature flags
        ├── ai/
        │   ├── debate.ts          # Debate loop, referee, Twin verdict
        │   ├── personas.ts        # System prompts
        │   ├── stream-protocol.ts # SSE event types, encoder, decoder
        │   ├── embeddings.ts      # Gemini embeddings
        │   ├── extract-income.ts  # Income extraction for appeals
        │   ├── memory.ts          # Selects the memory backend
        │   └── memory-*.ts        # Shared types and one file per backend
        ├── finance/
        │   ├── engine.ts          # Affordability math
        │   └── emi-commitments.ts # EMI recording and expiry
        ├── insights/              # Weekly summary and Miser nudge
        ├── csv/                   # CSV parser
        ├── demo/                  # Sample data generator
        ├── db/                    # Database types
        └── supabase/              # Browser, server, admin, middleware clients
```

---

## API Reference

All API routes need a signed-in Supabase session cookie. Requests without one are redirected to `/sign-in` with a `307` by the middleware, before the route's own `401` check runs.

| Method | Path | Body | Response |
|---|---|---|---|
| `POST` | `/api/debate` | `query`, `amount`, `category?` | SSE stream |
| `POST` | `/api/appeal` | `sessionId`, `appealText` | SSE stream |
| `POST` | `/api/decide` | `sessionId`, `action` (`accept` or `decline`) | JSON |
| `POST` | `/api/analysis/ask` | `question` | Plain text stream |
| `GET` | `/auth/callback` | — (`code` and `next` query parameters) | Redirect |

Transactions, goals, onboarding, and settings use Server Actions rather than API routes.

### Stream Events

`/api/debate` and `/api/appeal` send one JSON object per `data:` block:

| Event | Payload | Meaning |
|---|---|---|
| `meta` | `financeVerdict` | The math, sent before the debate starts |
| `agent` | `agent`, `round` | A persona has started a turn |
| `chunk` | `text` | Text for the current turn |
| `verdict` | `verdict`, `reasoning`, `sessionId`, `rounds` | The Twin's decision |
| `error` | `error` | The debate failed |
| `done` | — | End of stream |

If a debate could not be saved, `sessionId` is `null` and that verdict cannot be accepted, declined, or appealed.

### Decision Rules

`/api/decide` uses the latest appeal's verdict and math if there is one. It refuses to accept a purchase when:

- the Twin rejected it (`400`)
- the finance engine marked it as deferred (`400`)
- the EMI would push monthly expenses above income (`422`)
- the debate was already accepted or declined (`409`)

---

## Data Access Matrix

Row Level Security is enabled on every table. Signed-in users can only reach their own rows, and only for these operations:

| Table | Select | Insert | Update | Delete |
|---|:---:|:---:|:---:|:---:|
| `profiles` | ✓ | ✓ | ✓ | ✓ |
| `transactions` | ✓ | ✓ | ✓ | ✓ |
| `savings_goals` | ✓ | ✓ | ✓ | ✓ |
| `emi_commitments` | ✓ | ✓ | ✓ | ✓ |
| `council_sessions` | ✓ | ✓ | ✓ | — |
| `appeals` | ✓ | ✓ | — | — |
| `dashboard_nudges` | ✓ | ✓ | — | ✓ |
| `council_memories` | ✓ | ✓ | — | — |

The service role key bypasses these policies. It is used in two places: the public share page, and the pgvector memory backend.

---

## Debate Pipeline

```
User asks: "Buy a laptop", ₹80,000
         │
         ▼
┌──────────────────────┐
│  Expire old EMIs     │  Keeps monthly expenses accurate
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  Finance engine      │  Surplus, EMI, safety rating
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  Gather context      │  Top 5 related transactions
│                      │  + active savings goals
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  Trivial purchase?   │──── yes ───► Approved, no debate
└──────────┬───────────┘
           │ no
           ▼
┌──────────────────────┐
│  Recall memory       │  Optional, once per debate
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  Miser ⇄ Visionary   │  2 to 5 rounds
│  Referee             │  Checks after each round from round 2
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  Twin                │  Verdict + reasoning
└──────────┬───────────┘
           ▼
   Save session, then the user
   accepts, declines, or appeals
```

If transaction search, goals, or memory fails, the debate continues without it.

### Safety Ratings

The first matching row applies. EMI is estimated as `amount × 1.05 ÷ 12`.

| Rating | Condition | Payment mode |
|---|---|---|
| `trivial` | Under ₹1,000, or under 5% of surplus | Cash |
| `deferred` | No monthly surplus | None |
| `cash` | Price fits within one month's surplus | Cash |
| `safe-emi` | EMI is under 30% of surplus | EMI |
| `risky` | EMI is 30% to 50% of surplus | EMI |
| `dangerous` | EMI is 50% of surplus or more | EMI |

For students, a negative surplus counts as zero, and an `education` purchase rated `dangerous` is softened to `risky`.

---

## Council Memory

Council memory lets a debate refer to earlier ones, such as "last time the council approved an ₹80,000 laptop". It is experimental and **off by default**.

To turn it on, set `FEATURE_AGENTMEM=true`. Despite its name, this flag controls memory for every backend. Then choose one:

| `MEMORY_PROVIDER` | Backend | Also requires |
|---|---|---|
| `agentmem` (default) | AgentMem SDK | `AGENTMEM_API_KEY` |
| `dinomem` | DinoMem REST API | `DINOMEM_API_KEY` |
| `mem0` | Mem0 hosted API | `MEM0_API_KEY` |
| `pgvector` | Your own Supabase database | The `council_memories` migration |

If the selected backend's key is missing, debates run without memory.

With `agentmem`, `dinomem`, or `mem0`, a summary of each debate is sent to that provider. It includes the purchase, amount, verdict, monthly surplus, and each persona's closing argument.

### Benchmark Results

All four backends ran behind the same debate code with the same stored text, `gpt-4o-mini`, and three debates each:

| Backend | Mean recall | Mean write | Share of debate time |
|---|---:|---:|---:|
| pgvector | 0.55 s | 1.15 s | ~5% |
| AgentMem | ~1.1 s | ~1.8 s | ~8% |
| Mem0 | 2.5 s | 2.7 s | ~15% |
| DinoMem | 4.2 s | 2.0 s | ~15% |

Every backend recalled past debates accurately, with no invented history. At this scale, plain pgvector was the fastest and needed no extra service. These are small runs with only a few memories per user, so they do not show how the backends compare on larger histories.

AgentMem and DinoMem are built by this project's maintainer. Methods, scripts, and raw output are in [`notes/`](notes/), and the remaining plan is in [`BENCHMARK_TODO.md`](BENCHMARK_TODO.md).

---

## Deployment

### Deploy to Vercel

1. Import the GitHub repository in Vercel.
2. Set the Node.js version to 22 or later.
3. Add the five required environment variables, plus any optional ones you use.
4. Deploy.

### Production Checklist

- [ ] All migrations applied to the production Supabase project
- [ ] Supabase **Site URL** set to the production domain
- [ ] `https://your-domain/**` added to the Supabase **Redirect URLs**
- [ ] Custom SMTP configured in Supabase, since the built-in email sender is rate-limited
- [ ] `SUPABASE_SERVICE_ROLE_KEY` set as a server-only variable, never with a `NEXT_PUBLIC_` prefix
- [ ] Hosting plan allows 60-second functions for `/api/debate` and `/api/appeal`
- [ ] `NEXT_PUBLIC_FEATURE_SHARE` set to `false` if debates should not be publicly viewable
- [ ] Spending limits set on the OpenAI and Google accounts

---

## Environment Variables Reference

### Core

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase anon key, visible to the browser |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Server-only key that bypasses Row Level Security |
| `OPENAI_API_KEY` | Yes | OpenAI API key |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Yes | Gemini API key for embeddings |

### Feature Flags

| Variable | Default | Description |
|---|---|---|
| `NEXT_PUBLIC_FEATURE_SHARE` | `true` | Public share pages and the Share button |
| `FEATURE_NUDGES` | `true` | LLM-written Miser nudge on the dashboard |
| `FEATURE_AGENTMEM` | `false` | Council memory, for any backend |

### Council Memory

| Variable | Default | Description |
|---|---|---|
| `MEMORY_PROVIDER` | `agentmem` | `agentmem`, `dinomem`, `mem0`, or `pgvector` |
| `AGENTMEM_API_KEY` | — | AgentMem API key |
| `AGENTMEM_RERANK` | `true` | Rerank results. More accurate, but slower |
| `AGENTMEM_MIN_RELEVANCE` | `0.3` | Minimum relevance for a memory to be used |
| `AGENTMEM_RECALL_NUDGE` | `true` | Tell personas to cite relevant history. Applies to every backend |
| `DINOMEM_API_KEY` | — | DinoMem API key |
| `DINOMEM_BASE_URL` | Hosted API | Override the DinoMem endpoint |
| `DINOMEM_RERANK` | `true` | Rerank results. More accurate, but slower |
| `DINOMEM_MIN_RELEVANCE` | `0.3` | Minimum relevance for a memory to be used |
| `MEM0_API_KEY` | — | Mem0 API key |
| `MEM0_RERANK` | `true` | Use Mem0's reranker |
| `MEM0_MIN_RELEVANCE` | `0` | Minimum score. `0` keeps the top three results |
| `MEM0_INFER` | `false` | Let Mem0 extract facts instead of storing the summary as written |
| `PGVECTOR_MIN_SIMILARITY` | `0` | Minimum cosine similarity. `0` keeps the top three results |

---

## Known Limitations

| Area | Limitation |
|---|---|
| **Sharing** | While sharing is enabled, anyone with a debate's link can view it, including the amount and monthly surplus. There is no per-debate setting |
| **Rate limiting** | The app has no rate limiting on its LLM routes |
| **Debate length** | Debate and appeal routes are capped at 60 seconds. Benchmark debates averaged 33 to 41 seconds, so slow five-round debates may reach the cap |
| **EMI estimate** | A flat 5% over 12 months, not a real amortization schedule |
| **Currency** | Built for Indian rupees. Thresholds and formatting assume INR |
| **Embedding failures** | A transaction that fails to embed is still saved, but the council cannot find it by search, and nothing retries it |
| **CSV import** | Line breaks inside quoted fields are not supported, and ambiguous dates are read as DD/MM/YYYY |
| **Test coverage** | Unit tests cover the finance engine and demo data. API routes, the debate loop, and the UI are untested |
| **Middleware naming** | Next.js 16 deprecates `middleware.ts` in favor of `proxy.ts`. It still works, but has not been migrated |

---

## Contributing

1. Create a feature branch from `main`.
2. Read the relevant guide in `node_modules/next/dist/docs/` before changing Next.js code. This version differs from earlier releases.
3. Keep affordability math in `src/lib/finance/engine.ts`, with tests. The LLM should never calculate it.
4. Add schema changes as a new migration, and enable Row Level Security on new tables.
5. Add new required environment variables to `src/lib/env.ts`, `.env.example`, and this README.
6. Run `pnpm lint`, `pnpm typecheck`, `pnpm test`, and `pnpm build` before opening a pull request.

---

## License

Private and proprietary. All rights reserved.
