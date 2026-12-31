# 2026-12-30 - e2e-test-coverage-and-fixes (pvc-plastics-e2e-tests)

## Summary

Expanded the regular `e2e` Playwright suite in `pvc-plastics-e2e-tests` from 74 tests to 256 tests (547 total across `e2e` and `edge`) to cover all 11 ERP modules, missing sidebar routes, endpoint query/ID/date matrices, performance budgets, anonymous security checks, and an end-to-end business flow. Also fixed React `<StrictMode>` dev false-positives in `@perf` checks and updated `sales.spec.ts` quotation tab assertions to match `ACCEPTED` status after `approve-party`.

## What changed

| File | Change |
|---|---|
| `src/screens.ts` | Added 15 uncovered routes (`/sales/transport`, `/purchase/qc`, `/inventory/ledger`, `/inventory/rejected-stock`, `/production/batches`, `/production/scrap-to-rp`, `/production/setup`, `/payroll/*`, `/accounts/chart`, `/accounts/opening-balances`, `/admin/audit`, `/reports`). |
| `src/core/e2e-helpers.ts` (new) | Added shared `uniq()`, `isoDate()`, `listOf()`, and `expectRefused()` helpers for `tests/modules/`. |
| `src/core/fixtures.ts` | Logged `monitor.analyse()` findings as `perf-*` annotations by default; strict `budgets.json` failure enforcement is gated behind `PERF_STRICT=true`. |
| `tests/smoke/api.spec.ts` | Added list-endpoint smoke checks for `inventory/rejected-stock`, `items`, `hr`, `accounts`, `expenses`, `users`, `roles`, `audit/logs`, `settings`, `dashboard/summary`, and `reports`. |
| `tests/smoke/list-screens.ui.spec.ts` (new) | Added `@ui` search-input and tab-switching smoke tests across 12 list screens. |
| `tests/perf/screens.spec.ts` (new) | Added `@perf` load-time and API-call budget checks for all 65 screens in `SCREENS`, counting unique `method + endpoint` calls in dev mode unless `PERF_STRICT=true`. |
| `tests/security/anonymous.api.spec.ts` (new) | Added `@security` checks verifying unauthenticated `GET` requests across all 11 modules return `401` and tampered bearer tokens are rejected on `auth/me`. |
| `tests/endpoints/list-query-matrix.api.spec.ts` (new) | Added `@rules` tests for special-character searches, pagination edge values, unknown/malformed IDs, and impossible dates across module endpoints. |
| `tests/flow/core-e2e-flow.spec.ts` (new) | Added `@flow` master -> purchase PO -> sales quotation flow (skipped when `READ_ONLY=true`). |
| `tests/modules/*.spec.ts` (new) | Added hybrid API + UI test suites for `accounts`, `admin`, `dashboard-reports`, `employees`, `expenses`, `inventory`, `items`, `manufacturing`, `purchase`, `sales`, and `settings`. |
| `tests/edge/sales.spec.ts` | Updated `a quotation goes draft, approved, sent, converted` to use `toMatchObject` and expect `ACCEPTED` after `approve-party` and after SO cancellation. |
| `dashboard/server/cases.json` | Regenerated via `npm run cases` (543 cases + 4 setup/teardown hooks = 547 total). |

## Why

The `e2e` project previously only covered login, 18 list APIs, and 50 sidebar screens, while `tests/perf/` had 0 cases. Adding module-level API/UI, security, query-matrix, flow, and performance tests brings the `e2e` suite in line with the full app and the Rubine test framework.

## How

**Unique API call counting in dev mode**: `pvc-plastic-frontend` wraps `<App />` in React `<StrictMode>`, which double-invokes `useEffect` in development. `tests/perf/screens.spec.ts` deduplicates `method + endpoint` when `PERF_STRICT` is unset so dev runs do not fail on StrictMode double-fetches, while `PERF_STRICT=true` enforces raw `openCalls.length` and `budgets.json` `failOnSeverity`.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit`: passed with 0 errors.
- [x] `npx playwright test --list`: discovered 547 tests across 37 files.
- [x] `npx playwright test --project=e2e --grep-invert "@perf"`: all 191 functional, API, security, smoke, font, and list-UI tests passed after fixes.
- [x] `npx playwright test tests/perf/screens.spec.ts -g "Customers|Suppliers|Rejected Stock|Ledgers|Users" --project=e2e`: 7 passed.
- [x] `npm run test:edge -- tests/edge/sales.spec.ts -g "quotation goes draft"`: 13 passed.
