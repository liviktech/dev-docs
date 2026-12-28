# 2026-12-28 - login-and-invoice-calc-coverage (rubine-e2e-tests)

## Summary

The Login module of the Rubine app had only one test file, and it checked the sign-in greeting as the fixed text "Welcome back", which is now a time based greeting. The invoice calculation area also had gaps (mixed GST, delivery surcharge, product charges, advance and partial invoices, foreign currency, deferred advance, receipts spread over invoices). Several older tests were also failing because the app changed: products now need an HSN code and a tax profile, purchase orders are made from indents plus a supplier code, approved dispatches need a vehicle and driver from the masters, and so on. This PR adds full API and UI coverage for Login, adds the missing invoice calculation tests, updates the outdated tests to the current app, and brings the dashboard changes (flow stepper, coverage matrix, document filter) into this repo too.

**Fixing the app bugs found in Login is not included on purpose** - see "Bugs found while testing" below. Each bug has a test that stays in the suite and fails on purpose until the app is fixed. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `tests/auth/login-page.ui.spec.ts` (new) | UI tests for the login page: landing page per role, route guards, redirects, switched off user, Super Admin refused on the admin sign-in. Includes the `@bug` cases BUG-L1 (x3) and BUG-L2. |
| `tests/auth/auth-contract-security.api.spec.ts` (new) | API tests for the login and refresh contract and security. Includes BUG-L3 and BUG-L5. |
| `tests/auth/auth-sessions-cross-module.api.spec.ts` (new) | Session tests that cross modules: rights changes, role changes, switched off user, regenerated password, mobile number change, two sessions of one user. |
| `tests/auth/forgot-password-otp.spec.ts` (new) | Forgot password flow with the real OTP read from the notification messages (request, verify, wrong tries, resend cooldown, reset). |
| `tests/calc/login-rules.spec.ts` (new) | Login rules kept in the Calculations module: mobile number length (BUG-L4), resend countdown, session lifetimes. |
| `tests/calc/login-otp-rules.api.spec.ts` (new) | OTP rules kept in the Calculations module: 5 wrong tries lock, 6 digit codes. |
| `src/core/auth-helpers.ts` (new) | Helpers for the Login tests: raw API calls without the admin session, cookie and JWT readers, OTP channel switch (restored after the run), OTP reader. |
| `src/core/login-users.ts` (new) | Creates each Login test user once, saves it in `reports/.login-users.json`, and repairs it on later runs (rights, active flag, mobile, password). This removes the need to create new users on every run, which was using up the employee codes. |
| `src/core/login.ts` | Added `signInHeading` and `expectedGreeting` for the time based greeting. |
| `tests/auth/login.spec.ts` | Outdated "Welcome back" checks now use `signInHeading` (5 places). |
| `tests/invoice/calc-advance-partial.api.spec.ts` (new) | CALC-IADVV (advance fixed in rupees) and CALC-IPART3 (three partial invoices share discount and advance and add up to the PI). |
| `tests/invoice/calc-coverage-gaps.api.spec.ts` (new) | CALC-IFXB, IFXC (foreign currency booking, PI and export invoice), IDEF (deferred advance), IPP (one size of a mixed item), ITAX3 (three row PI at three tax profiles), IPAYN (one receipt over three invoices). |
| `tests/invoice/calc-delivery-surcharge.api.spec.ts` (new) | CALC-IDLV: Express surcharge picked at admin approval is added once to the final invoice with no GST. |
| `tests/invoice/calc-mixed-gst.api.spec.ts` (new) | CALC-IMIX: two products at different GST rates are taxed line by line. |
| `tests/invoice/calc-product-charges.api.spec.ts` (new) | CALC-ICHG: every product charge (hole, centre hole, big hole, cutout, logo, grinding, polish) is count x pieces x rate. |
| `src/core/flow.ts` | New `transport()` (one vehicle and driver master per run), new `flow.addItem()` (another product on a draft booking), `factoryApprovePi` takes an optional delivery type and surcharge, `produceAll` takes a stage count, dispatch approval uses the vehicle and driver codes. |
| `src/core/invoice-setup.ts` | `invoiceMasters` accepts extra charges, and the product is created with an HSN code and tax profile. |
| `src/core/admin-billing-flow.ts`, `src/core/production-flow.ts`, `src/core/calc-views.ts`, `tests/calc/audit-helpers.ts`, `tests/setup/2-seed.setup.ts` | Product creation now sends `hsnCode` and `taxProfileCode` (the app requires them). One line each. |
| `tests/admin-catalog/calc-catalog.api.spec.ts`, `tests/flow/batch5-inactive-masters.api.spec.ts`, `tests/flow/critical-7a.api.spec.ts`, `tests/flow/offcuts.api.spec.ts`, `tests/flow/purchase-to-production.api.spec.ts` | Same product change: `hsnCode` and `taxProfileCode` added. |
| `tests/accounts/notes.api.spec.ts`, `tests/flow/return-debit-note.api.spec.ts`, `tests/flow/stock-purchase-rules.api.spec.ts`, `tests/flow/step7-purchase-platform.api.spec.ts`, `tests/flow/races.api.spec.ts`, `tests/flow/purchase-to-production.api.spec.ts`, `tests/masters/final-forms-rules.ui.spec.ts` | Purchase order creation changed to `{ indentIds, supplierCode }` (the old body with `indentId` and `items` is no longer accepted). |
| `tests/flow/step7-purchase-platform.api.spec.ts` | Also approves held payments before checking what is paid, and the expected message now says "active supplier". |
| `tests/flow/races.api.spec.ts` | Also approves held payments before checking what is paid. |
| `tests/accounts/books.api.spec.ts`, `tests/flow/sales-to-books.api.spec.ts` | Tally connector now needs `allowPosting: true` before posting, so the tests set it. |
| `tests/accounts/calc-missing.api.spec.ts` | Debit note claims now send the amounts (each claim is its share of the total minus what was claimed before) and a `reasonKind`. |
| `tests/expenses/expenses.api.spec.ts` | Expected error code is now `EXPENSE_SUPPLIER_NO_GSTIN`, and the tax is read from the CGST, SGST and IGST fields. |
| `tests/manufacture/fir-rules.api.spec.ts` | Dispatch approval uses `transport()` (vehicle and driver codes). |
| `dashboard/server/calc-inputs.json` | New and re-ordered calculation inputs for the invoice, purchase, stock, expense, payment and credit note cases. |
| `dashboard/server/calc-flow.json` (new) | Where each calculation test sits in the business flow (stage, document, where the values are typed). |
| `dashboard/server/calc-coverage.json` (new) | Which money and GST figures of each document have a calculation test, and which do not. |
| `dashboard/server/cases.json` | Regenerated case list (a single line file, so the diff is one line). |
| `dashboard/server/index.mjs` | Reads `calc-flow.json`, adds `/api/coverage`, adds the document filter and flow ordering to `/api/cases`, sends flow info with `/api/calc-inputs`. |
| `dashboard/src/App.tsx`, `dashboard/src/SuitePage.tsx`, `dashboard/src/components/CaseTable.tsx`, `dashboard/src/components/CalcInputs.tsx` | Document filter, flow chip on each case row, flow stepper in the calculation panel, coverage matrix on the invoice page. |
| `dashboard/src/components/CoverageMatrix.tsx`, `dashboard/src/components/FlowStepper.tsx`, `dashboard/src/lib/flow.ts` (new) | The coverage table, the flow chip and stepper, and the flow data loader. |

