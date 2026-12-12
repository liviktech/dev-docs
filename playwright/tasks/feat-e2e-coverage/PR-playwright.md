# 2026-12-07 - e2e-coverage (playwright)

## Summary

This PR expands API and UI E2E coverage across Auth, Purchase, Inventory, Sales, Manufacture (Production), and API schema/endpoint checks in the Playwright repository (`rubine-e2e-tests`). It also fixes `SINGLE_TAB=true` isolation in `src/core/fixtures.ts` and `tests/auth/login.spec.ts` so signed-out and multi-tab auth tests run reliably when connected over CDP.

**Application code fixes are not included on purpose** - this PR only covers the `rubine-e2e-tests` repository. Four tests in Sales and Manufacture intentionally fail against the current backend because they assert the expected business rules for undocumented/unfixed backend gaps (listed under "Bugs found while testing").

## What changed

| File | Change |
|---|---|
| `src/core/fixtures.ts` | Uses an isolated `context.newPage()` instead of `sharedTab` when `storageState` is not a file path (signed-out tests), avoiding CDP input drops under `SINGLE_TAB=true`. |
| `src/core/schema-validator.ts` (new), `api/schemas.json` (new), `tools/zod-to-openapi.mjs` (new), `tools/api-drift.mjs` (new), `package.json` | Adds Zod-to-OpenAPI schema export, schema validation helper, and API drift tooling. |
| `api/endpoints.json`, `api/examples.json`, `tools/api-inventory.mjs`, `tools/api-explorer.mjs`, `tools/api-explorer-page.mjs`, `tests/endpoints/endpoints.spec.ts` | Updates generated endpoint inventory, request examples, explorer scripts, and endpoint smoke assertions. |
| `tests/auth/auth.api.spec.ts` (new), `tests/auth/login.spec.ts` | Adds full Auth API suite (login, `/me`, refresh, logout, forgot/reset password, cookie flags, concurrency, tenant isolation) and expands login/session UI tests (fixing cross-tab logout under `SINGLE_TAB=true`). |
| `tests/purchase/suppliers.spec.ts` (new), `inventory-purchase.api.spec.ts` (new), `quality-check.spec.ts` (new), `purchase-return.api.spec.ts` (new), `purchase.ui.spec.ts` (new), `procurement.api.spec.ts` | Adds API and UI coverage across all 7 Purchase sidebar pages (Suppliers, Indent Request, Purchase Order, Purchase, Quality Check, Purchase Return, Supplier Payments). |
| `tests/inventory/locations.api.spec.ts` (new), `rejected-stock.api.spec.ts` (new), `inventory.api.spec.ts`, `inventory.ui.spec.ts` | Adds API and UI coverage across all 5 Inventory sidebar pages (Stock, Rejected Stock, Stock Movements, Party Material, Locations). |
| `tests/sales/party.ui.spec.ts` (new), `sales-visit.ui.spec.ts` (new), `party.api.spec.ts`, `sales-visit.api.spec.ts`, `enquiry.api.spec.ts`, `order-booking.api.spec.ts`, `proforma-invoice.api.spec.ts`, `final-invoice.api.spec.ts`, `final-invoice.ui.spec.ts`, `dispatch.api.spec.ts` | Adds missing UI specs for Party and Sales Visits, Payment History modal check on Party Payments, and business rule/validation/lifecycle tests across all 8 Sales sidebar pages. |
| `tests/manufacture/work-order.api.spec.ts`, `work-order.ui.spec.ts`, `production-plan.api.spec.ts`, `production-scan.api.spec.ts`, `fir.api.spec.ts`, `fir.ui.spec.ts` | Adds Work Order approval/reject locks, Production Plan self-review/cancel/delete rules, `-R1` replacement completion, FIR status transitions, and Production Plan/FIR UI checks. |

## Why

Module-by-module audits against the backend and frontend code showed missing UI coverage (such as Party, Sales Visits, Purchase, and Inventory screens) and untested business rules, boundary checks, and status locks. Expanding these tests ensures regressions and missing server validations are caught automatically.

