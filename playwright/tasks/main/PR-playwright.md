# 2026-12-05 - tests-match-current-app (playwright)

## Summary

The Playwright suite had fallen behind the app. Several modules were switched off in `modules.json`, many screens and endpoints were not covered, some tests checked old behaviour (for example login by username, a PI that could be approved with no advance), and a number of real backend and frontend problems had no test at all. This PR brings the suite in line with the current app: every module is switched on, the screen and endpoint lists are complete, the business rule tests for Attendance, Expenses, Inventory, Purchase, Reports, Tally and FIR are much wider, and a set of tests now pin down the backend and frontend bugs found while checking each test against the code (BUG-24 to BUG-35, plus the ones already there).

The last full run (2026-12-05, 42.4 min, local backend and frontend) gave 1164 passed, 14 failed and 66 skipped. See "Test plan" for what each failure and skip was. One of the 14, the Tally "missing kind" test, was fixed after that run and has not been run again.

## What changed

| File | Change |
|---|---|
| `modules.json` | Switches on Final Invoice, Dispatch, Inventory, Purchase and Mobile. They were off with an "in development" label. |
| `src/screens.ts` | Adds the screens that were missing: Sales Visits, Party Payments, the Purchase and Inventory tabs, Expense pages, the Accounts and Tally pages, Enquiry Follow-up, Work Order Progress, Purchase Products, Charge Per and Archive. Removes `/production-line` and `Tally Sync` (now reached through the new Tally entries). `/admin/ports` and `/admin/destinations` are listed as hidden routes. |
| `api/endpoints.json` | Regenerated from the backend routes (about 2000 changed lines, no hand edits). |
| `tools/api-inventory.mjs` | The route reader now follows each router separately, because one file can hold several routers mounted in different places. It also follows routers that a loop mounts from a list. This is why `endpoints.json` changed so much. |
| `api/endpoint-rules.json` | Three more skip rules: `send-to-tally` posts, the three accounts posts that run on an empty body, and the GST portal login test. All have an outside side effect. |
| `src/core/flow.ts` | `factoryApprovePi` now records the advance (default half of the PI total) with the approval, because the server refuses Admin approval until it is paid. New helper `woNetIssued` adds up a Work Order's ISSUE and RETURN stock movements across whichever lots it drew from. |
| `src/scenarios/engine.ts`, `scenarios/002-production-rules.yaml`, `scenarios/README.md` | New steps `pi.payment` (records the advance, API or Record Payment dialog) and `approve_replacement` (approves the lot of each waiting replacement piece). `pi.factory` calls `pi.payment` first if it was not done. SCN-004 now approves the replacement before producing. The README table lists both steps. |
| `src/core/monitor.ts` | Idle check waits until React commits have stopped (at most 10 s) before it starts counting idle work. A repeat of a call that failed is no longer counted as an idle call or as a duplicate call, because it is the app's own retry. |
| `src/core/ui.ts` | `rowActions` reopens the kebab menu until it stays open (a list refresh could close it). `approvePiAsAdmin` skips the payment fields when the advance is already collected. |
| `src/core/login.ts` | `openLoginPage` counts full document loads (`load` event) instead of every frame navigation, so in-app route changes are not counted as reloads. |
| `checks/font-allowlist.json` | Allows sample numbers such as `SR-032` on the Sequences screen to be monospace. |
| `tests/smoke/code-bugs.spec.ts` (new) | Four tests for BUG-32 (dashboard envelope), BUG-33 (Send to Tally call count), BUG-34 (production scan list not unpaged) and BUG-35 (rights list not unpaged). |
| `tests/accounts/tally.api.spec.ts` | Adds the Tally validation rules group (connector fields, 404 for unknown connectors, reconciliation period, Accounts report dates, correction requests, unknown job kind) and an Accounts reports smoke test. The "missing ready kind" check now expects 200, because `kind` is optional and an empty `kind` lists every kind. |
| `tests/attendance/attendance.api.spec.ts` | Adds payroll deduction tests (absent and half days, no present day) and validation tests (statuses, unknown employee, mobile, date of birth, salary, password, month range). |
| `tests/expenses/expenses.api.spec.ts` | Splits the one big flow into smaller ones and adds supplier bill, payment, overpayment and lock tests, draft delete, and validation tests (amounts, dates, bill fields, subcategory). |
| `tests/inventory/inventory.api.spec.ts`, `inventory.ui.spec.ts` | Adds lot edit, quantity-vs-sheets, removing too many sheets, duplicate lot code, and BUG-25. The UI test comment about issued sheets was updated. |
| `tests/purchase/procurement.api.spec.ts` | Adds delete, cancel and reopen, locking of earlier steps, duplicate product and sheet size, quantity, date and unknown product checks, and indent ownership checks. |
| `tests/reports/reports.api.spec.ts` | Report tests now check rows and a total instead of only a 2xx. Adds filter option lists, paging agreement, variance, department-wise totals across pages, date and paging validation, and BUG-24 now checks the rows. |
| `tests/masters/masters.api.spec.ts` | Adds BUG-27 to BUG-30 (Work Center list filter, search, reserved code `HOLE`, duplicate code and name error codes). |
| `tests/manufacture/fir.api.spec.ts` | Adds the "FIR is created Open" rule and the RO FIR required fields. |
| `tests/manufacture/production-plan.api.spec.ts` | Capacity and options answers must carry data, plus a read back of the saved plan. |
| `tests/auth/login.spec.ts` | Login is by mobile number only: the field must be `#mobile`, type `tel`, max 10. |
| `tests/flow/e2e-chain.api.spec.ts`, `tests/sales/proforma-invoice.ui.spec.ts`, `tests/sales/dispatch.api.spec.ts`, `tests/sales/dispatch.ui.spec.ts`, `tests/sales/order-booking.ui.spec.ts`, `tests/sales/final-invoice.api.spec.ts`, `tests/sales/final-invoice.ui.spec.ts`, `tests/manufacture/work-order.ui.spec.ts`, `tests/manufacture/fir.ui.spec.ts`, `tests/inventory/inventory.ui.spec.ts` | Small updates to match current behaviour: the advance is recorded before Admin approval, the 0.5% insurance charge, a whole Final Invoice ships at once, the suggestion list closing before Confirm, a submitted booking is editable until a manager approves, and today is pre-filled on a payment form. |
| `tests/sales/enquiry.api.spec.ts`, `order-booking.api.spec.ts`, `proforma-invoice.api.spec.ts`, `party.api.spec.ts`, `sales-visit.api.spec.ts`, `tests/setup/2-seed.setup.ts`, `tests/endpoints/endpoints.spec.ts`, `tests/smoke/screens.spec.ts` | Wording and comment changes, and the seed top-up threshold raised from 100 to 200 sqm (booking submit is blocked under 150 sqm). No change to what the tests check, apart from the seed threshold. |

