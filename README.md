# Multi-Agent Orchestration

Turn a prompt into a running Next.js app. Three cooperating agents plan it, write it, and start it in a cloud sandbox with a live preview. Think Lovable-style prompt-to-app, built from scratch to learn multi-agent orchestration.

## How it works

```
user prompt
   |
   v
Planner agent   -> structured development plan (Zod-validated):
                   features, tasks with file path, type, dependencies, complexity, order
   |
   v
Coding agent    -> generates each file with an LLM, in plan order.
                   Validates output (pages/layouts need a default export, hooks must export use*)
                   and feeds the exact exports of already-generated files into later prompts,
                   so the model does not invent imports.
   |
   v
Executor agent  -> connects to an E2B cloud sandbox, writes the files,
                   runs `npm run dev`, returns the preview URL
```

An orchestrator ties the three agents together behind an API route (`app/api/agent/run`).

## What is in the app

- Project dashboard and a chat per project
- Monaco code editor, xterm terminal, file-system and browser preview panels
- Prisma and PostgreSQL models for users, sessions, projects, files, chats, messages and agent runs
- Email and password auth with better-auth
- GitHub Actions: lint, type-check and build on every PR; production deploy to Vercel on main

## Stack

Next.js, TypeScript, Vercel AI SDK (Mistral for planning, xAI Grok for code generation), E2B sandbox, Prisma, PostgreSQL, better-auth, Zod, Zustand, Monaco, xterm, Tailwind, shadcn/ui.

## Run it locally

```bash
git clone https://github.com/Nemathullahkhan/Multi-Agent-Orchestration.git
cd Multi-Agent-Orchestration
npm install
cp .env.example .env   # if present; otherwise create .env with the variables below
npx prisma migrate dev
npm run dev            # http://localhost:3000
```

Environment variables:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` | better-auth session secret and base URL |
| `NEXT_PUBLIC_APP_URL` | public app URL |
| `E2B_API_KEY` | E2B sandbox access |
| `MISTRAL_API_KEY` | planner agent |
| `XAI_API_KEY` | coding agent (grok-3-mini) |

## Status and limits

MVP of the full prompt-to-preview flow was built in May 2026; CI and production deploy were added in August 2026. The quality of generated apps has not been measured or benchmarked, and the test step in CI is still empty.
