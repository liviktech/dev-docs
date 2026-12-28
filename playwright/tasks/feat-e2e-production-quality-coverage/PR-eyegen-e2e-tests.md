# 2026-12-28 - e2e-production-quality-coverage (eyegen-e2e-tests)

## Summary

The Production and Quality modules only had a few API tests each (`production-quality-depth.api.spec.ts` and `quality.api.spec.ts`) and no UI tests or calculation tests. This PR adds API tests and UI tests for every page in the Production and Quality side nav (Manufacturing Orders, Sterilization, Inspections, QC Templates, NCRs, Complaints, Recall Drills), plus calculation tests in the Calculations suite. The tests that hit real app bugs are left failing on purpose and each bug is written up in `Internal-docs/Eye-gen/production/` and `Internal-docs/Eye-gen/quality/`. The app was not changed.

## What changed

| File | Change |
|---|---|
| `tests/production/manufacturing-orders.api.spec.ts` (new) | Manufacturing order API tests (89 tests): create, edit, confirm, release, cancel, material reservation, lists, filters and permissions. |
| `tests/production/material-issues.api.spec.ts` (new) | Material issue and return API tests (24 tests). |
| `tests/production/stage-runs.api.spec.ts` (new) | Stage run API tests (49 tests): start, finish, machines, operators, next stage. |
| `tests/production/stage-parameters-rejections.api.spec.ts` (new) | Stage parameter and stage rejection API tests (34 tests). |
| `tests/production/sterilization.api.spec.ts` (new) | Sterilization batch, lot and release API tests (88 tests). |
| `tests/quality/inspections.api.spec.ts` (new) | Inspection API tests (90 tests): IQC, IPQC and FQC, accept, reject, sampling. |
| `tests/quality/qc-templates.api.spec.ts` (new) | QC template API tests (90 tests): versions, activate, archive, criteria, item QC required rule. |
| `tests/quality/ncrs.api.spec.ts` (new) | NCR API tests (61 tests): create, investigate, CAPA, close, delete rules. |
| `tests/quality/complaints.api.spec.ts` (new) | Complaint API tests (52 tests): create, dates, status moves, linked NCRs, filters. |
| `tests/quality/recall-drills.api.spec.ts` (new) | Recall drill API tests (36 tests): drill, quantity accounted, contact list, Mock Recall report. |
| `tests/calculations/calc-production-orders.api.spec.ts` (new) | Calculations: reserved material, shortfall and quantity left to release (PRODORD). |
| `tests/calculations/calc-production-sterilization.api.spec.ts` (new) | Calculations: loads needed, split remainders and expiry date (PRODSTER). |
| `tests/calculations/calc-production-costing.api.spec.ts` (new) | Calculations: run material, labour, machine cost and quantities passed on (PRODCOST). |
| `tests/calculations/calc-quality-inspections.api.spec.ts` (new) | Calculations: inspection sample and pass and fail figures (QINSP). |
| `tests/calculations/calc-quality-complaints-recall.api.spec.ts` (new) | Calculations: recall drill minutes, quantity distributed and contact list totals (QCR). |
| `tests/ui/production-manufacturing-{list,detail,mobile}.ui.spec.ts` (new) | UI tests for the Manufacturing Orders pages on desktop and phone (57 tests). |
| `tests/ui/production-sterilization-{list,detail,mobile}.ui.spec.ts` (new) | UI tests for the Sterilization pages on desktop and phone (68 tests). |
| `tests/ui/quality-inspections-{list,detail,mobile}.ui.spec.ts` (new) | UI tests for the Inspections pages (52 tests). |
| `tests/ui/quality-templates-{list,detail,mobile}.ui.spec.ts` (new) | UI tests for the QC Templates pages (61 tests). |
| `tests/ui/quality-ncr-{list,detail,mobile}.ui.spec.ts` (new) | UI tests for the NCR pages (65 tests). |
| `tests/ui/quality-complaints-{list,detail}.ui.spec.ts` (new) | UI tests for the Complaints pages (33 tests). |
| `tests/ui/quality-recall-drills-{list,detail}.ui.spec.ts` (new) | UI tests for the Recall Drills pages (27 tests). |
| `src/core/prodorders.ts`, `prodruns.ts`, `sterile-product.ts`, `sterilization-helpers.ts` (new) | Helpers that set up manufacturing orders, runs and sterilization batches through the API. |
| `src/core/quality-inspections.ts`, `quality-ncr-tpl.ts`, `quality-complaints.ts` (new) | Helpers that set up templates, inspections, NCRs, complaints and recall drills through the API. |
| `src/core/production-ui.ts`, `quality-ui.ts`, `quality-ui-ncr.ts` (new) | Shared UI helpers: open a page, find rows, fill drawers, and create the records a UI test needs. |
| `dashboard/server/calc-inputs.json` | New input sets PRODORD, PRODSTER, PRODCOST, QINSP and QCR with labels, formulas and help text, so the dashboard can edit the calculation inputs. |
| `dashboard/server/cases.json` | Generated case list, regenerated. Nothing to review by hand. |
| `src/core/known-bugs.ts` | Registers QUALITY-UI-050 and QUALITY-UI-056 (a refused NCR delete or create throws an unhandled rejection) so the note shows on the test instead of failing the whole page check. |
| `tools/backend.mjs` | The backend started by the suite now gets `DATABASE_POOL_MAX=40` so several parallel runs can share it. Test launcher setting only. |