## How

**Signed-out isolation under `SINGLE_TAB=true`**: In `src/core/fixtures.ts`, `sharedTab` is only reused when `storageState` is a file path string. Tests overriding `storageState` to `{ cookies: [], origins: [] }` get a fresh page in their isolated context. Multi-tab auth tests open a second tab via `page.context().newPage()` with a full URL derived from `page.url()`.

**Tests assert expected rules even on known backend gaps**: Where backend endpoints currently allow invalid state changes (such as editing a sales visit after check-out, paying a `DRAFT` Final Invoice, deleting a `SUBMITTED` Production Plan, or rejecting an `IN_PROGRESS` Work Order after scans), the tests assert the expected `400` refusal so they turn green once the backend fixes land.

## Decisions made

**Isolated page for signed-out tests instead of disabling `SINGLE_TAB=true`.** Keeping `SINGLE_TAB=true` for signed-in tests preserves fast single-window execution while giving signed-out tests a clean browser context without CDP input issues.

## Bugs found while testing (already there before, not fixed here)

**1. Sales Visit allows editing or deleting a visit after daily check-out.** `PUT /sales-visits/:id` and `DELETE /sales-visits/:id` do not check the parent `sales_visit_day` status, returning `200` instead of `400 DAILY_VISIT_CLOSED`.

**2. Final Invoice allows recording payments on `DRAFT` invoices.** `POST /final-invoices/:id/payment` only blocks `CANCELLED` and `DECLINED` invoices, returning `200` on an unconfirmed `DRAFT` invoice instead of `400 FINAL_INVOICE_NOT_PAYABLE`.

**3. Production Plan allows deleting a `SUBMITTED` plan directly.** `DELETE /production-plans/:planId` only checks `status === 'APPROVED'`, returning `200` on a `SUBMITTED` plan instead of `400`.

**4. Work Order allows rejecting an `IN_PROGRESS` order after production scans.** `PATCH /work-orders/:id/reject` only blocks `COMPLETED` and `CANCELLED` work orders, returning `200` and returning stock even after pieces have been scanned.

## Notes

- Branch created locally as `feat/e2e-coverage` with all changes left uncommitted for review.
- Detailed backend/frontend fix recommendations were written outside this repository in `D:\Livik-projects\info\docs\Rubine-glass\sales-module-gaps.md` and `D:\Livik-projects\info\docs\Rubine-glass\manufacture-module-gaps.md`.

## Next steps

- Fix the 4 backend gaps listed above so the 4 failing Sales and Manufacture rule tests pass.
- Re-run the full Playwright suite (`npx playwright test`) after backend fixes are merged.

## Test plan

**Automated tests (run against local backend and frontend under `SINGLE_TAB=true`):**
- [x] `tests/auth` (`npx playwright test tests/auth`): 49 passed.
- [x] `tests/manufacture` (`npx playwright test tests/manufacture --max-failures=0`): 43 passed, 2 failed on expected backend gaps (`production-plan.api.spec.ts:313` and `work-order.api.spec.ts:219`).
- [x] `tests/sales/party.ui.spec.ts`: 4 passed (after final edit).
- [x] `tests/sales/final-invoice.api.spec.ts:76`: passed (after final edit).
- [x] `tests/sales/dispatch.api.spec.ts:107`, `tests/sales/order-booking.api.spec.ts:142`, `tests/sales/order-booking.api.spec.ts:160`, `tests/sales/proforma-invoice.api.spec.ts:296`, `tests/sales/proforma-invoice.api.spec.ts:320`: passed.
- [ ] `tests/sales/sales-visit.api.spec.ts:273` and `tests/sales/final-invoice.api.spec.ts:203`: fail on expected backend gaps (`DAILY_VISIT_CLOSED` and `FINAL_INVOICE_NOT_PAYABLE`).
- [ ] `tests/purchase`, `tests/inventory`, and `tests/endpoints`: not re-run in this session.
