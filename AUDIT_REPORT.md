# FinLitter repository audit

**Audit refresh:** 24 December 2026  
**Scope:** Refreshed repository inspection and verification attempts. No application source files or database were changed. Documentation was reconciled with code. The guarded local PostgreSQL script stopped before database startup because Docker Desktop's Linux engine was unavailable. API and calculator test commands failed before test startup because npm reported `ENOSPC` (no space left on device).

## Executive summary

FinLitter is a React 19 / TanStack Start / Vite frontend, an Express 5 API, and a Prisma/PostgreSQL data layer. The frontend includes overview, login, signup, investments, calculators, goals, and Pulse/news routes. The API includes authentication, finance CRUD, calculator endpoints, goals, stock ledger/valuation, portfolio snapshots, and sourced-news endpoints. Prior repository checks recorded a successful web build, API tests, and Prisma validation; they were not repeated in this refresh. 

The application is **not yet demonstrably ready for an end-to-end live financial demo**. EMI, SIP, CAGR and FD calculation functions, API endpoints, and a calculator page are present, but the current test attempt did not run. XIRR and portfolio risk metrics remain absent. Dashboard income now adds currently effective recurring sources and selected-month income transactions; request-time monthly snapshots remain mutable. Stock portfolio valuation and snapshot APIs use manually entered prices; no automatic quote feed is connected. Browser behavior, database connectivity, and migration state remain unverified.

## Repository architecture and routes

### Frontend

- `apps/web`: React 19, TanStack Router / Start, Vite 7, Tailwind 4, Recharts, TanStack Query. File-based route tree is in `apps/web/src/routes` with generated `routeTree.gen.ts`.
- Routes include `/` (authenticated overview), `/login`, `/signup`, `/investments`, `/calculators`, `/goals`, `/news`, Pulse saved/watchlist/preferences routes, and `/news/$eventId`, plus not-found handling. Router tests cover mounting; a browser journey was not verified.
- API client and in-memory access-token handling: `apps/web/src/lib/api.ts`; auth context exists. Dashboard and investment pages call protected APIs. The simulator runs in-browser and does not persist runs.
- A root-mounted `InvestmentSimulator` is presented on the dashboard; investments page is a manual completed-trade ledger, not brokerage connectivity.

### Backend / endpoints

Express app at `apps/api/src/index.ts` listens on fixed port 3000, parses JSON/cookies, permits credentialed CORS from localhost and 127.0.0.1 Vite origins, and mounts:

| Prefix | Routes | Access |
|---|---|---|
| `/` | liveness text | public |
| `/auth` | `GET /ping`, `POST /signup`, `/login`, `/refresh`, `/logout`, `GET /protected` | mixed; protected route uses JWT, refresh/logout use cookie |
| `/accounts` | GET/POST `/`, GET `/:id`, PUT/DELETE `/:id` | JWT |
| `/income-sources` | GET/POST `/`, GET `/:id`, PUT/DELETE `/:id` | JWT |
| `/transactions` | GET/POST `/`, GET `/:id`, PUT/DELETE `/:id` | JWT |
| `/finance` | Dashboard; loans, budgets, bills, credit score; POST `/calculators/emi`, `/sip`, `/cagr`, `/fd` | JWT |
| `/finance/goals` | Financial goal operations | JWT |
| `/investments/stocks` | Trades/holdings/reversals, manual prices, portfolio valuation, rebalance preview, snapshots and comparisons | JWT |
| `/news` | Event feed/detail/filters/preferences; saved, watched and personalized feed modes | JWT |

Account/income/transaction CRUD is implemented in controllers and services; finance endpoints use Prisma directly in `financeController.ts`; dashboard aggregation is in `dashboardService.ts`. User ownership is applied in most reads/updates/deletes. API integration tests against a real HTTP server and database were not found.

### Persistence and migrations

Prisma schema is `prisma/schema.prisma`, PostgreSQL configured by `prisma.config.ts` / `DATABASE_URL`. Models cover users, sessions, accounts, transactions, income sources, loans, investments, stock trades, bills, budgets, monthly snapshots, and news sources/documents/failures, entities/aliases/identifiers/mentions, events/revisions/evidence/documents/entities, and user preferences.

Sixteen checked-in migration directories are present, including stock prices, portfolio snapshots and financial goals. A guarded local test setup is defined in `compose.test.yml` and `scripts/test-api-postgres.ps1`; it checks that the configured target is `127.0.0.1:5433/finlitter_test`, then would deploy migrations, generate Prisma Client, and run API tests. In this refresh it stopped at Docker startup because `//./pipe/dockerDesktopLinuxEngine` was missing. No test DB migration was applied. The applied/pending state of any other database remains unknown. Prior Prisma validation passed but was not rerun.

### Authentication / authorization

