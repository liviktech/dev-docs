# 2026-12-17 - polish-qty-label (backend)

## Summary

Polish could only be charged by area or by item count, because there was no polish count to pick. This PR adds Polish Qty as a quantity a rate charge can be counted from, typed on each size row, the same way Grinding Qty works. It also sends the grinding and polish counts to the work order and piece scan screens, so the QR label can print them. Type check and the two charge test files pass. A label showing "Grinding 1, Polishing 1" was seen from the running app.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/291_polish_qty.sql` (new) | Adds `polish_qty` to `sales.order_booking_size` (default 0, not negative) and allows `POLISH_QTY` on rate charges. |
| `src/modules/master/product/product.schema.ts`, `product.types.ts` | Accept `POLISH_QTY`. |
| `src/modules/order-booking/count-charges.ts` | Adds `POLISH_QTY`. A charge with "POLISH" in its code or name is matched to it. |
| `src/modules/order-booking/order-booking.repository.ts`, `.schema.ts`, `.service.ts`, `.types.ts` | Save, copy and return `polish_qty`, and use it when charges are worked out. |
| `src/modules/order-booking/charge-allocation.ts` | Shares a polish count charge across sizes by polish quantity. |
| `src/modules/final-invoice/piece-pricing.ts` | Reads `polish_qty` for piece pricing. |
| `src/modules/work-order/work-order.repository.ts`, `.service.ts`, `.types.ts` | Piece size now includes grinding and polish counts. |
| `src/modules/production-scan/production-scan.repository.ts`, `.service.ts`, `.types.ts` | Same two counts for the piece scan page. |
| `tests/final-invoice-piece-pricing.test.ts` | Test data only, adds `polishQty: 0`. |

## Why

The polishing work centre needs a per piece charge, and the floor needs to see the count on the label.

## How

**Charge amount**: polish quantity on the size row, times pieces, times the rate.

**Missing price**: if a Polish Qty is entered and the rate has no polish charge, the order asks for a price, as it already does for holes and grinding.

**Query parameters**: `polish_qty` was added at the end of the size insert and update parameters, so no existing placeholder number moved.

## Decisions made

**A real count, not only a dropdown option.** Adding the option to the screen alone would have been refused by the validation and the database, and nothing would have been charged.

**Polish still defaults to Per SQM.** Picking the Polish charge fills in Per SQM as before. The user switches to Per Unit to choose Polish Qty.

## Notes

- Run `npm run migrate` before using this. Without the `polish_qty` column, saving a size fails.
- If a rate charges polish per SQM and someone also types a Polish Qty, the quantity is not billed separately, because the rate already prices polish.
- Replace Order pieces take the grinding and polish counts from the original booking size.

## Test plan

**Automated tests (18 passing, 0 failing):**
- [x] `tests/order-booking-count-charges.test.ts`: passes. No new polish case was added.
- [x] `tests/final-invoice-piece-pricing.test.ts`: passes.
- [x] `tsc --noEmit -p .`: passes.
- [ ] The rest of the test suite: not run.

**Manual checks (local):**
- [x] A work order label showed the grinding and polish counts of its piece.
- [ ] The polish charge amount on an order, PI and final invoice - not checked.
- [ ] Copying a product on a booking keeps Polish Qty - not run.