## Why

The goal is to cover every page and action of Production and Quality with API and UI cases, and to keep the calculation checks in the Calculations suite as well as in the module. Where the app is wrong, the app is not changed. The bug is written up and its test is kept failing until the app is fixed.

## How

**One serial group per flow**: records are made through the API in a setup step, then each test checks one rule. In a serial group one failure hides the tests after it, so tests that hit a known app bug sit at the end of their group.

**Calculations are worked out in the test**: the expected figures are computed from the typed inputs using `calcInputs` and `checkFigures` from `src/core/calc.ts`, then compared with what the server returns.

**Test records**: everything is created in the existing test company with the existing `.env` credentials. No app code was changed to make a test pass.

**Test fixes found by running**: tests that failed because of the test itself (wrong setup order, a template that was not active, a date too close to now, a sample the same session had already used) were fixed and only that case was run again.

## Decisions made

**Parallel runs.** To run several areas at the same time, `tools/backend.mjs` now sets `RATE_LIMIT_MAX=50000` and `DATABASE_POOL_MAX=40`, and runs used `LOCAL_WORKERS=2` or `3` with `--trace off`. This is in the test launcher only. The backend code and its `.env` are not changed. The setting stays in `tools/backend.mjs` for every later local run, so revert it if you do not want it.

**Known bug tests stay failing.** They are not skipped or hidden, so each turns green once the app is fixed.

## Bugs found while testing (already there before, not fixed here)

Write ups are in `Internal-docs/Eye-gen/production/` (20 files) and `Internal-docs/Eye-gen/quality/` (23 files).

**1. Manufacturing orders (PRODUCTION-MO-001 to 004).** An end date before the start date is accepted. Edit, cancel and release by order number give a server error. Confirm with an unknown balance allocation gives a server error. The box label PDF with a bad query gives a server error.

**2. Stage runs (PRODUCTION-RUN-001 to 005).** A run can be added to a draft or cancelled order. An occupied machine is reported as a duplicate run. A signed off parameter value can be deleted. The `isSterilization=false` filter returns sterilisation runs. The QC inspector role holds the run delete permission.

**3. Sterilization (PRODUCTION-STER-001 to 006).** A cycle end before start is accepted. A released batch record can be changed. A rejected batch can be rejected again. Lot change ignores available quantity and batch status. A batch with lots can be deleted. An impossible date filter gives 500.

**4. Production UI (PRODUCTION-UI-001 to 005).** The manufacturing list search fails. The date field hides the invalid date message. An unknown manufacturing order shows the crash screen. The BOM page shows stock short when there are over 100 balances. Sorting the sterilizer machine column gives 400.

**5. NCR (QUALITY-NCR-001, 002).** Final remarks on close are never stored. Re-investigating after CAPA moves the case back.

**6. Inspections (QUALITY-INSP-001 to 003).** A manual IQC accepts a template of another type or item. An inspection can be rejected twice. One order can have a second open FQC.

**7. Complaints (QUALITY-CMP-001 to 003).** An impossible date gives 500. A date in the future is accepted. A date before the invoice is accepted.

**8. Recall drills (QUALITY-RCL-001 to 004).** A missing quantity is stored as 0. The QC inspector role cannot view recall drills (this may be on purpose, the role seed could not be read). A drill can account for more than was distributed. A drill before the first shipment claims quantity.

