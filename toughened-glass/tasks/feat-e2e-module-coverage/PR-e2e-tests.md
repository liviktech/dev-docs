# 2026-12-23 - e2e-module-coverage (e2e-tests)

## Summary

The Playwright suite had gaps in six modules: Purchase, Sales, Production, Inventory, Expenses and Administration. This PR adds API and UI tests for every page in each module's side-nav dropdown, plus a separate set of calculation tests for each module. Existing specs that broke because the app changed (button names, GST on freight, customer wording) are fixed in the same PR.

Tests that hit a real app bug are kept in the suite, tagged `@bug`, and fail on purpose. They are not skipped. Each bug is written up in the Internal-docs folder for its module.

**Application fixes are not included on purpose** - see "Bugs found while testing" below. This PR only adds tests and fixes the tests themselves.

## What changed

| File | Change |
|---|---|
| `tests/admin-catalog/` (new, 33 files, about 163 tests) | Administration, Master Data: Product Details tabs (Glass Types, Colors, Finishes, Thickness), Items, Purchase Products, Layers, Logos, Charge Per, Work Centers, Shifts, Designations, Ports, Destinations, Product Types. Calculation tests in `calc-catalog.api.spec.ts` (CALC-AC1 to AC7) |
| `tests/admin-billing/` (new, 20 files, about 155 tests) | Administration, Billing and Finance: Tax Profiles, Charges, Order Charges, Purchase Charges, Invoice Terms, Sales Reps, Sequences. Six `calc-*` files (CALC-AB1 to AB68) |
| `tests/admin-system/` (new, 11 files, about 211 tests) | Roles and Access, rights picker, users, Employee, attendance sheets and rights. Calculation tests in `calc-payroll.api.spec.ts` (CALC-AS1 to AS12) |
| `tests/admin-settings/` (new, 12 files, about 159 tests) | Company Profile, bank accounts, Admin Configuration, Notifications, Archive, rights, payment modes. Calculation tests in `calc-gst-state.api.spec.ts` (CALC-AD1 to AD7) |
| `tests/purchase/` (8 new files) | Indent and PO rules, purchase bills, edit requests, masters, returns, QC, screens (UI), and `calc-purchase-model.api.spec.ts` |
| `tests/sales/` (8 new files) | Enquiry, Order Booking flow, Proforma flow, PI change request (UI), dispatch, final invoice / payment / e-way flow, sales visit, and `calc-sales-model.api.spec.ts` |
| `tests/manufacture/` (10 new files) | Work Order, FIR, Production Plan, production scan (API and UI), and two calculation model files |
| `tests/inventory/` (7 new files) | Stock, locations, customer material, rejected stock, rights, pages (UI), and `calc-inventory-model.api.spec.ts` |
| `tests/expenses/` (8 new files) | Bills, entries, categories, change requests, rights, setup, and `calc-expense-model.api.spec.ts` |
| `tests/invoice/calc-debit-note.ui.spec.ts`, `calc-export-invoice.ui.spec.ts`, `calc-partial-invoice.ui.spec.ts` (new) | UI calculation tests for debit notes, export invoices and partial invoices |
| `src/core/admin-billing-flow.ts`, `admin-catalog-flow.ts`, `admin-settings-flow.ts`, `admin-system-flow.ts` (new) | Shared helpers for the four Administration groups |
| `src/core/expense-flow.ts`, `inventory-flow.ts`, `production-flow.ts`, `purchase-flow.ts`, `sales-flow.ts` (new) | Shared helpers for the other five modules |
| `src/core/invoice-flow.ts` | `createPurchase` can take an existing supplier, uses a more unique suffix, and counts GST on freight (migration 299) in the expected total |
| `src/core/ui.ts` | Combobox open falls back to focus and Enter when the click is swallowed. New `pickCustomer` helper that retries until the customer shows in the field |
| `src/core/calc-setup.ts` | Sets the test company GSTIN along with the state when the company has none |
| `src/scenarios/engine.ts` | Small fix, no change to how scenarios are written |
| `tests/setup/2-seed.setup.ts` | Seed also sets the company GSTIN when it is missing |
| `tests/attendance/attendance.api.spec.ts`, `attendance-rules.api.spec.ts` | Repaired stale checks so they match the current attendance API |
| `tests/purchase/*`, `tests/sales/*`, `tests/inventory/*`, `tests/expenses/*`, `tests/manufacture/*`, `tests/flow/step7-material-expense.api.spec.ts`, `tests/invoice/calc-*.ui.spec.ts` (changed) | Fixes to existing specs: renamed buttons and dialogs ("Party Approve" to "Customer Approve"), GST on freight in expected totals, more reliable waits and unique names. No new coverage in these edits |
| `docs/calculation-test-cases.md` | Added an Administration section and updated the earlier modules. 313 cases (293 API, 20 UI), 71 of them new |
| `dashboard/server/calc-inputs.json`, `cases.json`, `dashboard/src/components/CalcInputs.tsx`, `CaseDetailPanel.tsx`, `RunDetail.tsx` | Small dashboard updates so the new calculation cases show up |

## Why

The earlier suite covered the main flows but not every page, rule and right in each module. The request was to go module by module, read every page and its existing tests, and add every missing API and UI case, with calculation tests kept apart and listed in one document.