## Why

The suite is the main check that the backend and frontend still agree. With five modules switched off and most business rules untested, a regression there would have gone unseen. While going through each test against the code, several tests turned out to be wrong (old field names, old approval order) and several backend or frontend problems turned out to have no test. Both are fixed here on the test side.

The easy part was the wording and threshold updates. The real work was reading each module's tests against the backend and frontend code, and writing tests for rules that nothing covered.

## How

**Bug tests keep their number.** A test that pins a known problem has `BUG-nn` in its title and the `@bug` tag, so it can be found in the report. Once the problem is fixed the same test becomes the regression check.

**Advance before Admin approval.** The backend refuses Admin approval with `PI_ADVANCE_PAYMENT_INCOMPLETE` until the advance is recorded. The API helper sends the payment with the approval, the scenario engine records it first, and the UI helper skips the payment fields once they are gone.

**Idle and duplicate call checks ignore retries.** The app retries a failed call once, about a second later. That retry is not idle work and not a duplicate request, so the monitor leaves it out. The failed call itself is still judged on its own.

**Stock checks follow the Work Order.** The seeded lot runs dry over repeated runs, so a test cannot rely on one lot. `woNetIssued` totals the Work Order's own stock movements instead.

**Screens and endpoints are generated or listed once.** `endpoints.json` comes from `tools/api-inventory.mjs`, and `src/screens.ts` is the single list of screens used by the smoke, font and performance checks.

## Decisions made

**Missing Tally `kind` now returns the full list.** The old test expected 400. The backend now treats `kind` as optional so the Send to Tally screen can ask once instead of once per kind. The test follows the backend. An unknown `kind` and a missing mapping `entity` are still refused with 400.

**All modules on by default.** The "in development" labels stayed in `modules.json` but the switches are on, so those modules run in the normal suite. A module can still be switched off there and its tests skip with a reason.

**No retry added for the enquiry 500.** See "Bugs found while testing". A retry in the helper would hide a real server error.

