# 2026-12-14 - feat-missing-playwright-coverage (e2e-tests)

## Summary

Added missing Playwright API and calculation test coverage across Sales, Inventory, Purchase, Accounts, Auth, and Reports, and fixed `SCN-008` in `scenarios/003-money.yaml` so it actually executes `pi.decline` and asserts refusal instead of stopping at `CONFIRMED`.

## What changed

| File | Change |
|---|---|
| `scenarios/003-money.yaml` | Fixed `SCN-008` to call `pi.decline` and assert refusal while `pi.status` remains `CONFIRMED` |
| `tests/sales/missing-sales-coverage.api.spec.ts` (new) | Added `POST /proforma-invoices/calculate` negative charge/discount `400` check, empty `orderBookingIds` `400` check, and Order Booking `edge-detail`/`fabrication-detail` PUT persistence check |
| `tests/inventory/missing-inventory-coverage.api.spec.ts` (new) | Added `GET /inventory/ledger-report` structure check, `LOW_STOCK` excluding `DEPLETED` lots check, and deactivated `inventory-location` refusal on new stock lots |
| `tests/purchase/missing-purchase-coverage.api.spec.ts` (new) | Added `GET /inventory/purchases/edit-requests` envelope check |
| `tests/accounts/missing-accounts-coverage.api.spec.ts` (new) | Added `GET /tally/accounts/ledger-report` check and Ledger create/update persistence check |
| `tests/auth/missing-auth-rbac-coverage.api.spec.ts` (new) | Added unauthenticated `POST /auth/refresh` stale-token rejection check |
| `tests/reports/missing-reports-dashboard-coverage.api.spec.ts` (new) | Added Dashboard 6 KPI structure checks and `GET /reports/inventory/batch-consumption` check |

## Why

A full UI and API coverage audit of the Playwright suite identified gaps where scenarios were either untested (e.g. `inventory/ledger-report`, `LOW_STOCK` vs `DEPLETED`, deactivated location guard, negative charges/discounts on PI calculate) or false-positive (`SCN-008` never executing `pi.decline`).

## Test plan

**Automated tests (3,015 passing, 106 skipped, 40 failed, 1,741 did not run):**
- [x] `npx playwright test tests/sales/missing-sales-coverage.api.spec.ts tests/inventory/missing-inventory-coverage.api.spec.ts tests/purchase/missing-purchase-coverage.api.spec.ts tests/accounts/missing-accounts-coverage.api.spec.ts tests/auth/missing-auth-rbac-coverage.api.spec.ts tests/reports/missing-reports-dashboard-coverage.api.spec.ts`: verified new specs against local FE (`http://localhost:5173`) and BE (`http://localhost:5100/api/v1`)
- [x] `npx playwright test --reporter=list`: full suite run completed in 57.8m; pre-existing/new failures logged in `real-code-bugs.md`
