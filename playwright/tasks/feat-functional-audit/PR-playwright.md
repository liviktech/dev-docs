# 2026-12-22 - functional-audit (playwright)

## Summary

This PR adds 32 new audit spec files (and updates 2 existing specs plus generated API metadata) in `rubine-e2e-tests` to cover the remaining functional, security, calculation, state-machine, UI form, admin, master lifecycle, and mobile `/m` gaps of the Rubine Toughened Glass ERP. In total, 561 audit tests were run single-threaded (`--workers=1`), with 512 passing, 31 failing on 7 confirmed application bugs (`RUBINE-001` to `RUBINE-007`), and 18 skipped due to missing tenant data or environment constraints.

**Application code fixes and full-suite re-runs are not included on purpose** - this PR only covers the `rubine-e2e-tests` repository, and the 5,171 pre-existing tests were not re-run. External-cost or Tally-posting endpoints (`ai-extraction`, `gst-logins/:portal/test`, Tally send/apply, and employee password endpoints) only test pre-call `401`/`403` refusals without triggering external calls.

## What changed

| File | Change |
|---|---|
| `api/endpoints.json`, `api/schemas.json` | Regenerated endpoint inventory (764 endpoints) and Zod schemas. |
| `tests/masters/master-crud.api.spec.ts` | Moved `/master/payment-terms/modes` to a read-only check block because create/update/deactivate routes are disabled by design. |
| `tests/security/segregation.api.spec.ts` | Updated `PU1a` and `PU1b` purchase-order payloads to include required `indentIds` and `supplierCode` fields. |
| `src/core/calc-setup.ts`, `dashboard/*`, `tools/suites.mjs` | Updated shared calculation setup and dashboard/suite metadata alongside the new audit specs. |
| `tests/calc/audit-helpers.ts` (new), `tests/calc/audit-pi-tax-model.api.spec.ts` (new) | Independent PI tax calculation checks (intra-state, inter-state, charges/discount split, rounding). |
| `tests/flow/audit-sales-money-reconcile.api.spec.ts` (new), `tests/flow/audit-purchase-money-reconcile.api.spec.ts` (new) | End-to-end money reconciliation across Final Invoice, payments, credit/debit notes, outstanding lists, debtors/creditors reports, and dashboard KPIs. |
| `tests/flow/audit-state-pi.api.spec.ts` (new), `audit-state-procurement.api.spec.ts` (new), `audit-state-work-order.api.spec.ts` (new) | State-machine and negative transition tests for PI, Indent, PO, Purchase Bill, QC, and Work Orders. |
| `tests/security/audit-payment-segregation.api.spec.ts` (new), `audit-self-approval.api.spec.ts` (new), `audit-external-precall.api.spec.ts` (new) | Maker-checker self-approval checks, rights matrix sampling, and pre-call `401`/`403` refusal checks for external/Tally endpoints. |
| `tests/masters/audit-employee-code.api.spec.ts` (new), `audit-master-lifecycle.api.spec.ts` (new), `audit-misc-gap.api.spec.ts` (new), `audit-number-sequences.api.spec.ts` (new) | Employee code rollover check, full CRUD/validation/auth lifecycle across 21 lookup masters, GSTIN/project/archive checks, and number sequence checks. |
| `tests/admin/audit-admin-endpoints.api.spec.ts` (new) | Notifications admin, company bank accounts, admin configuration, archive list/restore, superadmin read-only lists, and discovery GET endpoints. |
| `tests/endpoints/audit-impossible-dates.api.spec.ts` (new), `tests/dashboard/audit-dashboard-v2.api.spec.ts` (new), `tests/reports/audit-reports-gap.api.spec.ts` (new) | Impossible-date validation checks across modules/dashboards and report invariant checks. |
| `tests/accounts/audit-accounts-gap.api.spec.ts` (new), `tests/manufacture/audit-work-order-stock-gap.api.spec.ts` (new), `tests/purchase/audit-supplier-payment.api.spec.ts` (new), `tests/sales/audit-customer-payment.api.spec.ts` (new), `tests/sales/audit-order-booking-item.api.spec.ts` (new) | Accounts attachments/mappings, work-order stock preview/material choices, FIFO/explicit customer and supplier payments, and order-booking item totals. |
| `tests/smoke/audit-list-behaviour.ui.spec.ts` (new) | List screen tabs, search, filter reset, and pagination checks across 18 desktop routes. |
| `tests/ui-forms/audit-ui-master-forms.ui.spec.ts` (new), `audit-ui-access-forms.ui.spec.ts` (new), `audit-ui-expense-setup.ui.spec.ts` (new), `audit-ui-admin-setup.ui.spec.ts` (new), `audit-ui-product-budget.ui.spec.ts` (new), `audit-ui-sales-flow.ui.spec.ts` (new), `audit-ui-ops-flow.ui.spec.ts` (new) | Desktop UI create, read-back, reload, edit, validation, and deactivate/cleanup tests across masters, access, expense setup, admin/company, products, budgets, sales flow, and purchase/expense flow. |
| `tests/mobile/audit-mobile-layout-rbac.ui.spec.ts` (new), `audit-mobile-forms.ui.spec.ts` (new) | Mobile `/m` viewport (375x812) horizontal-overflow, touch-target, bottom-nav, RBAC no-access guard, and mobile form tests. |
| `tests/accounts/calc-missing.api.spec.ts` (new), `tests/purchase/calc-missing.api.spec.ts` (new), `tests/sales/calc-missing.api.spec.ts` (new) | Untracked calculation specs present in workspace (note: `accounts/calc-missing` `CALC-DN1` and `purchase/calc-missing` have pre-existing schema/route mismatches). |

