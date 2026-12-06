# Rivision demo

A five-minute walkthrough that needs **no API key**. In demo mode the AI is a deterministic offline stand-in: questions come from the study material's headings and answers are scored by how many of the material's key terms they use. The product flow is real; only the AI is simulated, and a banner on every page says so.

## Start it

**Docker (nothing else to install):**

```bash
docker compose up --build        # http://localhost:3000
```

This starts Postgres, applies migrations, loads the demo accounts and serves the app with `DEMO_MODE=true`. If port 3000 is taken: `APP_PORT=3200 docker compose up --build`. Stop with `docker compose down` (add `-v` to wipe the database).

**Without Docker** (Node 20+ and any Postgres):

```bash
npm install
cp .env.example .env     # set DATABASE_URL, DIRECT_URL and NEXTAUTH_SECRET
npm run db:migrate
npm run db:seed-demo
npm run demo             # DEMO_MODE=true, mock AI, http://localhost:3000
```

Re-running `npm run db:seed-demo` resets the demo accounts to the state below.

## Accounts

| | Email | Password | Notes |
|---|---|---|---|
| Learner | `demo@rivision.app` | `demo-learner-1` | Pro plan, 3 topics, 6 questions (2 due today), 4-day streak, score history |
| Admin | `admin@rivision.app` | `demo-admin-1234` | One pending payment (UTR `DEMO-UTR-000123`) to approve |

`DEMO_PASSWORD` overrides both passwords if set.

## Walkthrough

1. **Profile** (sign in as the learner). Streak, average score and the revision calendar are already populated.
2. **Revise** (`/daily`). Choose **Theory Q&A** and start. The first two questions are tagged *Due for review*: they are the saved questions whose review date has arrived. The other three are fresh questions for the weakest topics. Answer all five (a few sentences each; the answer needs 15+ words to score above 40) and submit. You get a score per question and feedback listing the key terms you covered or missed. Behind the scenes each question is rescheduled from its score (the date is stored, not shown).
3. **Generate** (`/generate`). Paste notes under a title with numbered capitals headings (for example `1. SLIDING WINDOW`) and generate. One coding problem per heading appears in the topic.
4. **Plans** (`/pricing`, `/payment`). Free is 20 AI questions a month, Pro 200, Premium unlimited. Generating past the limit returns a clear "upgrade" message. Payment is manual: the learner submits a UPI/bank reference and an admin approves it.
5. **Admin** (sign out, then sign in as the admin, `/admin`). Approve `DEMO-UTR-000123`. The paying user's plan and expiry update immediately. As the learner, `/admin` redirects to your profile, and the admin API returns 403.

## What to point out

- Spaced repetition: a pass doubles a question's interval (x2.5 at 85+), a fail brings it back tomorrow.
- Plan limits are reserved in the database before the AI is called, so parallel requests cannot exceed them (covered by a concurrency test).
- Admin access is checked against the database on every request, not the session token, so a demoted admin loses access at once.

## Switching to the real AI

Set `GROQ_API_KEY` and remove `DEMO_MODE` (or set `DEMO_MODE=false`). With Docker: `GROQ_API_KEY=... DEMO_MODE=false DEMO_SEED=false NEXTAUTH_SECRET=$(openssl rand -base64 32) docker compose up --build`.

## Do not expose a demo publicly as-is

The demo accounts have known passwords and the default `NEXTAUTH_SECRET` in `docker-compose.yml` is a placeholder. For a shared demo, set a real `NEXTAUTH_SECRET` and a `DEMO_PASSWORD`.

## Interview questions and answers

**1. What does Rivision do, in one breath?**
It turns a learner's own study material (notes, PDFs, DOCX, links) into practice questions, then runs a daily five-question session that puts questions due for review first and fills the rest with new questions on the weakest topics. Each answer is graded and the question is rescheduled from its score.

**2. How does the scheduling work?**
`nextSchedule` in `src/lib/db.ts`: a score of 60 or more doubles the interval (x2.5 at 85+), capped at 180 days; below 60 the question comes back tomorrow. It is a simplified SM-2: one multiplier instead of a per-card ease factor, which is easier to reason about and to test. The rule is a pure function with unit tests in `tests/schedule.test.ts`.

**3. How do you stop a user from going over their monthly AI quota with parallel requests?**
The quota is reserved before the AI is called, in one conditional `UPDATE ... WHERE questions <= limit - wanted` (`reserveQuota` in `src/lib/usage.ts`). Postgres serialises the row update, so two parallel requests cannot both pass the check. Questions that were reserved but not generated are given back with `releaseQuota`. `tests/usage.db.test.ts` fires parallel reservations at a real Postgres and checks the total never exceeds the limit.

**4. Why is the rate limiter in Postgres rather than in memory or Redis?**
In memory, every serverless instance would have its own counter, so the limit would not hold on Vercel. Redis would work but is one more service to run. One atomic `INSERT ... ON CONFLICT DO UPDATE ... RETURNING` per check keeps a fixed window per key with no extra infrastructure. If the table is unreachable it fails open, so an outage there does not lock everyone out of sign-in. The trade-off is a database round trip per limited request, which is fine at this scale.

**5. How is admin access enforced?**
`requireAdmin()` re-reads the role from the database on every request instead of trusting the role in the JWT, so a demoted admin loses access immediately rather than when the token expires. The admin page redirects non-admins on the server. `tests/admin-access.db.test.ts` checks 401 signed out, 403 for a learner and 200 for an admin.

**6. How is input validated?**
Every route with input parses it through a zod schema in `src/lib/validation.ts` via small helpers (`parseBody`, `parseQuery`, `parseWith`) that turn a failed parse into a 400 with a readable message. Schemas only let editable fields through, so a body cannot set `userId` or `id`. Path ids and the multipart fields of `/api/generate` go through the same schemas.

**7. How does the app run without an API key?**
`llmProvider()` in `src/lib/ai.ts` picks `mock` when `LLM_PROVIDER=mock`, when `DEMO_MODE=true`, or when no `GROQ_API_KEY` is set. The mock (`src/lib/ai-mock.ts`) is deterministic: it builds questions from the material's headings and scores answers by key-term coverage. The tests, the Playwright suite, CI and `docker compose up` all use it, so none of them need a key or the network.

**8. What happens when Groq retires a model or is overloaded?**
`chatWithFallback` tries each model in `GROQ_MODELS` in order. A retired model (404, or a 400 saying it is decommissioned) is remembered and skipped for the life of the process; a 429, a 5xx or a timeout moves on to the next model. If all models were rate-limited the user gets a 503 "busy" message, otherwise a 502. The model list is an environment variable, so switching models needs no code change.

**9. What would you watch out for when fetching user-supplied URLs?**
Server-side request forgery. `src/lib/extract.ts` only fetches public `http(s)` addresses: private, loopback and cloud-metadata ranges are refused, also after each redirect, with a 10 s timeout and a 3 MB cap. Uploads are capped by count and size, and ZIPs by entry count and unpacked size, to avoid zip bombs.

**10. How is it tested and deployed?**
Three layers: Vitest unit tests (scheduling, plans, time zones, validation, AI fallback), Vitest tests against a real Postgres (rate limit, quota concurrency, admin access, payment review), and Playwright against the production build with the mock AI. GitHub Actions runs lint, typecheck, all three suites, the build and a gitleaks scan of the whole history. On Vercel the build runs `prisma migrate deploy` before `next build`, so the schema is migrated before new code goes live; `/api/ready` reports whether the database is reachable and migrated.
