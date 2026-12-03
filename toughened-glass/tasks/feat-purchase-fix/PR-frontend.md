# 2026-12-01 - ui-fixes-purchase-autofill-and-ewb-alignment (frontend)

## Summary
This PR implements today's frontend fixes across Production Scan, Production Plan, Order Booking, Items, Purchases, Parties, and e-Way Bill preview. It disables the Reject piece button once all stages are complete, displays washing stage remarks and Production Plan shifts, removes the `FINISHED_GOOD` / `RAW_MATERIAL` separation in Items and Purchases, switches purchase autofill to use previous purchases only, fixes JSX and duplicate-key errors in `party-dialog.tsx`, and aligns the Goods Details table in the e-Way Bill slip.

## What changed

| File | Change |
|---|---|
| `src/features/production-scan/scan-detail-page.tsx` | Disables the Reject piece button when `!currentStage` (all stages completed) with a tooltip. |
| `src/features/pwa/work-orders/mobile-piece-detail.tsx` | Disables the mobile Reject piece button when `!currentStage`. |
| `src/features/production-scan/types.ts` | Adds `{ kind: 'WASHING'; remark?: string }` to `StageDetail`. |
| `src/features/production-scan/components/stage-work-panel.tsx` | Adds `WASHING` case to `stageView` to show the stage remark. |
| `src/features/production-scan/stage-utils.ts` | Adds `WASHING` case to `describeStage` for the execution log. |
| `src/features/pwa/work-orders/stage-format.ts` | Adds `WASHING` case to `stageSpecs` for mobile piece detail. |
| `src/features/production-plan/api.ts` | Adds optional `shiftNames` to `ProductionPlanListItem` and `shift_names` to `PlanApproveRequest`. |
| `src/features/production-plan/plan-approve-requests-dialog.tsx` | Displays Shift on both `RequestCard` and `NewPlanCard` in the Approve Requests modal. |
| `src/features/order-booking/header-detail-tab.tsx` | Renames the kebab menu action from `Manager Approve` to `Approve`. |
| `src/features/items/items-page.tsx` | Removes the hardcoded `itemType: 'FINISHED_GOOD'` filter so all items are listed. |
| `src/features/pwa/master/heavy-adapters.tsx` | Removes `itemType: 'FINISHED_GOOD'` from the mobile items query and always displays HSN and GST rate. |
| `src/features/inventory/purchase-api.ts` | Adds `taxProfileCode` and `taxPercent` to `fetchPreviousPurchaseLine` return type. |
| `src/features/inventory/use-previous-purchase-fill.ts` | Removes `itemValues` fallback and adds `taxType`, `taxProfileCode`, and `taxPercent` autofill from previous purchases. |
| `src/features/inventory/components/purchase-dialog.tsx` | Removes `RAW_MATERIAL` and `isPurchase` item filters and stops prefilling `hsnCode` from `master.item`. |
| `src/features/pwa/inventory/mobile-purchase-form.tsx` | Removes `RAW_MATERIAL` and `isPurchase` item filters and stops prefilling `hsnCode` from `master.item`. |
| `src/features/parties/party-dialog.tsx` | Removes unclosed duplicate `<td>`, duplicate address table `<th>` columns, duplicate `DeleteRowButton`, and duplicate `latitude` / `longitude` keys. |
| `src/features/e-way-bill/components/ewaybill-slip.tsx` | Matches `<th>` and `<td>` column alignments, adds explicit column widths, and restores internal vertical cell borders in the Goods Details table. |

## Why
Users needed completed work order pieces locked against accidental rejection, washing remarks visible to shop-floor operators, shifts visible in Production Plan Approve Requests, and a simpler `Approve` label in Order Booking. Removing `FINISHED_GOOD` / `RAW_MATERIAL` filtering aligned the Items page with GST resolution, while restricting purchase autofill to previous purchases ensures HSN, supplier product code, and tax profile or tax amount reflect prior vendor bills. The `party-dialog.tsx` and `ewaybill-slip.tsx` edits resolved Vite parse errors and misaligned Goods Details table cells.

## How
**Reject piece guard**: Uses `!currentStage` (from `currentStageOf(wo)`) to disable Reject piece on both desktop and mobile once every routing stage is `COMPLETED`.

**Washing stage remarks**: Handles `kind === 'WASHING'` across `stageView`, `describeStage`, and `stageSpecs` so saved washing remarks display identically to other stages.

**Previous-purchase-only autofill**: `usePreviousPurchaseFill` switches `taxType` between `PERCENT` and `AMOUNT` based on whether the matched previous purchase used a tax profile (`taxProfileCode` / `taxPercent`) or a fixed `taxAmount`, and `purchase-dialog.tsx` / `mobile-purchase-form.tsx` no longer copy `hsnCode` from `master.item`.

**e-Way Bill Goods Details CSS**: Adds `.r` and `.c` alignment classes to both `th` and `td`, sets column widths on `thead`, and scopes `border-left: 0` / `border-right: 0` to `:first-child` and `:last-child`.

## Bugs found while testing (already there before, not fixed here)
**1. Unused `SUCCESS` import in `new-pi-page.tsx`.** `tsc -b` reported `src/features/pi-status/new-pi/new-pi-page.tsx(20,1): error TS6133: 'SUCCESS' is declared but its value is never read`. Left untouched as it is unrelated to these changes.

## Test plan
**Automated tests:**
- [x] TypeScript check (`tsc -b rubine-toughened-glass-frontend`): 0 errors in all modified files (only the pre-existing unused `SUCCESS` import in `new-pi-page.tsx`).
- [ ] `npm run build` (`vite build && tsc -b`): `vite build` passed before the `party-dialog.tsx` and `ewaybill-slip.tsx` edits; after `party-dialog.tsx`, `vite build` failed on a missing local `lightningcss.win32-x64-msvc.node` native binary in the sandbox environment.

**Manual checks (local):**
- [ ] Verify e-Way Bill slip Goods Details alignment, Record Payment on Final Invoice, and Purchase previous-line autofill in the browser (not run directly after the final edits).
