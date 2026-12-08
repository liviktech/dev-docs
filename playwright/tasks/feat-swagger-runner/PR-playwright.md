# 2026-12-08 - feat-swagger-runner (playwright)

## Summary

Adds two main sets of updates in `rubine-e2e-tests`: (1) Swagger API Explorer **Run All** and per-module **Run** buttons, live DB payload syncing (`npm run api:sync-examples`), and live run filtering; and (2) expanded Playwright API, UI, flow, mobile, and security test coverage across core modules.

## What changed

| File | Change |
|---|---|
| `tools/api-explorer.mjs` | Added `resolveDynamicTokens()`, server-side `seedLiveIds()` across master/transactional endpoints, `inferFromPropName()` for schema constraints, default `{ name, code }` bodies for `master/*` schemas without properties, and merging of `api/examples.local.json` over `api/examples.json`. |
| `tools/api-explorer-page.mjs` | Added **Run All** (`#runAllBtn`), **Stop** (`#stopRunBtn`), progress bar (`#runnerBar`), per-module **▶** run buttons, sequential/chained `runOperations()` with `readDomOverrides()` and `captureIds()`, and `liveResults` for status filter chips, module headers, and sidebar failure badges. |
| `tools/sync-api-examples.mjs` (new) | Added script to sign in to the target backend from `.env`, fetch up to 25 live records per collection, select state-matched IDs (`draft`, `approved`, `closed`), query `*-options` / `eligible-*` endpoints, clone matching fields into `api/examples.local.json`, and leave missing collections omitted. |
| `package.json` | Added `"api:sync-examples": "node tools/sync-api-examples.mjs"`. |
| `.gitignore` | Added `api/examples.local.json` so machine-local synced payloads are never committed. |
| `.env.example` | Added optional `TENANT_B_MOBILENUMBER` and `TENANT_B_PASSWORD` variables for tenant-isolation security checks. |
| `modules.json` | Updated module switches for expanded test suites. |
| `README.md`, `docs/ARCHITECTURE.md` | Updated documentation for expanded test modules and architecture notes. |
| `scenarios/003-money.yaml` | Updated money flow scenario assertions. |
| `src/core/fixtures.ts`, `src/core/flow.ts`, `src/core/roles.ts` (new) | Extended Playwright fixtures, flow helpers, and added role-based auth helpers. |
| `tests/setup/2-seed.setup.ts`, `tests/auth/auth.api.spec.ts`, `tests/endpoints/endpoints.spec.ts`, `tests/smoke/screens.spec.ts` | Updated setup seeding, auth checks, endpoint checks, and smoke screen coverage. |
| `tests/accounts/*` (new), `tests/dashboard/*` (new), `tests/mobile/*` (new), `tests/security/*` (new) | Added API and UI coverage for accounts, books, notes, dashboard, mobile views, and tenant-isolation security checks. |
| `tests/attendance/*`, `tests/expenses/*`, `tests/inventory/*`, `tests/manufacture/*`, `tests/masters/*`, `tests/purchase/*`, `tests/reports/*`, `tests/sales/*`, `tests/flow/*` | Expanded API, UI, and end-to-end flow specs (including `step7-*`, race, offcut, e-invoice/e-way-bill, reverse-cascade, and tally rules). |

## Why

The Swagger UI needed batch execution (**Run All** and module-by-module **Run**) plus real DB-backed payloads instead of empty/placeholder schema defaults. Alongside this, the Playwright suite needed broader API, UI, role-based, security, and cross-module flow coverage.

## How

**Sequential chained Swagger runner**: `runOperations()` sorts endpoints in `GET -> POST -> PUT -> PATCH -> DELETE` order, reads user-edited form inputs (`readDomOverrides()`), falls back to `/openapi.json` examples, captures listed/created IDs (`captureIds()`), and resolves path parameters by sub-resource prefix and parameter name.

**Live DB payload sync**: `npm run api:sync-examples` signs in as the `.env` test user, queries live `GET` and `*-options` endpoints, picks state-appropriate IDs (`DRAFT`/`PENDING` for `PUT`/`PATCH`/`DELETE`/`approve`, `CLOSED` for `reopen`, `APPROVED` for `payment`), and writes `api/examples.local.json` for `tools/api-explorer.mjs` to merge.

**Live UI status filtering**: `liveResults` records per-operation and per-module pass/fail/skip outcomes and updates the `✅ Passed`, `❌ Failed`, `⚠️ Blocked` filter chips, module header counts, and sidebar failure badges.

**Expanded Playwright specs**: Added new spec files under `tests/accounts/`, `tests/dashboard/`, `tests/flow/`, `tests/mobile/`, `tests/security/`, and `step7-*` UI/API specs, backed by `src/core/roles.ts` and `TENANT_B_*` credentials in `.env.example`.

## Decisions made

**Keep non-ID optional fields in schema fallback, omit only optional `*Id` fields.** Keeps editable non-ID fields visible in the Swagger JSON editor while avoiding `404 *_NOT_FOUND` errors from unseeded optional foreign-key IDs.

**Store synced payloads in gitignored `api/examples.local.json`.** Every developer's database has different IDs, so keeping synced payloads local avoids polluting git history.

## Test plan

**Automated checks:**
- [x] `node --check tools/api-explorer.mjs`: exited with code `0`.
- [x] `node --check tools/api-explorer-page.mjs`: exited with code `0`.
- [x] `node --check tools/sync-api-examples.mjs`: exited with code `0`.
- [ ] `npx playwright test` (full Playwright E2E/API/UI/security suite): not run in this session; run locally against your target environment before merging.

**Manual checks (local):**
- [x] `npm run api:sync-examples` against `http://localhost:5100/api/v1`: signed in and wrote `api/examples.local.json` (`225` endpoints, `35` live IDs).
- [x] Full 716-endpoint probe against temporary `EXPLORER_PORT=4011` connected to `http://localhost:5100/api/v1`: `421` passed (up from `296` baseline), `239` failed (domain-specific multi-step payloads, empty DB sub-collections, `409` state conflicts, and `3` backend `500`s), `56` skipped by `api/endpoint-rules.json`.
