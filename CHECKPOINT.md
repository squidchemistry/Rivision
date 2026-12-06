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

## checkpoint-3: deployable and documented (2026-12-07)

| Item | State |
|---|---|
| Health endpoints | `/api/health` (liveness) and `/api/ready` (database reachable and migrated, required settings present). Both already existed; verified against the compose stack. |
| CI with secret scan | `.github/workflows/ci.yml`: job `secret-scan` (gitleaks 8.21.2 over the full history) and job `test` (lint, typecheck, unit, migrations, database tests, build, Playwright). Now also runs on pushes to `demo-ready`. `actionlint` clean. |
| `DEMO.md` | Demo script (already there) plus 10 interview Q&As, each checked against the code and tests. |
| README | Mermaid architecture diagram (renders with mermaid-cli); `/api/ready` named as the deploy check; the unmeasured "10–60 s" AI timing removed; only measured test counts. |
| Vercel config | `vercel.json` (framework, `npm ci`, `npm run vercel-build` = generate + `migrate deploy` + build). Neon and Render Postgres URLs documented in `.env.example`. |
| Playwright smoke test | `e2e/app.spec.ts`, 7 tests, already present and passing; runs in CI. |
| Removed | `BRAND_MESSAGING.md`, `PITCH_ONE_PAGE.md`, `PITCH_VARIATIONS.md`, `SALES_PITCH.md`: they quoted results that were never measured (retention gains, user counts, beta ratings). Recoverable from git history. |

### Commands and results

| Command | Result |
|---|---|
| gitleaks 8.21.2 (`git` mode, full history, in Docker) | no leaks found |
| actionlint (Docker) | clean |
| mermaid-cli on the README diagram | renders |

Known leftovers: 11 lint warnings (unused imports in pages); `seed-demo.ts` prints a Node `MODULE_TYPELESS_PACKAGE_JSON` warning (harmless).

### What the user must do

1. Vercel: Add New → Project → import `squidchemistry/Rivision`, production branch `demo-ready` (or merge it into `main` first).
2. Database: Vercel Storage → Neon (adds `DATABASE_URL`), or a Render Postgres. Set `DIRECT_URL` to the unpooled URL (see `.env.example`).
3. Environment variables: `NEXTAUTH_SECRET` (`openssl rand -base64 32`), `NEXTAUTH_URL` (the Vercel URL), `GROQ_API_KEY` (or `DEMO_MODE=true` for a key-free demo), `APP_TIMEZONE`, and optionally `NEXT_PUBLIC_PAYMENT_*`.
4. Redeploy, then open `/api/ready`: expect `ok: true`, `database: ok`.
5. Demo data on the hosted database: run `npm run db:seed-demo` locally with the production `DATABASE_URL`, and set `DEMO_PASSWORD` first so the passwords are not the public defaults.
