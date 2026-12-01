# ipg.inc: AI-Simulated User Research

ipg.inc ("Talk to your users 24/7") is a Next.js app for running market-research interviews against **generative agents** built from real interview transcripts. Each past interviewee becomes an agent with a memory of what they said, a Big Five personality profile and a set of extracted goals and pain points. A researcher writes a discussion guide (a *campaign*), runs it against every agent in a workspace, and gets back simulated conversations, a cited research report and a clustered view of the main user segments.

The repo ships with a **Duolingo demo workspace** of ~196 synthetic language-learner interviews, plus the scripts that generated and enriched them.

- **App:** [`app/`](app) (Next.js App Router: landing page, auth, dashboard, API routes)
- **Engines:** [`lib/`](lib) (simulation, analysis, clustering, batch processing)
- **Database:** [`supabase/migrations/`](supabase/migrations) (Supabase Postgres with row-level security)
- **Dataset tooling:** [`demo/`](demo) (interview generation and enrichment scripts, demo transcripts)

---

## Table of contents

1. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Architecture](#architecture)
4. [How it works](#how-it-works)
5. [Repository layout](#repository-layout)
6. [Data model](#data-model)
7. [API reference](#api-reference)
8. [Getting started](#getting-started)
9. [Configuration](#configuration)
10. [Building the demo dataset](#building-the-demo-dataset)
11. [Deployment](#deployment)
12. [Testing and debugging scripts](#testing-and-debugging-scripts)
13. [Troubleshooting](#troubleshooting)
14. [Known gaps](#known-gaps)

---

## Features

- **Campaign builder.** A three-step form (Campaign Details → Discussion Guide → Completion Logic) with Kickoff and Signoff statements, conversation topics, goals, probe questions and probe depth. Campaigns can also be drafted from a one-line prompt.
- **Generative-agent simulation.** Every interview in the workspace that has a reflection memory is interviewed by an AI moderator. The moderator decides turn by turn whether to probe deeper or move on. Progress is tracked live, and a run can be stopped and resumed.
- **Interview library.** A searchable, sortable table of interviews with demographics, summary, quotes, the full transcript (follow-up questions shown indented), a Big Five radar chart with communication and advertising tips, and CSV export.
- **Natural-language cohort filters.** Type "women under 30 frustrated with streaks" and it becomes structured filters over age, gender, app, language, goal, sentiment, usage and premium status.
- **Cited research reports.** Completed conversations are analyzed through the OpenAI Batch API into a markdown report and a JSON dashboard. Every claim cites `[INT:id|BLK:id]`, and clicking a citation opens the exact quoted answer in its transcript. Reports are versioned.
- **Large-campaign support.** Campaigns with more than 50 conversations are split into 50-conversation batches, then merged with a synthesis prompt that recomputes the statistics.
- **Insight clusters.** After an analysis completes, conversations are grouped into up to four labeled segments, each with a representative quote, size and prevalence, drawn as hexagon clusters.
- **Auth.** Supabase email/password, Google OAuth, and 6-digit email OTP for sign-up and optional passwordless sign-in.
- **Workspaces.** Each user gets a Personal Workspace. The shared Duolingo Demo workspace is readable by everyone.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, route handlers), React 19, TypeScript (strict) |
| Styling | Tailwind CSS 4, serif typography, dark landing page |
| Database / auth | Supabase (Postgres, row-level security, Auth with email OTP + Google OAuth) |
| LLMs | OpenAI: `gpt-4o` (agent replies, cluster proposals, dataset generation), `gpt-4o-mini` (moderator decisions, analysis, reflections, filters), `gpt-5-nano` via the Responses API (campaign drafting) |
| Embeddings | `text-embedding-3-small` (personality scoring and the offline demo clustering script) |
| Async jobs | OpenAI Batch API (`/v1/chat/completions`, 24h window) for analysis and dataset enrichment |
| Rendering | `react-markdown` + `remark-gfm` for reports, hand-built SVG for radar charts and hexagons |
| Hosting | Vercel (see [Deployment](#deployment) for caveats) |

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        UI[Dashboard<br/>app/dashboard]
        AUTH[Sign-in / sign-up / OTP]
    end

    subgraph "Next.js route handlers (app/api)"
        DRAFT[draft-campaign<br/>generate-content]
        FILTER[parse-filter]
        SIM[campaigns/:id/simulate<br/>simulation-status<br/>stop-simulation]
        AN[campaigns/:id/analyze<br/>analyze/status<br/>analyze/:analysis_id]
        POLL[batch-processor<br/>batch-processor/auto-poll]
        CL[campaigns/:id/cluster<br/>cluster/latest]
    end

    subgraph "Engines (lib)"
        SE[simulation-engine]
        CR[conversation-reflection]
        AE[analysis-engine<br/>analysis-engine-batch]
        BP[batch-processor<br/>batch-processor-multi]
        CE[clustering-engine]
    end

    SB[(Supabase<br/>Postgres + Auth)]
    OAI[OpenAI<br/>Chat / Responses]
    OBATCH[OpenAI<br/>Batch API]

    AUTH <--> SB
    UI -->|Bearer JWT| SIM & AN & CL
    UI --> DRAFT & FILTER
    UI -->|every 15s while processing| POLL
    UI <-->|supabase-js, RLS| SB

    DRAFT --> OAI
    FILTER --> OAI
    SIM --> SE --> OAI
    SIM --> CR --> OAI
    SE --> SB
    AN --> AE --> OBATCH
    AN -->|kick off| POLL
    POLL --> BP --> OBATCH
    BP --> SB
    BP -->|analysis done| CE
    CL --> CE
    CE --> OAI
    CE --> SB
```

There is no separate backend server. All server-side work runs in Next.js route handlers. Long jobs (simulation, analysis submission, clustering) are started from a route handler without being awaited, and the browser polls status endpoints until they finish.

### Components

| Component | File | Role |
|---|---|---|
| Landing page | `app/page.tsx` | Hero, What we do, How it works, Who we are, Early access / careers |
| Auth pages | `app/signin`, `app/signup`, `app/verify-otp` | Two-step sign-in (email, then password or code), sign-up with live "email already exists" check, Google OAuth, 6-digit OTP entry |
| Dashboard | `app/dashboard/page.tsx` | Workspace selector, Campaigns / Interviews / Conversations tabs, campaign management (Summary, Conversations, Analyze), simulation modal, analysis polling. State is kept in the URL (`?workspace=<id>&tab=<tab>`) |
| Campaign form | `app/dashboard/create-campaign.tsx` | Create from scratch or from a prompt, three-step form with progress bars |
| Insights view | `app/dashboard/campaign-detail-view.tsx` | Hexagon cluster cards, "Generate Insights" button, cohort filter dropdown, agent chat panel (UI only, see [Known gaps](#known-gaps)) |
| Report view | `app/dashboard/analysis-report-view.tsx` | Markdown report, table of contents, clickable citations with transcript modal |
| Demo page | `app/demo/page.tsx` | Static hexagon visualization of the original 60 transcripts from `demo/transcripts` and `demo/clusters.json` |
| Simulation engine | `lib/simulation-engine.ts` | Builds each agent's context and runs the moderator / agent loop |
| Conversation reflection | `lib/conversation-reflection.ts` | Extracts structured insights from each finished simulated conversation (with retry) |
| Analysis engine | `lib/analysis-engine.ts`, `lib/analysis-engine-batch.ts`, `lib/prompts/analysis-prompt.ts` | Builds analysis input, submits single or multi-batch jobs, merges results |
| Batch processors | `lib/batch-processor.ts`, `lib/batch-processor-multi.ts` | Poll OpenAI batches, parse output, write reports, trigger merge and clustering |
| Clustering engine | `lib/clustering-engine.ts` | LLM-based segment discovery over completed conversations |
| Supabase clients | `lib/supabase.ts`, `lib/supabase-server.ts` | Browser client (anon key) and cookie-aware server client |

## How it works

### 1. Agents (from the demo dataset)

Each row in `interviews` is one interviewee. The agent context built by `buildAgentContext()` combines:

- **Reflection memory** (`interviews.reflection_memory`): personality summary, goals, pain points and product attitudes extracted from the original transcript.
- **Big Five scores** (`interviews.personality.scores`, 0–5): from 50 BFPT questions answered in free text by GPT-4o, embedded with `text-embedding-3-small`, projected onto trait axes defined by HIGH/LOW anchor texts, then normalized across all interviews (two-pass min/max).
- **Recent transcript context** from the original interview.

Only interviews with a non-null `reflection_memory` are used in a simulation.

### 2. Simulation (`POST /api/campaigns/:id/simulate`)

1. The route checks the user owns the campaign, that it isn't already running, and that it has at least one topic besides Kickoff and Signoff. It sets `campaigns.simulation_status = 'running'` and returns at once.
2. In the background it walks the workspace's interviews in groups of 10 (one at a time inside a group, 1 second between groups) to stay under rate limits. Before each interview it checks whether the campaign was stopped.
3. Interviews that already have a `completed` conversation are skipped, so a stopped run can be resumed.
4. For each topic, the agent (`gpt-4o`, temperature 0.8, max 100 tokens: short, conversational answers) answers the main question. A moderator (`gpt-4o-mini`) then decides `probe` or `move_on`, biased toward probing. The probe cap comes from the topic's probe depth: `5-10` → 10, `3-5` → 5, otherwise 2. The full transcript so far is passed on every turn.
5. When a conversation completes, `extractConversationReflectionWithRetry()` stores a `reflection_memory` on the conversation.
6. `GET /simulation-status` returns total / completed / in_progress / failed / pending counts plus the participant list. The dashboard polls it every 2 seconds. `POST /stop-simulation` sets the campaign to `stopped` and marks in-progress conversations `cancelled`.

### 3. Analysis (`POST /api/campaigns/:id/analyze`)

```
completed conversations
    ↓  ≤ 50  → one OpenAI batch                (gpt-4o-mini, 16k max tokens)
    ↓  > 50  → ⌈n/50⌉ batches of 50 → merge batch (recompute %, combine themes, keep citations)
campaign_analyses (version_number++, status pending → processing → completed | failed)
    ↓  report_markdown + dashboard_json
clustering-engine (auto-triggered)
```

- Each analysis is a new version. A second analysis is refused (409) while one is pending or processing.
- The prompt (`lib/prompts/analysis-prompt.ts`) asks for a codebook, statistics in "X% (a/b)" form, themes, a question-by-question breakdown and recommendations, with `[INT:id|BLK:id]` citations.
- After submitting, the route calls `/api/batch-processor/auto-poll`. While an analysis is `processing`, the dashboard calls auto-poll every 15 seconds. Each cycle checks batch status, downloads finished output, auto-fixes a common LLM JSON error (missing commas), updates `completed_batches`, and starts the merge once every batch is done.
- See [`ANALYSIS_FLOW.md`](ANALYSIS_FLOW.md) for the full sequence.

### 4. Clustering (`POST /api/campaigns/:id/cluster`)

Runs automatically after an analysis completes, or on demand from the insights view. The status moves through `pending → extracting → … → completed | failed`, and the UI polls `cluster/latest` every 5 seconds while it runs.

1. **Extract patterns**: 2–3 key patterns per conversation (`gpt-4o-mini`, 20 conversations in parallel).
2. **Propose categories**: `gpt-4o` proposes 4 issues or patterns that actually appear in the data.
3. **Assign**: each conversation is assigned to one category (`gpt-4o-mini`).
4. **Quote**: a short first-person quote is written for each cluster.

Empty clusters are dropped, the rest are sorted by size and labeled A–D. Confidence is a fixed `0.85`, since LLM assignment has no distance metric. Results are stored in `campaign_clusters.clusters_json` with `dimension = 'issues'`.

## Repository layout

```
.
├── app/
│   ├── page.tsx                  Landing page
│   ├── layout.tsx                Root layout + metadata
│   ├── signin/ signup/ verify-otp/   Auth pages
│   ├── dashboard/                Dashboard, campaign form, insights + report views
│   ├── demo/                     Static hexagon demo
│   ├── components/               SleekLineCursor
│   └── api/                      Route handlers (see API reference)
├── lib/
│   ├── simulation-engine.ts
│   ├── conversation-reflection.ts
│   ├── analysis-engine.ts / analysis-engine-batch.ts
│   ├── batch-processor.ts / batch-processor-multi.ts
│   ├── clustering-engine.ts
│   ├── prompts/analysis-prompt.ts
│   └── supabase.ts / supabase-server.ts
├── supabase/migrations/          001–011 SQL migrations
├── demo/
│   ├── transcripts/              60 original synthetic interviews (JSON)
│   ├── clusters.json, agent_metadata.json   Data for /demo
│   └── scripts/                  Dataset generation + enrichment (Node)
├── scripts/                      Batch / clustering debugging scripts
├── backend/requirements.txt      FastAPI deps (no Python code yet)
├── ANALYSIS_FLOW.md              Analysis pipeline walkthrough
└── CLAUDE.md                     Development log
```

## Data model

All tables have row-level security. Campaign-scoped tables are only visible to the campaign's owner.

| Table | Holds | Migration |
|---|---|---|
| `campaigns` | Owner, name, title, caption, time estimate, `topics` (discussion guide JSON), `completion_logic`, `simulation_status` (`idle`/`running`/`stopped`/`completed`) and timestamps, `workspace_id` | 001, 004, 007 |
| `interviews` | One interviewee: name, summary, `top_quotes`, `transcript` (Q&A blocks, follow-ups flagged with `is_followup` / `followup_to_index`), demographics, Duolingo-specific fields (apps, language, goal, `sentiments`, usage, premium), `personality`, `pain_points`, `value_props`, `reflection_memory`, `workspace_id` | 002, 003, 005 |
| `conversations` | One simulated interview: `campaign_id`, `source_interview_id`, participant name, `transcript`, `topics_covered`, status (`pending`/`in_progress`/`completed`/`failed`/`cancelled`), `reflection_memory` | 006, 007, 011 |
| `campaign_analyses` | Versioned reports: `status`, `batch_id`, `conversations_analyzed`, `report_markdown`, `dashboard_json`, `batch_processing` (per-batch IDs, ranges, merge batch), `total_batches`, `completed_batches` | 008, 009 |
| `campaign_clusters` | Versioned clusters: `analysis_id`, `dimension`, `num_clusters`, status, `clusters_json` (label, quote, description, count, percentage, confidence, members) | 010 |
| `workspaces` | `id`, `name`, `owner_id`. The Duolingo Demo workspace has the fixed ID `00000000-0000-0000-0000-000000000001` | **not in migrations** |
| `workspace_members` | `workspace_id`, `user_id`, `role` | **not in migrations** |

> The `workspaces` and `workspace_members` tables, and the `workspace_id` columns on `campaigns` and `interviews`, are used by the code but were created directly in the Supabase SQL editor. Migration 002 still defines the older `interviews.workspace TEXT` column and RLS policies keyed on `workspace = 'duolingo-demo'`. See [Database setup](#3-set-up-the-database).

## API reference

All routes live under `app/api/`. Routes marked **auth** expect `Authorization: Bearer <supabase access token>` and check that the caller owns the campaign.

**Campaign authoring**

| Method | Route | Body | Returns |
|---|---|---|---|
| POST | `/api/draft-campaign` | `{ prompt }` | A full campaign draft (details, topics, completion logic) from three parallel `gpt-5-nano` calls |
| POST | `/api/generate-content` | `{ caption }` | `{ kickoff, signoff }` messages for the guide |
| POST | `/api/parse-filter` | `{ query }` | `{ filters: [{ id, field, operator, value, label }] }` from natural language |

**Simulation** (auth)

| Method | Route | Returns |
|---|---|---|
| POST | `/api/campaigns/:id/simulate` | `{ success, total }`. Starts the run in the background. 400 if already running, no real topics, or no interviews with reflection memory |
| GET | `/api/campaigns/:id/simulation-status` | Status, counts and per-conversation list |
| POST | `/api/campaigns/:id/stop-simulation` | Stops the run and cancels in-progress conversations |

**Analysis** (auth)

| Method | Route | Returns |
|---|---|---|
| POST | `/api/campaigns/:id/analyze` | New analysis version (409 if one is pending or processing, 400 if no completed conversations) |
| GET | `/api/campaigns/:id/analyze/status` | Latest analysis incl. `report_markdown`, `dashboard_json`, `total_batches`, `completed_batches` |
| GET | `/api/campaigns/:id/analyze/:analysis_id` | One analysis version |

**Clustering** (auth)

| Method | Route | Returns |
|---|---|---|
| POST | `/api/campaigns/:id/cluster` | Starts clustering (409 if a run is already in progress) |
| GET | `/api/campaigns/:id/cluster` | Every cluster version (metadata only) |
| GET | `/api/campaigns/:id/cluster/latest` | Latest completed clusters plus the current run's status |

**Batch processing** (no auth, uses the service-role key)

| Method | Route | Purpose |
|---|---|---|
| POST, GET | `/api/batch-processor` | Process pending single- and multi-batch analyses once |
| POST | `/api/batch-processor/auto-poll` | Same, plus returns the progress of every `processing` analysis |

## Getting started

### Prerequisites

- Node.js 20+ and npm
- A Supabase project
- An OpenAI API key with access to `gpt-4o`, `gpt-4o-mini`, `gpt-5-nano`, `text-embedding-3-small` and the Batch API

### 1. Clone and install

```bash
git clone https://github.com/s21sharan/ipg-inc.git
```

```bash
cd ipg-inc && npm install
```

### 2. Configure environment

There is no `.env.example`. Create `.env.local` in the repo root:

```bash
cat > .env.local <<'EOF'
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>
SUPABASE_SERVICE_ROLE_KEY=<service role key>
OPENAI_API_KEY=<openai key>
NEXT_PUBLIC_SITE_URL=http://localhost:3000
EOF
```

`.env*` is gitignored. See [Configuration](#configuration).

### 3. Set up the database

Run the migrations in order (`001` to `011`) in the Supabase SQL editor, or with the Supabase CLI:

```bash
npx supabase link --project-ref <project-ref>
```

```bash
npx supabase db push
```

Then create the workspace tables and columns the code expects but the migrations don't define:

```sql
create table if not exists workspaces (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  owner_id uuid references auth.users(id) on delete cascade,
  created_at timestamptz default now()
);

create table if not exists workspace_members (
  workspace_id uuid references workspaces(id) on delete cascade,
  user_id uuid references auth.users(id) on delete cascade,
  role text not null default 'member',
  primary key (workspace_id, user_id)
);

alter table campaigns  add column if not exists workspace_id uuid references workspaces(id);
alter table interviews add column if not exists workspace_id uuid references workspaces(id);

insert into workspaces (id, name)
values ('00000000-0000-0000-0000-000000000001', 'Duolingo Demo')
on conflict do nothing;
```

Add RLS policies so users can read the workspaces they belong to plus the Duolingo Demo workspace, insert their own Personal Workspace and membership row, and read interviews by `workspace_id`. The production policies aren't in the repo, so the SQL above is a reconstruction from how the code queries these tables.

In Supabase **Authentication**, enable the Email provider (with OTP) and, optionally, Google. Add `http://localhost:3000/dashboard` and your production `/dashboard` URL to the redirect allow-list.

### 4. Run

```bash
npm run dev
```

The app is at http://localhost:3000. For a production build:

```bash
npm run build && npm start
```

Sign up, open the dashboard, and switch to the **Duolingo Demo** workspace once it has interviews (see [Building the demo dataset](#building-the-demo-dataset)).

## Configuration

| Variable | Required | Default | Used by | Description |
|---|---|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | yes | | browser, routes, `lib/`, scripts | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | yes | | browser, simulate / status / stop routes, `supabase-server.ts` | Publishable anon key. Requests run as the signed-in user under RLS |
| `SUPABASE_SERVICE_ROLE_KEY` | yes | | analyze, cluster, batch-processor routes, `lib/` engines, scripts | Bypasses RLS for background jobs. Server only, never expose it |
| `OPENAI_API_KEY` | yes | | all LLM routes and engines, scripts | OpenAI Chat, Responses, Embeddings and Batch APIs |
| `NEXT_PUBLIC_SITE_URL` | in production | `http://localhost:3000` | `analyze` route | Base URL the analyze route calls to start `/api/batch-processor/auto-poll` |

`demo/scripts/*` load `../../.env.local`, so run them from inside `demo/scripts/`. `scripts/*.ts` load `.env.local` from the repo root.

## Building the demo dataset

The Duolingo workspace was built offline with the Node scripts in [`demo/scripts/`](demo/scripts). Batch steps are split into `create_*` (submit) and `process_*` (download and write to Supabase) because OpenAI batches can take up to 24 hours.

| Step | Script | Model | Output |
|---|---|---|---|
| 1. Generate interviews | `generate_interviews.js`, `generate_more_interviews.js` | `gpt-4o` | Synthetic transcripts (`demo/transcripts/*.json`, then more straight to Supabase) |
| 2. Extract demographics | `extract_metadata.js` | `gpt-4o-mini` | `demo/agent_metadata.json` |
| 3. Seed | `seed_duolingo_interviews.js` | | `interviews` rows in the Duolingo Demo workspace |
| 4. Follow-up questions | `create_followup_batch.js` → `process_followup_batch.js` | `gpt-4o-mini` (batch) | 4–5 follow-up moments per interview, flagged `is_followup` |
| 5. Personality | `create_personality_batch.js` → `process_personality_batch.js` | `gpt-4o` (batch) + `text-embedding-3-small` | `interviews.personality.scores` (Big Five, 0–5) |
| 6. Reflection memory | `create_reflection_batch.js` → `process_reflection_batch.js` (or `extract_reflection_memory.js` without batch) | `gpt-4o-mini` | `interviews.reflection_memory`, required for simulation |
| 7. Demo clusters | `cluster_interviews.js` | `text-embedding-3-small` + K-means, `gpt-4o-mini` quotes | `demo/clusters.json` for `/demo` |
| Backfill | `backfill_conversation_reflection.js` | `gpt-4o-mini` | `conversations.reflection_memory` for older runs |
| Checks | `verify_personality_data.js`, `verify_reflection_memory.js`, `test_workspace_campaigns.js`, `cancel_batch.js` | | Sanity checks and batch cancel |

For example, to seed the demo workspace and give it reflection memory:

```bash
cd demo/scripts
```

```bash
node seed_duolingo_interviews.js
```

```bash
node create_reflection_batch.js
```

Once the batch has finished:

```bash
node process_reflection_batch.js
```

## Deployment

The app is built for Vercel:

1. Import the repo in Vercel (framework preset Next.js, root directory `.`).
2. Add the four required variables from [Configuration](#configuration), plus `NEXT_PUBLIC_SITE_URL` set to the deployed origin.
3. Add the production `/dashboard` URL to Supabase's auth redirect allow-list.

Caveats on serverless hosting:

- `simulate`, `analyze` and `cluster` start background work and return without awaiting it. Serverless functions can be frozen once the response is sent, so a long simulation may stop partway. Running **Simulate Conversations** again resumes it, since completed conversations are skipped. A long-lived Node host (`npm start`) avoids the problem.
- Analysis results arrive only when something calls `/api/batch-processor` or `/auto-poll`: the open dashboard (every 15s), or a cron job you add yourself.

## Testing and debugging scripts

There is no automated test suite or lint script. Type-check with:

```bash
npx tsc --noEmit
```

The [`scripts/`](scripts) folder holds one-off debugging tools for the analysis and clustering pipeline:

| Script | Purpose |
|---|---|
| `check-batch-status.js`, `check-all-batches.sh`, `check-openai-batch.js`, `check-merge-batch.js`, `check-batch-processing-details.js` | Inspect OpenAI batch and `campaign_analyses` state |
| `download-batch-output.js`, `get-batch-error-details.js`, `inspect-batch3.js` | Pull raw batch output and errors |
| `test-parse-batch.js`, `test-all-batches-parse.js`, `test-json-fix.js` | Test the report / dashboard parser and JSON auto-fix |
| `check-citation-match.js`, `check-conversation-transcript.js`, `check-transcript-structure.js`, `verify-analysis-data.js`, `check-table-schema.js` | Validate citations and stored data |
| `test-clustering.ts`, `trigger-clustering.ts` | Run clustering for a campaign (`npx tsx scripts/trigger-clustering.ts`) |
| `run-batch-processor.js` | Run the multi-batch processor once (see [Known gaps](#known-gaps)) |

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| 401 from `simulate` / `analyze` / `cluster` | These routes read the Supabase session from the `Authorization: Bearer` header, not cookies. Send `session.access_token`. |
| "No interviews with reflection memory found in this workspace" | Simulation only uses interviews with `reflection_memory`. Run the reflection step in [Building the demo dataset](#building-the-demo-dataset). |
| "Campaign must have at least one topic beyond Kickoff and Signoff" | Add a conversation topic to the discussion guide. |
| `column workspace_id does not exist` / Duolingo Demo missing | The workspace schema isn't in the migrations. Run the SQL in [Database setup](#3-set-up-the-database) and add a read policy for the demo workspace. |
| Analysis fails with a context-length error | A batch went over the 128k-token limit. Batches are capped at 50 conversations; lower `BATCH_SIZE` in `lib/analysis-engine-batch.ts` if transcripts are very long. |
| Analysis stuck in `processing` | Nothing is polling. Keep the dashboard open, or `POST` to `/api/batch-processor`. OpenAI batches can take up to 24h. |
| A batch fails to parse | The LLM returned malformed JSON. A comma auto-fix runs automatically; use `scripts/test-parse-batch.js` and `get-batch-error-details.js` for the rest. |
| Citation opens the wrong text | Citations point to `conversations.transcript` blocks by array index, not to the original interview transcript. |
| `useSearchParams() should be wrapped in a suspense boundary` at build | Pages that read the URL must render inside `<Suspense>` (already done for dashboard and verify-otp). |
| "Set objects are not serializable" | Initialize `Set` state lazily: `useState(() => new Set())`. |
| Sign-up fails with `ERR_NAME_NOT_RESOLVED` | `NEXT_PUBLIC_SUPABASE_URL` is wrong (a typo in the project ref). |

## Known gaps

Unfinished pieces and caveats in the current code:

- **The workspace schema is missing from the migrations** (see [Data model](#data-model)). A database built only from `supabase/migrations/` won't run the dashboard.
- **The agent chat panel** in the insights view has an input box but no send handler or API route behind it.
- **`backend/`** contains only `requirements.txt` (FastAPI, OpenAI, Supabase). There is no Python code.
- **`/api/batch-processor` and `/auto-poll` have no authentication** and run with the service-role key, so anyone who can reach the deployment can trigger batch processing.
- **`scripts/run-batch-processor.js`** `require`s a TypeScript module from plain Node and won't run as is. Use `npx tsx` or call the API route.
- **`test-supabase.html`** is a leftover connectivity check with a hard-coded project URL and anon key.