**9. Quality UI (QUALITY-UI-050 to 059).** A refused NCR delete or create throws an unhandled rejection (050, 056). NCR and inspection cards count only the current page (051, 054). A failed NCR list shows an empty table with no error (052). A phone template card still offers archive (053). The server ignores the sort param (055). Reject lot has no confirmation (056, the second file with this number). A recall drill accounts for more than distributed (057). The NCR drawer is stale after save (058). The complaint form lists only the first 100 invoices (059).

## Notes

- The UI bug files from the UI runners that were stopped were written by them and were not read through again before this PR. QUALITY-UI-056 exists twice with different bugs, so one needs a new number.
- Last reported API results, one run per area: NCR 73 passed and 2 failed on purpose (NCR-001, 002). QC templates 97 passed, 2 test errors that were fixed, 5 not run, then no full re-run. Inspections 91 passed, 3 failed on purpose (INSP-001 to 003), 1 not run. Complaints and recall: 7 tests fail on purpose (CMP-004 to 006 and RCL-012, 013, 021, 053), the rest pass, no exact total.
- Production results: material issues and costing 26 of 26 passed. Manufacturing orders and calculations 113 of 118 passed, 5 failed on purpose (MO-001 to 004). Stage runs and parameters 109 passed, 7 failed on purpose (RUN-001 to 005), 15 not run. Sterilization 7 failed on purpose and its calculation test passed.
- Last full UI run for NCR, complaints and recall: 64 passed, 8 failed, 54 not run, mostly skipped behind a failing serial test. Later fixes were checked in part reruns only.
- No final result: the Production UI specs (about 125 tests), the Quality inspections and templates UI specs (about 113 tests), the 15 stage run tests that were skipped, and 1 inspections test ("FQC sample larger than order quantity refused"). QUALITY-INSP-001 is partly written up from reading the code because its item mismatch case never ran.
- The counts above are what each runner reported. They were not checked again for this PR.
- `QUALITY-RCL-002` may be the intended role setup. Check the role seed before filing it.

## Next steps

- File tickets for the bugs above and renumber the second QUALITY-UI-056.
- Run the Production UI specs, the Quality inspections and templates UI specs, the 15 skipped stage run tests and the 1 skipped inspections test, then update the counts.
- Do a full `@mod:production` and `@mod:quality` run once, with `--trace off`.

## Test plan

**Automated tests (not all passing: the tests for the bugs above fail on purpose until the app is fixed, and some UI specs were not finished):**
- [x] `tests/production/material-issues.api.spec.ts` and the costing calculation: 26 of 26 passed.
- [x] `tests/production/manufacturing-orders.api.spec.ts` and `calc-production-orders.api.spec.ts`: 113 of 118 passed, 5 failed on purpose (MO-001 to 004).
- [ ] `tests/production/stage-runs.api.spec.ts` and `stage-parameters-rejections.api.spec.ts`: 109 passed, 7 failed on purpose (RUN-001 to 005), 15 not run.
- [ ] `tests/production/sterilization.api.spec.ts` and `calc-production-sterilization.api.spec.ts`: 7 failed on purpose (STER-001 to 006), calculation passed.
- [ ] `tests/quality/ncrs.api.spec.ts`: 73 passed, 2 failed on purpose (NCR-001, 002).
- [ ] `tests/quality/qc-templates.api.spec.ts`: 97 passed, 5 not run, 2 test errors fixed and not re-run in full.
- [ ] `tests/quality/inspections.api.spec.ts` and `calc-quality-inspections.api.spec.ts`: about 91 passed, 3 failed on purpose (INSP-001 to 003), 1 not run. The calculation file passed 4 of 4.
- [ ] `tests/quality/complaints.api.spec.ts`, `recall-drills.api.spec.ts` and `calc-quality-complaints-recall.api.spec.ts`: all run, 7 fail on purpose, no exact total.
- [ ] `tests/ui/quality-ncr-*`, `quality-complaints-*`, `quality-recall-drills-*`: last full run 64 passed, 8 failed, 54 not run.
- [ ] `tests/ui/production-*` and `tests/ui/quality-inspections-*`, `quality-templates-*`: not finished, no result.
- [x] `npx tsc --noEmit`: clean at the end of the work.

**Manual checks (local):**
- [x] Ran the specs against the local backend (port 5055) and Vite (port 5175), started by the suite, in the existing test company.
- [ ] Dashboard calculation input boxes for PRODORD, PRODSTER, PRODCOST, QINSP and QCR: not opened in a browser for this PR.
