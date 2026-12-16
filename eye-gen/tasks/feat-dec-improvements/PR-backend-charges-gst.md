# 2026-12-16 - charges-gst-tcs (backend)

## Summary

Freight and other "follows the goods" charges were taxed at the item GST rate on sales orders and invoices, even when the user picked a different GST % (for example GST 0%) on the charge. So the saved total did not match what the user chose, and it did not match other accounting tools. A sales quotation also had no TCS field. This PR makes every charge on a sales quotation, sales order and invoice use the GST % chosen on that document, and adds an enterable TCS amount to the sales quotation.

For the example quotation (item 1,000 + 18% GST, freight 150 at 0%, packing 100 at 5%, insurance 5 at 18%) the total is now 1,441 (1,440.90 before round off). Before, the freight was taxed at 18% and the total came out higher by 27. The changes compile with `npm run build`. Migration 113 was **not run** on any database, and nothing was clicked through against a running API.

**TCS on the sales order is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/113_quotation_tcs.sql` (new) | Adds `tcs_amount` (NUMERIC(14,2), default 0, not negative) to `sales.quotation`. Safe to run twice. |
| `src/modules/sales/quotation/quotation.schema.ts` | New optional `tcsAmount` on create, and on update. Cannot be negative. |
| `src/modules/sales/quotation/quotation.types.ts` | `tcs_amount` on the row type and `tcsAmount` on the detail type. |
| `src/modules/sales/quotation/quotation.repository.ts` | Saves `tcs_amount` on insert and update. The totals query now adds TCS after tax and before round off. |
| `src/modules/sales/quotation/quotation.service.ts` | Returns `tcsAmount`, passes it on create, and refreshes the totals when it changes. The freight re-rating step is removed, the totals now just use each charge's own GST %. |
| `src/modules/sales/sales-order/sales-order.service.ts` | `settleSalesOrderTotals` no longer re-rates freight over the item rates. It only recalculates the totals. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Same on the invoice. Charges are saved at the GST % chosen. The extra 28% allowance on freight in the over-billing check is removed (it is now 0). |

## Why

The GST % dropdown on a charge row said one thing and the totals used another. A user who set freight to GST 0% still saw 18% GST on it in the summary. The fix is to trust the rate the user picked. The part that took the most care was keeping the quotation, the sales order and the invoice on the same rule, so a quotation turned into an order and then an invoice keeps the same numbers.

## How

**One rule for charges**: each charge is taxed at the GST % saved on it. The old step that split freight over the item rates (`applyGoodsTaxToCharges`) is no longer called for quotations, sales orders and invoices.

**TCS on the quotation**: it is a plain amount typed by the user. It is not taxed. The total is item value + charges + GST + TCS, then rounded to the whole rupee (INR) and the gap is kept in round off.

**Kept the same on purpose**: the master `follows_goods_tax` flag, `applyGoodsTaxToCharges` and `composite-charges.ts` are left in place and untouched. The invoice TCS and its "close the order rounding" logic are not changed.

## Decisions made

**Use the GST % the user picked, not the item rate.** We could have kept the freight-follows-goods rule and only fixed the display. It was rejected because the user chose to have the selected rate respected, as the other accounting tool does.

**No TCS column on the sales order.** The invoice works out its last bill from the order total minus earlier invoices, and the order does not carry TCS. Adding it to the order could break that rounding, so TCS stays an invoice and quotation field only.

## Bugs found while testing (already there before, not fixed here)

**1. The "follows goods tax" switch on a master charge now does nothing for sales documents.** It is still saved and still shown in Master Data, but no sales document reads it. It was already confusing before (the dropdown on the document showed a different rate). It affects whoever sets up charges.

## Notes

- Sales orders and invoices saved before this change keep the freight split that was stored on them until they are saved again.
- Quotations saved before this change get TCS = 0, so their totals do not move.
- Run `npm run migrate` to add the column before using the quotation form.

## Next steps

- Decide whether the `follows_goods_tax` flag should be removed from Master Data and the unused composite charge code cleaned up.
- Decide whether TCS should also be carried to the sales order.

## Test plan

**Automated tests (no automated tests for these files):**
- [x] `npm run build` (tsc): passes
- [ ] Unit tests for the totals query: none exist for these modules, not added here

**Manual checks (local):**
- [ ] Migration 113 on a dev database - not run in this session, the user should run `npm run migrate`
- [ ] Create a quotation with freight at GST 0% and TCS, then check `subtotal`, `tax_amount`, `round_off` and `total_amount` against the example above - not run against a live API
- [ ] Create a sales order and an invoice with the same charges and compare the totals - not run against a live API