The easy part was the list pages. The real work was the cross-module flows (for example Enquiry to Order Booking to Proforma to Invoice, and Indent to PO to Purchase to Stock) and the rights checks, which need a fresh user and role per test.

## How

**One folder per page group**: each Administration group has its own folder and its own helper file, so a group can be run alone with `npx playwright test tests/admin-catalog`.

**Fresh data per test**: every test creates its own records with a unique name, because the database is shared with other people. Tests do not edit seeded records, and the company profile is only read, never changed.

**Calculation tests kept apart**: they live in `calc-*` files, use ids like `CALC-AC1`, and are listed in `docs/calculation-test-cases.md`. They also still run with their module.

**Bug tests stay in**: a test for a known bug is tagged `@bug` and fails until the app is fixed. Each has a short write-up with title, where, steps, expected, actual and the test name.

## Decisions made

**Ports and Destinations tested although hidden.** They are not in the side nav, but the pages and APIs still exist, so they got tests.

**Partners (Customers and Suppliers) not repeated in Administration.** They moved into the Sales and Purchase menus and are covered by those modules.

**Employee tests use a real login.** Rights tests need a user who can actually sign in, so employees are created with a login mobile and cleaned up by name pattern (`E2E` and `RBAC E2E`).

## Bugs found while testing (already there before, not fixed here)

Administration alone has 51 bug write-ups in `D:\Livik-projects\Internal-docs\Toughened-glass\administration\` (see its `README.md` for the table). The common patterns:

**1. `activeOnly=true` is ignored.** Many master lists still return inactive records.

**2. Status switch needs the Delete right.** The Edit right enables the switch, but turning a record off is refused without Delete.

**3. Names that differ only in letter case are accepted.** For example `Glass` and `glass` both save.

**4. Employee code breaks after EMP-999.** The next code is built with `LPAD(...,3)`, so EMP-1000 becomes EMP-100, which already exists, and employee create returns 500. See `attendance.repository.ts` around line 372. This blocked about 63 rights tests until the test rows over EMP-900 were removed from the local database.

**5. Roles and Access and Company Profile bugs.** The `@bug` tests for these fail on purpose, and each has its own write-up in the Administration folder.

Bugs from Purchase, Sales, Production, Inventory and Expenses are in their own module folders under `D:\Livik-projects\Internal-docs\Toughened-glass\`.

## Notes

- Not covered in Administration: switching notification events on, saving a different valid company name, GSTIN or state, e-way bill and e-invoice flows (the test company has no GSTIN of its own), expense restore from Archive, the last Super Admin rule (to protect the seeded admin), and the Attendance and Payroll tabs, which are switched off in the app (their API is tested).
- The Proforma form's auto-apply of charges is tested only through the calculate API. Real document sequences are only read; writes go to a sandbox sequence.
- Expenses GST split cases CALC-EX11 to EX15 still skip, because the test company has no GSTIN.
- The seed and `calc-setup.ts` set the company GSTIN only when it is empty. If you run them against a shared database, check that first.
- The database used was the local `rubine_toughened_glass`, backend on port 5100 and frontend on 5174. Tests need `LOCAL_UI_URL=http://localhost:5174`.
- Generated output folders (`test-results`, `playwright-report`) were removed before writing this and are not part of the change.

## Next steps

- Fix the Employee code bug so creating the 1000th employee works.
- Fix the `activeOnly` filter and the status switch right, then remove the `@bug` tag from the tests that start to pass.
- Re-run the 63 rights tests in `tests/admin-billing` that were skipped by the employee code blocker. They have not been re-run since it was cleared.
- Check the four catalog UI cases that failed in the last partial re-run: AC-DEST-UI3, AC-DEST-UI5, AC-DEST-UI6 (Destinations add, details, edit) and AC-TH-UI8 (Glass Thickness, View right only). The cause is not known. The UI had been down during the earlier run, so a cold start timeout is possible.

## Test plan

**Automated tests (Administration run group by group; the other five modules were run module by module earlier):**
- [x] `tests/admin-system`: 353 passed, 2 failed on purpose (the `@bug` role tests)
- [x] `tests/admin-settings`: 247 passed, 3 failed on purpose (`@bug`), 1 skipped
- [x] `tests/admin-billing`: 414 passed, 15 failed on purpose (`@bug`), 63 skipped by the employee code blocker. Not re-run after the blocker was cleared
- [ ] `tests/admin-catalog`: last full run 141 passed, 28 failed, almost all UI tests, while the frontend was down. A partial re-run of the UI cases gave about 40 passed and 4 failed (AC-DEST-UI3, UI5, UI6 and AC-TH-UI8). Not fully re-run and the 4 are not analysed
- [ ] A single combined run of all four Administration folders was not done, on purpose (skipped to save time)
- [ ] Purchase, Sales, Production, Inventory and Expenses specs: run per module when each was written. They were not re-run together for this PR

**Manual checks (local):**
- [x] Deleted the six leftover test employees (EMP-994 to EMP-999) from the local database after approval, then employee create worked again (max code EMP-788)
- [ ] Not checked: a clean run on a fresh database, and a run against any shared or staging environment
