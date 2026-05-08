# AgentLog — Git for AI Agents

> Commit, diff, rollback, and blame every action your AI coding agent takes.

AgentLog gives you full version control primitives — commits, diffs, branches, and blame — for sessions run by Claude Code, Cursor, Aider, or any terminal-based coding agent.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), Tailwind CSS, shadcn/ui |
| Backend API | Node.js, Hono (TypeScript), REST + SSE |
| Database | Supabase (PostgreSQL 15+), pgvector extension |
| Auth | Supabase Auth (JWT) |
| CLI SDK | npm package (`@agentlog/sdk`) |
| Deployment | Vercel (frontend), Railway / Fly.io (API), Supabase Cloud |

---

## Local Setup

### Prerequisites

- Node.js >= 20.x
- pnpm >= 9.x (`npm i -g pnpm`)
- Supabase CLI (`brew install supabase/tap/supabase`)
- A Supabase project (free tier works)

### 1. Clone & Install

```bash
git clone https://github.com/your-org/agentlog.git
cd agentlog
pnpm install
```

### 2. Environment Variables

```bash
cp .env.example .env.local
# Fill in all values — see table below
```

### 3. Database Setup

```bash
# Option A — Supabase CLI (recommended for local dev)
supabase start
supabase db push --db-url postgresql://postgres:postgres@localhost:54322/postgres

# Option B — paste schema.sql directly into the Supabase SQL editor
# Dashboard → SQL Editor → New query → paste schema.sql → Run
```

Enable the `pgvector` extension first (already in schema.sql, but verify):

```sql
create extension if not exists vector with schema extensions;
```

### 4. Run the API (Hono)

```bash
cd apps/api
pnpm dev
# Runs on http://localhost:3001
```

### 5. Run the Frontend (Next.js)

```bash
cd apps/web
pnpm dev
# Runs on http://localhost:3000
```

### 6. CLI SDK (local testing)

```bash
cd packages/sdk
pnpm build
pnpm link --global

# In any project:
agentlog init --key YOUR_API_KEY
agentlog wrap -- aider --model gpt-4o
```

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `SUPABASE_URL` | ✅ | Your Supabase project URL (`https://xyz.supabase.co`) |
| `SUPABASE_ANON_KEY` | ✅ | Supabase anon/public JWT key |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ | Supabase service-role key (backend only, never expose to client) |
| `DATABASE_URL` | ✅ | Full Postgres connection string (pooled) for direct queries |
| `JWT_SECRET` | ✅ | Secret used to sign internal API tokens (min 32 chars) |
| `API_BASE_URL` | ✅ | Public base URL of the Hono API (`http://localhost:3001` locally) |
| `NEXT_PUBLIC_SUPABASE_URL` | ✅ | Same as `SUPABASE_URL` — exposed to Next.js client |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | ✅ | Same as `SUPABASE_ANON_KEY` — exposed to Next.js client |
| `NEXT_PUBLIC_API_BASE_URL` | ✅ | Public API URL for browser-side fetch calls |
| `OPENAI_API_KEY` | ⚠️ Optional | Used for embedding generation (pgvector semantic search) |
| `STRIPE_SECRET_KEY` | ⚠️ Optional | Stripe secret key for billing (Pro/Team tiers) |
| `STRIPE_WEBHOOK_SECRET` | ⚠️ Optional | Stripe webhook signing secret |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | ⚠️ Optional | Stripe publishable key for checkout |
| `RESEND_API_KEY` | ⚠️ Optional | Resend API key for transactional email |
| `FROM_EMAIL` | ⚠️ Optional | Sender address for transactional emails |
| `NODE_ENV` | ✅ | `development` \| `production` \| `test` |
| `PORT` | ⚠️ Optional | Port for Hono API server (default: `3001`) |

---

## Database Setup (Detailed)

The full schema is in `schema.sql`. It covers:

- `users` — auth + billing metadata (extends Supabase `auth.users`)
- `projects` — top-level codebase containers
- `sessions` — individual agent runs
- `commits` — immutable agent action records
- `file_snapshots` — full file content per commit
- `branches` — named commit pointers for forking
- `audit_events` — append-only compliance log
- `api_keys` — per-project SDK authentication
- `waitlist` — landing page email capture

All tables have **Row-Level Security (RLS)** enabled. Users can only access their own data. Service-role key bypasses RLS for backend ingestion.

### Migrations

```bash
# Create a new migration
supabase migration new add_my_feature

# Apply all pending migrations
supabase db push

# Reset local DB (destructive!)
supabase db reset
```

---

## API Overview

The Hono API exposes REST endpoints and SSE streams:

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/ingest/commit` | CLI SDK → ingest a new commit + snapshots |
| `GET` | `/v1/projects/:id/commits` | Paginated commit timeline |
| `GET` | `/v1/commits/:id/diff` | Compute before/after diff for a commit |
| `POST` | `/v1/sessions/:id/branch` | Fork a session from a commit |
| `GET` | `/v1/projects/:id/blame?file=` | Blame view for a file path |
| `GET` | `/v1/audit` | Queryable audit log with filters |
| `GET` | `/v1/sessions/:id/stream` | SSE — live commit stream for active session |
| `POST` | `/v1/waitlist` | Waitlist email registration |

---

## Deployment

### Supabase (Database)

1. Create project at [supabase.com](https://supabase.com)
2. Run `schema.sql` in the SQL editor
3. Copy Project URL and keys to environment variables

### API — Railway

```bash
# Install Railway CLI
npm i -g @railway/cli
railway login
railway init
railway up
# Set env vars in Railway dashboard
```

### API — Fly.io

```bash
fly launch --name agentlog-api
fly secrets set SUPABASE_URL=... SUPABASE_SERVICE_ROLE_KEY=...
fly deploy
```

### Frontend — Vercel

```bash
vercel --prod
# Or connect GitHub repo in Vercel dashboard
# Set all NEXT_PUBLIC_* and server-side env vars in Vercel project settings
```

### Docker (self-hosted API)

```bash
docker build -t agentlog-api ./apps/api
docker run -p 3001:3001 --env-file .env agentlog-api
```

---

## Project Structure

```
agentlog/
├── apps/
│   ├── web/          # Next.js 14 frontend
│   └── api/          # Hono TypeScript API
├── packages/
│   └── sdk/          # @agentlog/sdk CLI npm package
├── schema.sql        # Supabase Postgres schema
├── .env.example
└── package.json      # Root workspace manifest
```

---

## License

MIT © AgentLog, Inc.