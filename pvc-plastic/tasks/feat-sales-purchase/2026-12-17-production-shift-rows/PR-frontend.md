# 2026-12-17 - production-shift-rows (frontend)

**Companion PR**: `pvc-plastic-backend` - `<backend PR link>` (adds the production row routes and migration 027). Merge the backend first, because the new screens call routes that do not exist without it.

## Summary
Before this, a work order was finished in one go with a single piece count, wastage, batch number and shift, and approving it forced the user to pick raw material stock and a shift. This PR lets production be saved shift by shift, shows progress and shift details in the work order list, and makes the approve dialog just approve the work order. Only type checking was run, and nothing has been tested live yet (see Test plan).

**Removing the stock and shift fields from the backend approve endpoint is not included on purpose** - see "Decisions made" below. This was a choice for this PR, but it means approve will fail against the current backend until that is done.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/features/production/components/ApproveWorkOrderModal.tsx` | Removed the stock selection and the shift dropdown. The dialog now shows the work order details, the items, an optional remarks box and an Approve button. It no longer loads stock options. |
| `src/features/production/api.ts` | `approveWorkOrder` now sends only `{ remarks? }`. `finishWorkOrder` takes no body. Added `addProduction`, `updateProduction`, `deleteProduction` and `sendProductionToQc`. |
| `src/features/production/types.ts` | Added `QcStatus`, `WorkOrderProduction`, `ProductionPayload`. Added progress fields on `WorkOrder`, `productions` on `WorkOrderDetail` and `batchNumber` on `QcRow`. |
| `src/features/production/components/FinishWorkOrderModal.tsx` | Reworked to record production per shift and batch, send a row to QC, and finish the order. |
| `src/features/production/components/WorkOrderTab.tsx` | New columns for date, shift, batch and a progress bar on In progress and Completed. First and last columns are pinned. The list reloads when the finish dialog closes. |
| `src/components/ui/Modal.tsx` | Added a `6xl` width. |

## Why
Production runs over several shifts, so one finish form with a single batch and shift did not match how work is recorded. The approve dialog also asked for stock and shift, which is not needed just to approve.

## How
**Shift rows**: The finish dialog lets the user add, edit and delete a row per shift and batch, and send a row to QC. The list shows progress as produced quantity over ordered quantity.

**Approve dialog**: Now only approves, with optional remarks.

## Decisions made
**Approve dialog sends only remarks.** The frontend no longer sends `picks` or `shift`. The backend still requires both, so approve will be rejected until the backend is changed. I left the backend alone because that change was not asked for.

## Bugs found while testing (already there before, not fixed here)
None found yet, as live testing has not been done.

## Notes
- Needs the backend PR and migration 027 to be live.
- Approve will not work against the current backend (see Decisions made).

## Next steps
- Remove `getStockOptions` and `SelectStockModal` if nothing else uses them.

## Test plan
**Automated tests (none added):**
- [x] `tsc --noEmit`: passes
- [ ] Lint: not run, no ESLint config found in the repo

**Manual checks (local):**
- [ ] Approve a pending work order from the dialog - not tested, and expected to fail until the backend approve schema is updated
- [ ] Add, edit and delete a shift row, then send it to QC - not tested
- [ ] Finish a work order with produced equal to ordered quantity - not tested
- [ ] Work order list progress bar and pinned columns on laptop, tablet and mobile - not tested
