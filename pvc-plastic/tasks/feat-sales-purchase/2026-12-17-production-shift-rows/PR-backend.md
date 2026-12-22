# 2026-12-17 - production-shift-rows (backend)

**Companion PR**: `pvc-plastic-frontend` - `<frontend PR link>` (new shift row screens and a simpler approve dialog). Merge this PR first. If the frontend goes first, its new screens call routes that do not exist yet.

## Summary
Before this, a work order could only be finished once, with a single batch, shift and piece count, and nothing could reach QC until then. This PR adds a table and routes to save production per shift, lets a row go to QC while the order is still in progress, and returns progress details in the work order list. Only a read of the diff was done, and nothing has been run or tested live yet (see Test plan).

**Making `picks` and `shift` optional on the approve endpoint is not included on purpose** - see "Decisions made" below. The frontend approve dialog no longer sends them, so approve will be rejected until this is done.

## What changed

### pvc-plastic-backend
| File | Change |
|---|---|
| `src/database/migrations/027_work_order_production.sql` (new) | New `production.work_order_production` table, one row per shift or batch, with quantities, QC status and inspection details. |
| `src/modules/production/production.routes.ts` | New routes to add, edit, delete a production row and send it to QC. `finish` no longer reads a body. |
| `src/modules/production/production.validation.ts` | Replaced `finishWorkOrderSchema` with `productionRowSchema` and added `productionParamSchema`. |
| `src/modules/production/work-order.service.ts` | Added the production row functions. The list and detail now return produced quantity, shift count, shifts and batch numbers. `finishWorkOrder` now totals the saved rows. |
| `src/modules/production/production.service.ts` | QC list now has two sources (shift rows and the older per item flow). QC for a shift row posts stock to the finished goods and rejected stores. |

## Why
Production runs over several shifts, so one finish form with a single batch and shift did not match how work is recorded. Quantity also could not move to QC until the whole order was finished.

## How
**Shift rows**: Each row stores date, shift, batch, optional master, add on and colour quantities, produced quantity and wastage. The total produced can never go above the work order quantity.

**QC per row**: For a work order with one product, a row can be sent to QC while the order stays in progress. Orders with several products keep the old flow, where every item is inspected after finishing. Finishing needs produced to equal the ordered quantity, and sends any unsent rows to QC.

## Decisions made
**Approve endpoint left as is.** `approveWorkOrderSchema` still requires `picks` and `shift`. Changing it needs a decision on whether raw material stock should still be deducted at approval, so I did not touch it here.

**Rows sent to QC are locked.** Edit and delete return a conflict once a row has been sent to QC, because stock is posted from it.

## Bugs found while testing (already there before, not fixed here)
None found yet, as live testing has not been done.

## Notes
- Run migration 027 before using the new routes.
- `finish` no longer accepts the old body (piece count, wastage, batch, shift, date). Any other caller of it will break.

## Next steps
- Update the approve endpoint to match the simplified frontend dialog.

## Test plan
**Automated tests (none added):**
- [ ] Backend type check and tests: not run

**Manual checks (local):**
- [ ] Run migration 027 on a local database - not tested
- [ ] Add, edit and delete a production row, and check the quantity cap - not tested
- [ ] Send a row to QC, complete QC, and check stock lands in the finished goods and rejected stores - not tested
- [ ] Finish a single product order and a multi product order - not tested
