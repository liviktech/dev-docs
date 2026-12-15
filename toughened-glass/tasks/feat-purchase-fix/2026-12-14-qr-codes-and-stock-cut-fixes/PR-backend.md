# 2026-12-14 - qr-codes-and-stock-cuts (backend)

## Summary

The stock figures of a lot could go wrong around work order cuts and purchase returns. Only the larger leftover strip of a cut was kept, so usable glass was counted as used. A Cutting entry could also add back glass already given to the next piece, and a purchase return treated already used sheets as still reserved. This PR fixes those three, adds an API that shows which stock an approval will use before it is approved, and changes the user messages from "barcode" to "QR code".

## What changed

| File | Change |
|---|---|
| `src/modules/inventory/cutoff-engine.ts` | A cut now returns both leftover strips. Only the piece itself leaves stock. |
| `src/modules/work-order/work-order-inventory.service.ts` | Saves both strips at approval. Cancel removes both and puts the sheet back. Cutting no longer adds back glass that another piece already has. A preview mode that does not use up offcut numbers. |
| `src/modules/work-order/work-order-stock.service.ts` | New `previewStockUse`: runs the real stock issue, reads what it took, then rolls everything back. |
| `src/modules/work-order/work-order.controller.ts` | Handler for the preview. |
| `src/modules/work-order/work-order.routes.ts` | `POST /work-orders/:id/stock-preview`, same right as Work Order approve. |
| `src/modules/inventory-purchase-return/purchase-return.repository.ts` | Picked sheets count as reserved only while their work order has not taken the stock yet and is not cancelled. |
| `src/modules/report/inventory/inventory-report.repository.ts` | Batch Consumption counts the second strip as offcut, not waste. |
| `src/shared/constants/success-messages.ts` | Preview message. "Barcode" wording changed to "QR code". |
| `src/shared/constants/error-messages.ts` | "Barcode" wording changed to "QR code". |
| `src/modules/production-scan/production-scan.schema.ts` | Same wording in the validation messages. |
| `tests/inventory-cutoff.test.ts` | Updated for two strips, with new cases. |

## Why

The stock page has to show what is really left on the floor. A 1000 x 1100 piece cut from a 4200 x 5400 sheet showed 4.2 m² used, because the 3100 x 1000 strip was dropped. It now shows 1.1 m² used. The approve screen also did not show when the system took other or extra sheets than the ones picked. The wording change goes with the move from barcode labels to QR labels (see the frontend PR).

## How

**Two strips, no migration**: the movement still stores the larger strip. The second one is worked out from the source size, the area issued and the stored strip, so records made before this change behave as before.

**Cancel**: if another order has already used one of the strips, only the piece itself is returned, as a new offcut.

**Customer glass**: the second strip is shown on the customer lot once Cutting is recorded, together with the larger one.

**Preview runs the real code**: it uses the same issue logic inside a transaction that is always rolled back, so it cannot differ from what approval does.

**Names kept**: the `barcode_value` column, the `/by-barcode` API and the right names are not renamed.

## Decisions made

**Automatic pick stays, but is shown.** The system can still add sheets when the picked ones are not enough. Blocking approval was not chosen. The user sees the extra stock before approving.

**No minimum strip size.** Every leftover strip is kept as an offcut, however thin, because no limit has been defined.

**Old records are not rewritten.** The new rules apply to approvals from now on.

## Notes

- No migration and no new environment setting. Restart the backend to pick up the change.
- `npm test` only runs tests under `src/`. Run the cut tests with `node --import tsx --test tests/inventory-cutoff.test.ts`.

## Test plan

**Automated tests (all passing, 120 in `npm test` and 15 cut tests):**
- [x] `npm test`: 120 passed.
- [x] `tests/inventory-cutoff.test.ts`: 15 passed, including "4200x5400 sheet, 1000x1100 piece: the 3100x1000 strip is kept too" and "a later piece is cut from the smaller strip". Its 19 database cases are still marked todo.
- [x] `tsc --noEmit`: passed.

**Manual checks (local):**
- [x] Checked in the browser: stock use on approval, offcuts after a cut, and the QR code messages.
- [x] On a scratch local database: approve, cut and cancel for company and customer glass. The lot balance matched sheets plus offcuts at every step.
- [x] On a scratch local database: the preview saved nothing and matched the real issue.
