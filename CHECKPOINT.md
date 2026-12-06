# Rivision checkpoint log

## checkpoint-2: core runs locally and is tested (2026-12-07)

Branch `demo-ready`. Verified on Windows 11, Node 24.13, Docker 29.8 (Postgres 16 from `docker-compose.yml`).

| Target (RESTART.md) | State |
|---|---|
| `origin` points to `squidchemistry/Rivision` | Yes |
| Test-tooling conflict resolved | Yes: `@types/node` 22 satisfies vitest's peer range (`a427b9e`) |
| zod validation on all API routes | Every route with input parses it through a schema in `src/lib/validation.ts` (`parseBody` / `parseQuery` / `parseWith` in `src/lib/http.ts`), including path ids and the `/api/generate` form fields. `health`, `ready`, `profile` take no input; `auth/[...nextauth]` is NextAuth's own handler. |
| Admin authorization | `requireAdmin()` re-reads the role from the database on every request; used by `/api/admin/*` and `PATCH /api/payment/[id]`. `/admin` redirects signed-out and non-admin visitors. Covered by `tests/admin-access.db.test.ts` and the e2e suite. |
| Mock LLM / demo mode | `src/lib/ai-mock.ts`; the mock is used when `LLM_PROVIDER=mock`, when `DEMO_MODE=true`, or when no `GROQ_API_KEY` is set. |
| Seed script with demo account | `npm run db:seed-demo` (`scripts/seed-demo.ts`): demo learner, demo admin, one pending payment. Credentials are in the script and in `DEMO.md`. |
| vitest passes | Yes (see below) |
| `docker compose up` runs app + Postgres | Yes (see below) |

### Commands and results

| Command | Result |
|---|---|
| `npm test` | 4 files, 34 tests passed |
| `npm run test:db` (against the compose Postgres) | 7 files, 55 tests passed |
| `npm run lint` | 0 errors, 11 warnings (unused imports in pages) |
| `npm run typecheck` | clean |
| `npm run build` | succeeds, 28 routes |
| `CI=true npm run test:e2e` (production build, mock AI) | 7 passed |
| `docker compose up --build --wait` | `db` and `app` healthy; migrations applied; demo data seeded |
| `curl /api/health` | `{"status":"ok",...}` |
| `curl /api/ready` | `ok: true`, `database: ok`, `llmProvider: mock` |
| `curl /api/admin/users` (signed out) | 401 |

Change in this checkpoint: `vitest.config.mts` uses `import.meta.dirname` (silences the native config loader warning).
