# 2026-12-16 - stock-matching-and-cutting-offcut (backend)

## Summary

Orders on Without Material (the customer's glass) showed a false Low Stock warning, and their offcuts behaved differently from our own stock. Cutting also took the chargeable SQM into account, so real glass could drop out of stock because of a billing figure.

This PR makes customer glass match and keep offcuts the same way as our own stock, uses actual SQM at Cutting, and keeps the Offcut ID when the planned offcut is saved unchanged. With Material behaviour had to keep working. It is covered by the type check and existing tests, not by a live run.

**Stock for items with no width and height is not changed on purpose** - see "Notes" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/modules/work-order/work-order-inventory.service.ts` | Customer lots no longer matched on product. Cutting plan uses actual area and no longer reduces the offcut by the chargeable difference. Cutting check now subtracts the cut piece for customer glass too. Offcut row is kept when saved as planned. |
| `src/modules/work-order/work-order-stock.service.ts` | Select Stock and its save check no longer match customer lots on product. |
| `src/modules/order-booking/order-booking-stock-check.ts` | Two products drawing on the same customer glass are checked as one, so the same sheets are not counted twice. |
| `src/modules/inventory/customer-lot.repository.ts` | Removed the filter that hid planned offcuts from the customer lot, its counts and Mark Returned. |
| `src/modules/inventory/customer-lot-dispatch.repository.ts` | Removed the same filter from the dispatch balance. |

## Why

Company stock (With Material) was confirmed as the correct behaviour, and customer glass had to follow it.

The Low Stock case was order ORD-20261216-203: the order item was Annealed, the customer's lot was Float Glass, and everything else matched. Customer Material only accepts purchase products, so a sales product could never match.

## How

**Matching**: customer glass is matched on the same customer, thickness, glass type and colour, whatever the product. A lot with no glass type or colour still serves any, as before.

**Offcuts**: the leftover planned at work order approval now shows in the customer lot straight away. Cutting replaces it with what the operator enters.

**Actual SQM**: chargeable SQM is only for billing. The Cutting plan now starts from the piece's cut size. For tapered pieces this is the rectangle cut from the sheet.

**Offcut ID**: if the entered length and width equal the planned ones, the offcut row is left in place. A changed size creates a new offcut, as before.

## Decisions made

**Planned offcuts are shown for customer glass.** They were hidden on purpose before, until Cutting recorded them. That made the lot balance look short or Empty, and Mark Returned could remove an offcut without listing it.

**The cut piece is subtracted for customer glass.** Before, the operator's figure was accepted up to the whole source glass.

## Notes

- Existing customer lots may now show offcuts that were hidden before.
- Cutting entries already saved are not corrected.
- Items with no width and height still take stock by chargeable area, because there is no cut size to use.
- Production stage progress (SQM done and total) still shows chargeable area. It does not affect stock.
- No migration.

## Test plan

**Automated tests (1586 of 1627 passing, 22 failing):**
- [x] Backend tests run with dummy environment values: the results are the same with and without the offcut changes, and unchanged after each later change. The 22 failures are role tests that need a database (15), PI reminder timings (4), and one each for dashboard routes, expense delete rights and a missing dispatch plan file.
- [x] `npx tsc --noEmit`: passes

**Manual checks (local):**
- [x] Ran the new stock check on ORD-20261216-203 in a read-only transaction: no shortage returned
- [ ] Approve a work order on customer glass, check the offcut on the Customer Material tab, then complete Cutting - not run in the app yet
- [ ] Complete Cutting without changing the offcut and confirm the Offcut ID stays - not run in the app yet
