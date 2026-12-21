# Plan: Eyegen API E2E test suite

Repo: `playwrights/eyegen-e2e-tests` (empty). Template: `playwrights/rubine-e2e-tests`.
API only, runs locally. No browser UI tests, no n8n, no deployment.

## Facts that shape the plan

| Finding (eyegen backend) | Effect |
| --- | --- |
| About 630 route registrations in 23 modules | Endpoint coverage is generated, not hand-written |
| Swagger in the backend covers 8 areas only | The explorer builds its spec from routes + Zod schemas |
| `.env` points at a cloud (Neon) database and a real notification service; a GSTIN key is set | The suite starts the backend with its own settings (below) |
| Login is by email; `POST /root-user/tenants` creates a company with a DIRECTOR and a default temporary password | `tenant:create` needs a superadmin login |
| No endpoint deletes a tenant | `cleanup` can only deactivate; a disposable database is reset with `db:reset` |
| Rate limits per IP: 500 / 15 min, and 10 / 15 min on login | Sign in once and reuse the token; wait and resume on 429 |

## Safe environment

The suite starts the backend itself with these overrides, without editing the backend `.env`:

- Database: the cloud Neon database from the backend `.env`, one test company only (decided 2026-12-17)
- `NOTIFICATION_SERVICE_URL=` (empty), `NOTIFICATION_WORKER_MODE=off` (also stops the Tally nightly job)
- `GSTIN_API_KEY=` (empty), `GST_PROVIDER=MOCK`

The suite refuses to run unless the signed-in company equals `TEST_TENANT_ID`.
`dotenv` does not overwrite variables that are already set, so the overrides win.
Phase 1 confirms this with a check before any write test exists.

## Structure

```text
eyegen-e2e-tests/
  .env.example  modules.json  budgets.json  playwright.config.ts  package.json  run-tests.cmd
  scenarios/     YAML business cases
  api/           endpoint list, examples, schemas, rules
  src/config.ts  src/core/ (api, auth, fixtures, state, flow, calc, known-bugs)
  src/reporters/ summary, api-explorer        src/scenarios/engine.ts
  tests/         setup, auth, endpoints, security, flow, perf, scenarios, one folder per module
  tools/         run, menu, setup-env, tenant-create, cleanup, code-check, api-explorer
  dashboard/     React page + local server
  docs/
```

Reporters: list, Playwright HTML (`npm run report`), JSON, summary, Swagger-style page.

## Phases

Each phase ends with a check. Nothing is committed unless you ask.

| # | Phase | Contents | Done when |
| --- | --- | --- | --- |
| 1 | Foundation | Config, safe backend start, sign-in, token refresh, 429 wait, seed master data, tenant create | Sign-in and seed pass on the test database; HTML report opens |
| 2 | Endpoints + Swagger | Route inventory, drift check, one check per endpoint, 401 checks, results page, live Swagger UI | Every route is listed as checked or skipped with a reason |
| 3 | Flows and rules | Purchase to stock; sales order to MO, 11 stages, sterilisation, dispatch, invoice, receipt; refusals | Both chains pass or each failure is a recorded bug |
| 4 | Module tests | Masters, sales, purchase, inventory, production, quality, traceability, expenses, Tally, reports, settings, roles, tenant isolation | Each module runs alone with `--modules=` |
| 5 | Calculations | GST split and rounding, discounts, charges, TCS, currency, balances, stock and reservation quantities, shelf life; expected values worked out in the suite, not copied from backend code | Each set also accepts your own values |
| 6 | Local dashboard | Port from Rubine: overview, history, input / expected / actual, CSV and JSON export, read-only switch, change tenant, manual calculation input | `npm run dashboard:local` runs a suite and a single calculation |
| 7 | Extras and docs | Scenarios, known bugs, performance budgets, backend code check, menu, README and docs | A fresh clone works by following the README |

## Working rules

- The backend and frontend repos are not changed. Bugs found are reported as `@bug` tests.
- The business rules in the backend `CLAUDE.md` (stage gates, hard stops, release rules) are the expected behaviour. Where the code differs, it is reported, not adjusted to.
- External actions (email, WhatsApp, e-invoice, Tally push) are tested only for refusal or mock behaviour.

## Needed from you

1. The test company login (email and password).