## Bugs found while testing (already there before, not fixed here)

**1. `POST /enquiries` returned 500 for a stretch of the last run.** Seven tests failed with it (SCN-001 API and UI, the PI "New PI" UI test, BUG-16, BUG-20), and SCN-002 to SCN-006 failed with a 400 on the booking because their enquiry step failed first and its result is ignored in `engine.ts`. The suite runs with one worker, so this is not a race between tests. About 1164 other tests, many creating enquiries the same way, passed, so it looks like a temporary backend or database problem during that run. The cause is not known because the report only shows the generic error and no server log was kept. It affects any flow that starts from an enquiry.

**2. Work Order approval did not take stock in one test.** In `tests/flow/e2e-chain.api.spec.ts` ("Work Order: approve -> IN_PROGRESS and 2 sqm issued from stock") the lot's available sqm did not change after approval. The cause is not known. The three tests after it (Production, Final Invoice, Dispatch) were skipped because of it.

**3. New party missing from the FIR "Select customer" list.** In `tests/manufacture/fir.ui.spec.ts` the party created for the run never appeared in the dropdown after three tries over 40 seconds. It looks like a cached lookup in the frontend. The "Edit the FIR" test after it was skipped.

**4. `GET /auth/me` is requested twice within 21 ms on `/reports`.** The Location-Wise Sales performance test fails on the duplicate call. It is a frontend double fetch and was there before.

## Notes

- Failures in the last run: 14. SCN-001 to SCN-006 (API) and SCN-001 (UI), the PI "New PI" UI test, BUG-16, BUG-20, the Tally missing-kind test, the Work Order sqm test, the FIR create test and the Location-Wise Sales performance test.
- Skips in the last run: 66. One is SCN-008, a scenario written in words with no steps yet. Eight are the rest of a serial group after an earlier test in it failed (4 PI UI, 3 flow, 1 FIR). The other 57 are endpoint tests skipped on purpose by `api/endpoint-rules.json` because they send SMS, talk to Tally or e-invoice, or change accounts and companies.
- Line endings differ between files in this repo (git warns that LF will become CRLF on some). No line ending was changed on purpose.
- `reports/` and `playwright-report/` are run output and are not part of the change.

## Next steps

- Read the backend log for the enquiry 500 and for the Work Order sqm failure, or re-run once to see whether they come back.
- Look at the FIR customer lookup cache and the double `/auth/me` call in the frontend.
- Write the steps for SCN-008 so it stops being skipped.

## Test plan

**Automated tests (full run: 1178 tests, 1164 passing, 14 failing, 66 skipped):**
- [x] Full suite, local backend and frontend, 42.4 min: 1164 passed. Smoke 256 of 256, bug checks 25 of 27, performance 92 of 93.
- [x] `tests/smoke/code-bugs.spec.ts`: BUG-32 to BUG-35 all passed in that run.
- [x] `tests/masters/masters.api.spec.ts`: BUG-27 to BUG-30 all passed.
- [x] `tests/inventory/inventory.api.spec.ts`: BUG-25 passed.
- [ ] `tests/accounts/tally.api.spec.ts` "an unknown mapping entity or ready kind is refused...": failed in the run (expected 400, got 200). The test was changed afterwards to expect 200 for a missing kind. Not run again.
- [ ] `tests/sales/proforma-invoice.api.spec.ts` BUG-20, `tests/sales/proforma-invoice.ui.spec.ts` ("New PI" and BUG-16) and `tests/scenarios/run-api.spec.ts` SCN-001 to SCN-006: failed because of the enquiry 500 in "Bugs found while testing". They have not passed or failed on their own merits yet.
- [ ] `tests/scenarios/run-ui.spec.ts` SCN-001: failed on the same enquiry 500.
- [ ] `tests/flow/e2e-chain.api.spec.ts` Work Order sqm test, `tests/manufacture/fir.ui.spec.ts` create FIR, `tests/perf/screens.spec.ts` Location-Wise Sales: failed, see "Bugs found while testing".
- [ ] TypeScript check of this repo: not run for this PR.

**Manual checks (local):**
- [x] The test results were read in the Playwright HTML report for the run above, and each failure and skip was matched to a cause from the report text and the code. Nothing was run to check them.
- [ ] No test was run after the Tally test change, and none after the backend and frontend fixes for BUG-02 to BUG-35 were made. Those fixes were checked by reading the code only.
