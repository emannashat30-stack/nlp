# Wadjet GRC

A full-stack Governance, Risk & Compliance (GRC) platform for Egyptian banks, providing regulatory framework management, risk tracking, policy management, and AI-powered regulation mapping using Claude.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000/8080)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/scripts run seed` — seed the database with sample Egyptian banking data
- Required env: `DATABASE_URL` — Postgres connection string, `JWT_SECRET` — JWT signing secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)
- Frontend: React + Vite, TailwindCSS, shadcn/ui, Recharts, Wouter
- Auth: JWT (jsonwebtoken + bcrypt), stored in localStorage as "wadjet_token"
- AI: Claude API (claude-sonnet-4-20250514) via direct HTTP, falls back to mock analysis

## Where things live

- `lib/api-spec/openapi.yaml` — source-of-truth OpenAPI spec
- `lib/db/src/schema/` — Drizzle ORM schema files (users, frameworks, regulations, controls, risks, policies, mappings, activityLog)
- `lib/api-client-react/src/generated/` — generated React Query hooks (do not edit)
- `lib/api-zod/src/generated/` — generated Zod schemas (do not edit)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/api-server/src/services/` — claudeService, n8nService, activityService
- `artifacts/api-server/src/middlewares/auth.ts` — JWT verification middleware
- `artifacts/wadjet-grc/src/pages/` — React frontend pages
- `artifacts/wadjet-grc/src/lib/authToken.ts` — JWT token management (localStorage)
- `scripts/src/seed.ts` — database seed script with Egyptian banking sample data

## Architecture decisions

- Contract-first API design: OpenAPI spec drives both server validation (Zod) and client hooks (React Query via Orval)
- Soft-delete pattern throughout (deletedAt column) — records are never hard-deleted
- Risk scoring: `riskScore = likelihood × impact` (1-5 each), severity tiers: 1-4=low, 5-9=medium, 10-19=high, 20-25=critical
- AI mapping via Claude API falls back to mock analysis when CLAUDE_API_KEY is not set
- N8N webhook integration is fire-and-forget (non-fatal on failure)

## Product

Wadjet GRC is a command center for Egyptian banking compliance teams. Core modules:
1. **Frameworks** — Manage compliance frameworks (CBE, Basel, ISO, FATF)
2. **Regulations** — Track regulatory requirements in English + Arabic
3. **Controls** — Monitor control implementation status across frameworks
4. **Risks** — 5×5 risk heatmap + risk register with severity tracking
5. **Policies** — Policy lifecycle management (draft → review → active)
6. **AI Mapper** — Claude-powered automatic regulation mapping from text
7. **Dashboard** — KPI overview with charts and recent activity
8. **Activity Log** — Full audit trail of all system actions

## User preferences

- Login: admin@wadjet-grc.com / Admin@123456
- Dark sidebar (#1e2939), primary blue (#1a56db), golden AI accent (#f59e0b)
- Arabic text displayed with `dir="rtl"` throughout
- No emojis in the UI — use lucide-react icons instead

## Gotchas

- Always run `pnpm run typecheck:libs` before `pnpm --filter @workspace/api-server run typecheck` to build composite libs first
- The seed script uses `bcryptjs` (pure JS) — do NOT use `bcrypt` (native module not compiled in scripts package)
- After adding new routes, restart the API server workflow to rebuild the esbuild bundle
- The generated hooks (Orval) require `queryKey` to be passed when using the `query` options object

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- OpenAPI spec: `lib/api-spec/openapi.yaml`
- DB schema source of truth: `lib/db/src/schema/index.ts`