## Why

Login had to be covered end to end (API and UI) as the first module of the module by module coverage work, with the calculation rules also kept in the Calculations module. The invoice area had calculation gaps that only the real booking, PI and final invoice flow can check. The app moved on in several places (products, purchase orders, dispatch, payments, Tally posting, expenses), so older tests had to be updated or they would fail for reasons that are not app bugs. The dashboard work gives the calculation tests a business flow view and a coverage view.

## How

**Login users are created once**: `fixedUser` creates a user the first time, saves it in `reports/.login-users.json` and repairs it on every later run if something changed it. A lock folder keeps parallel workers from creating the same user twice. If the database is cleared, delete that file.

**Real OTP, with the channel put back**: the forgot password tests switch the OTP channel on for the run, read the code from the notification messages, and switch it off again at the end (reference counted, so parallel files do not turn it off early). Messages older than the start of the test are ignored.

**Intended failures**: a test that hits an app bug is kept as `@bug` and fails on purpose. They are not skipped and not weakened.

**Calculation tests in two places**: the Login rules sit in `tests/calc` as well as in the Login files. The invoice tests build the real chain (booking, PI, factory approval, production, final invoice) and compare every figure to a hand calculation.

**Same shape as before for the older tests**: only request bodies, expected messages and master data changed. The checks themselves were not made weaker.

## Decisions made

**Login users are fixed and saved, not created and deleted each run.** Creating a user each run used up the employee codes (they reached EMP-999 and user creation started failing). The fixed users are repaired on each run instead. The test employees of the earlier runs had their codes renamed to `TEST-nnnnn` by the user, outside this repo.

**Real OTP instead of a stubbed one.** The OTP is read from the real notification messages, so the full path is tested. The cost is that the OTP channel must be switched on during the run and a 60 second cooldown has to be waited out.