- Signup/login validate with Zod; passwords use bcrypt cost 10 (README says Argon2id, which does not match implementation).
- Access tokens are JWTs verified by `authenticate`; refresh tokens are random opaque values stored hashed in `Session`; refresh rotates by deleting old session and inserting a new one. Refresh cookie is HttpOnly, `SameSite=Strict`, path `/auth`, secure only in production, seven-day max age.
- Protected routers install authentication at router level. Stock, news, dashboard and CRUD data queries generally constrain by authenticated `userId`; tests check stock history scoping and token handling.
- No role model, fine-grained authorization, rate limiting, field-level encryption, or CSRF-specific mechanism was found. Signup duplicate-email race/error mapping and refresh rotation concurrency/reuse behavior lack integration coverage. README's AES-GCM/HKDF and rate-limiting claims are design text, not verified implementation.

### Financial features and pipeline

- Dashboard: accounts, recurring incomes, transactions, budgets, bills, loans, legacy investment aggregates, credit-score input, current-month summaries, heuristically detected recurring transactions, and monthly net-worth snapshots.
- Stock recordkeeping and analytics: immutable manual NSE/BSE trade entries, reversals, FIFO cost basis, realized P&L, per-user manually entered prices with seven-day freshness status, market value and indicative rebalance previews. Portfolio snapshots and historical comparisons exist. No automatic market feed or tax accounting; stock ledger remains separate from dashboard net worth.
- Calculators: API functions and authenticated endpoints for EMI, SIP future value, CAGR and FD maturity; `/calculators` presents assumptions and estimates. No XIRR or risk metric suite.
- Monte Carlo: browser-only 1,000-path monthly projection for equity/debt/gold, fixed assumptions, monthly contributions and P10/P50/P90 year-end chart. No seed, test, persistence, asset covariance, or historical data.
- News: registry-driven RSS ingestion, retries, duplicate/hash checks and failures; entity resolution; deterministic event classification with evidence, revisions and provenance; preference/filter/detail/saved/watchlist APIs and frontend. The API has an opt-in interval scheduler (`NEWS_INGESTION_ENABLED=true`) and creates an RSS adapter for enabled RSS sources. A real feed is not verified and requires enabled source rows and reachable sources. Tests use fixtures/mocks.

## System health results

| Check | Result | Evidence / limitation |
|---|---|---|
| Production frontend build | **PASS** | `npm run build --prefix apps/web`, Vite 7.3.7 client+SSR build completed. Third-party Rollup annotation/unused-import warnings only. |
| API TypeScript compile | **NOT RUN** | Initial `npx tsc` attempted npm registry lookup (network cache miss); direct `tsc.cmd` binary is absent. Root `tsconfig.json` exists; no API build script. |
| Web TypeScript compile | **NOT RUN** | No `apps/web/tsconfig.json` or installed local `tsc.cmd` found. Build itself succeeds. |
| Prisma schema validation | **PASS** | `npx prisma validate`. |
| Migration status | **UNKNOWN / BLOCKED** | Prisma schema-engine launch failed with `EPERM` before remote DB check; no migration applied. |
| API unit/database suite | **NOT RUN THIS REFRESH** | `npm run test:api` failed before test startup: npm reported `ENOSPC` (no space left on device). |
| Calculator client tests | **NOT RUN THIS REFRESH** | `npm run test:web:calculators` also failed before startup with npm `ENOSPC`; test source exists. |
| Isolated PostgreSQL setup | **BLOCKED** | `scripts/test-api-postgres.ps1` failed at `docker compose up`: Docker Desktop Linux engine pipe was missing. No migration or test ran. |
| API integration tests | **PARTIAL / NOT VERIFIED** | A local PostgreSQL runner and database-oriented tests now exist; no successful real HTTP + DB auth/browser journey was observed. `.http` files are still manual examples. |
| Auth flow + database | **PARTIAL** | Middleware behavior tested; no real signup/login/refresh/logout DB integration verification. |
| Database connectivity | **UNKNOWN** | Docker test DB unavailable; no successful DB connection observed during this refresh. |
| Browser console/network | **NOT RUN** | No live browser-backed authenticated session was available during repository checks. |
| Vite `Error: aborted` | **UNVERIFIED** | Root route has an 8-second abort timeout on `/auth/refresh` and reports an API-unavailable state; no captured browser reproduction or console/network trace to establish whether this explains the prior report. |
| CI | **PARTIAL** | `.github/workflows/web-build.yml` installs and builds web for PRs and pushes to `main`; it does not run API tests, typecheck, or Prisma validation. |

## Principal risks

1. README security and calculation claims need alignment with actual implementation; calculators exist, but no XIRR/risk suite or current successful test run is evidenced.
2. Monte Carlo UI is repeatable only in distribution, not run-by-run; random paths refresh on component recomputation and the weighted asset return construction omits covariance/correlation.
3. Dashboard monthly net-worth snapshot is overwritten on each request, so it is not a fixed month-end close. Budget progress remains stored/manual rather than transaction-derived.
4. Stock valuation depends on manually entered prices. Missing or stale prices block a complete valuation; no automatic quote source is connected.
5. Database-backed and browser verification remains incomplete. This refresh could not start tests due to disk space or the test database due to the unavailable Docker engine.

See [FEATURE_MATRIX.md](FEATURE_MATRIX.md), [MATHEMATICAL_GAP_ANALYSIS.md](MATHEMATICAL_GAP_ANALYSIS.md), and [SPRINT_BACKLOG.md](SPRINT_BACKLOG.md) for traceable status and concrete tasks.