## Why

A full functional audit was requested to close API and UI coverage gaps across the Rubine Toughened Glass ERP without modifying application code. The tests verify real backend and frontend behaviour, independent money calculations, maker-checker rules, state-machine guards, and mobile responsiveness.

## How

**Self-contained test data**: Each spec creates uniquely tagged records (using `RUN_TAG` or timestamps) and cleans up or deactivates created records at the end. Number sequences (`/admin/sequences`) are never modified.

**Single-threaded execution**: All new specs run with `--workers=1` against the local frontend (`http://localhost:5173`) and backend (`http://localhost:5100/api/v1`) using shared helpers in `src/core/`.

**Failing tests preserved**: Tests that expose confirmed application defects stay failing so they automatically turn green once backend/frontend fixes are merged.

## Decisions made

**Kept `RUBINE-001` to `RUBINE-007` failures visible instead of skipping them.** Skipping or loosening assertions would hide real defects; leaving them failing makes regression verification straightforward.

**Skipped `/admin/sequences` and external-side-effect calls.** Editing sequence configs affects live company numbering, and Tally-posting or AI vision endpoints trigger external side effects, so only safe pre-call `401`/`403` refusals were automated.

## Bugs found while testing (already there before, not fixed here)

**1. `RUBINE-001` - Impossible dates accepted (Medium).** List, report, and dashboard endpoints accept `2026-02-31` and `2026-13-01` and either return HTTP 500 or silently return `null`/empty dashboard cards instead of `400 VALIDATION_ERROR`.

**2. `RUBINE-002` - Party GSTIN check accepts malformed GSTIN (Low).** `GET /master/parties/check-gstin?gstin=BAD` returns `200` instead of `400` (unlike the supplier endpoint).

**3. `RUBINE-003` - Project for unknown party returns 500 (Medium).** `POST /master/projects` with a non-existent `partyId` returns `500 INTERNAL_SERVER_ERROR` instead of `404`/`400`.

**4. `RUBINE-004` - Archive summary misses live modules (Low).** `GET /archive/summary` reports `0` for `CHECK_IN_OUT` and `ENQUIRY` even when `GET /archive?module=...` lists records.

**5. `RUBINE-005` - Saving work-order material choices returns stale data (Medium).** `PUT /work-orders/:id/material-choice` reads from the pool before transaction commit, returning the old choices in the `PUT` response.

**6. `RUBINE-006` - Employee creation fails past `EMP-999` (Medium).** `nextEmployeeCode()` truncates past 3 digits (`1000` -> `100`) and sequence counters collide with existing codes, returning `500` without login or a misleading `409 LOGIN_MOBILE_TAKEN` with login.

**7. `RUBINE-007` - Mobile New Customer Material loads Finished Products (Medium).** `/m/inventory/new-customer-material` calls `useProducts()` instead of Purchase Products, causing every save to fail with `400 INVALID_PURCHASE_PRODUCT`.

## Notes

- Local branch created in `rubine-e2e-tests` as `feat/functional-audit` with all changes left uncommitted for review.
- Full audit report and plain-English bug list were written outside this repository in `D:\Livik-projects\Internal-docs\Playwright\rubine\RUBINE_GLASS_COMPLETE_APPLICATION_AUDIT.md` and `D:\Livik-projects\Internal-docs\Playwright\rubine\RUBINE_CONFIRMED_BUGS.md`.

## Next steps

- Fix `RUBINE-001` through `RUBINE-007` in the backend/frontend repositories and re-run the failing specs.
- Resolve open product-owner questions (Category D1 to D11, including expense self-approval and PI change-request self-review).

## Test plan

**Automated tests (run single-threaded with `--workers=1` against local UI and API):**
- [x] `tests/flow/audit-sales-money-reconcile.api.spec.ts` and `audit-purchase-money-reconcile.api.spec.ts`: 14 passed.
- [x] `tests/flow/audit-state-pi.api.spec.ts`, `audit-state-procurement.api.spec.ts`, and `audit-state-work-order.api.spec.ts`: 19 passed.
- [x] `tests/security/audit-payment-segregation.api.spec.ts`, `audit-self-approval.api.spec.ts`, and `audit-external-precall.api.spec.ts`: 8 passed, 2 skipped (`SOD-LED1`, `SOD-TEN2`).
- [x] `tests/masters/audit-master-lifecycle.api.spec.ts` and `tests/admin/audit-admin-endpoints.api.spec.ts`: 29 passed.
- [x] `tests/ui-forms/audit-ui-*.ui.spec.ts` (7 specs): 22 passed, 1 skipped (`UIF-SR1`).
- [x] `tests/mobile/audit-mobile-layout-rbac.ui.spec.ts` and `audit-mobile-forms.ui.spec.ts`: 5 passed, 1 failed (`MOB-CM1` on `RUBINE-007`).
- [ ] `tests/endpoints/audit-impossible-dates.api.spec.ts`, `tests/dashboard/audit-dashboard-v2.api.spec.ts`, `tests/masters/audit-employee-code.api.spec.ts`, `tests/masters/audit-misc-gap.api.spec.ts`, `tests/manufacture/audit-work-order-stock-gap.api.spec.ts`: fail on confirmed bugs `RUBINE-001` to `RUBINE-006`.
- [ ] Full 5,171-test pre-existing suite: not re-run (out of scope for this audit).
