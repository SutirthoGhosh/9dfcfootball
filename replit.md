# 9D Football Club

A premium, dark-themed football club website for Class 9D. Looks and feels like a real professional club site — hero section, live stats, match results, squad, gallery, and a hidden admin dashboard.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/9d-fc run dev` — run the frontend (port 23564)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `SESSION_SECRET` — session signing key (already set)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS, framer-motion, next-themes, shadcn/ui, wouter
- API: Express 5, express-session
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — API contract (source of truth)
- `lib/db/src/schema/` — DB tables: players, matches, gallery, team_settings
- `artifacts/api-server/src/routes/` — route handlers (auth, players, matches, gallery, stats, team-settings)
- `artifacts/9d-fc/src/` — React frontend

## Admin credentials

- URL: `/admin`
- Username: `admin` (override with `ADMIN_USERNAME` env var)
- Password: `9dfc2024` (override with `ADMIN_PASSWORD` env var)

## Product

Public sections: Hero, Statistics, Matches, Squad, Gallery, Team Strengths, Footer.
Admin dashboard: player/match/gallery/team-settings CRUD. Stats auto-computed from match results.

## User preferences

_Populate as you build._

## Gotchas

- After any OpenAPI spec change, run codegen then `typecheck:libs` before the api-server typecheck or you'll see TS2305 errors on DB exports.
- Admin auth uses express-session (in-memory store). On server restart, sessions are lost.
- Team settings are initialized via `getOrCreateSettings()` — always exactly one row in `team_settings`.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