**Bugs are documented, not fixed.** Each bug has a short document in `D:\Livik-projects\Internal-docs\Toughened-glass\login\` and a test that fails on purpose.

## Bugs found while testing (already there before, not fixed here)

**1. A signed in user still sees the login form (BUG-L1).** Opening `/login` or `/admin-login` while signed in shows the form. `/login?redirect=/party` is not followed, and a signed in Super Admin on `/admin-login` is not sent to the console. 3 tests. Document: `login/01-signed-in-user-sees-login-form.md`.

**2. Log out on the "No modules assigned" page does nothing (BUG-L2).** The user stays on `/no-access`. Document: `login/02-logout-on-no-access-page-does-nothing.md`.

**3. No rate limit on login (BUG-L3).** Login responses carry no rate limit headers, so passwords can be tried without limit. Document: `login/03-no-rate-limit-on-login.md`.

**4. Login accepts numbers longer than 15 digits (BUG-L4).** The last 10 digits are used, so a longer number signs in as a different valid one. Document: `login/04-login-accepts-numbers-longer-than-15-digits.md`.

**5. Logout does not end the session on the server (BUG-L5).** The old access and refresh tokens still work after logout. Document: `login/05-logout-does-not-end-the-session-on-the-server.md`.

## Notes

- Run the Rubine frontend on port 5174 (`npx vite --port 5174 --strictPort`). Port 5173 is the Eyegen app, and `LOCAL_UI_URL` in `.env` still says 5173, so each run needs `LOCAL_UI_URL=http://localhost:5174`.
- The "session lifetimes" test is skipped when the backend `.env` cannot be found. `BACKEND_DIR` defaults to `../rubine-toughened-glass-backend`, which is the wrong folder on this machine. With `BACKEND_DIR` set to the real backend folder, both session lifetime tests passed.
- The OTP channel for `forgot_password_otp` was checked through the API after the run and is back to off.
- The files below had a type error before this PR and were not touched: `tests/admin-settings/company-bank-accounts`, `tests/manufacture/fir-rules` (a different spot than the dispatch line changed here), `tests/sales/calc-missing`, `tests/security/webhooks-superadmin`. The Login files have no type errors.
- The dashboard files are the same change as in the Eyegen repo (`PR-eyegen-e2e-tests.md`), only with different inputs and flow data.

## Next steps

- Fix the five Login bugs in the app. Their tests turn green with no test change.
- Add `BACKEND_DIR` to the test project's `.env` and correct `LOCAL_UI_URL` to 5174, so the skip and the port override go away.
- Cover what Login could not: OTP and reset token expiry (needs control of the server clock) and the OTP channel off case.

## Test plan

**Automated tests (Login: 104 passing, 7 failing on purpose, 1 skipped; the rest not re-run):**
- [x] `tests/auth/auth-contract-security.api.spec.ts`: passes except BUG-L3 and BUG-L5, which fail on purpose.
- [x] `tests/auth/auth-sessions-cross-module.api.spec.ts`: all passing.
- [x] `tests/auth/forgot-password-otp.spec.ts`: all passing.
- [x] `tests/auth/login-page.ui.spec.ts`: passes except BUG-L1 (x3) and BUG-L2, which fail on purpose.
- [x] `tests/calc/login-rules.spec.ts`: passes except BUG-L4, which fails on purpose. "Session lifetimes" skipped by default, passes (2 passed) with `BACKEND_DIR` set.
- [x] `tests/calc/login-otp-rules.api.spec.ts`: all passing.
- [ ] `tests/auth/login.spec.ts`: "Welcome back" checks changed to `signInHeading`, not re-run on its own after the change.
- [ ] `tests/invoice/calc-advance-partial.api.spec.ts`, `calc-coverage-gaps.api.spec.ts`, `calc-delivery-surcharge.api.spec.ts`, `calc-mixed-gst.api.spec.ts`, `calc-product-charges.api.spec.ts`: new, not run while writing this document.
- [ ] The updated older tests (HSN and tax profile, purchase order body, dispatch transport, payment approval, Tally posting, expenses, debit note claims): not run while writing this document.
- [x] `npx tsc --noEmit`: no errors in the Login files. Errors in the four older files listed in Notes remain.

**Manual checks (local):**
- [x] Ran the six Login files in one run against the local backend (5100) and the Rubine frontend (5174): 104 passed, 7 failed on purpose, 1 skipped.
- [x] Re-ran "session lifetimes" with `BACKEND_DIR` set: 2 passed.
- [x] Read the OTP channel setting through the API after the run: off.
- [ ] The dashboard changes were not opened in a browser while writing this document.
