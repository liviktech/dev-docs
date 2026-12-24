# 2026-12-16 - charges-gst-tcs (frontend)

## Summary

The Charges Summary on sales documents was hard to read. It showed "Item Total (incl. GST)" then a smaller "Taxable Amount", and one CGST/SGST figure that mixed the item GST with the GST on the charges. Freight at GST 0% was also taxed at the item rate on screen. The sales quotation had no TCS field. This PR gives the quotation, sales order, invoice and delivery challan one clear layout: Item Total, Discount, Sub Total, CGST and SGST (or IGST), Additional Charges, TCS Payable, Round Off, Grand Total. Each charge now uses the GST % picked on the document.

The Additional Charges box footer now shows the charges with GST, the charges without GST, and the total. The old "GST On Charges" line is gone. The GST breakup table gets a 0% row so its Total column adds up to the grand total. For the example in the quotation (item 1,000 at 18%, freight 150 at 0%, packing 100 at 5%, insurance 5 at 18%) the numbers work out to 1,441. `tsc` passes and eslint is clean for `src/features/sales`. Nothing was opened in a browser.

**TCS on the sales order and the delivery challan is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

**The printed PDFs are not changed on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/sales/quotations/quotation-totals-card.tsx` | New `subtotalLayout` mode with the rows above, an optional TCS input (`tcsInput`), and a 0% row in the GST breakup. `GstBreakupCard` can now take charges. Works in both the document and legacy looks. Purchase screens use the card as before. |
| `src/features/sales/quotations/quotation-form-totals.tsx` | New `subtotalLayout` and `followGoodsTax` options. Reads and writes the TCS value in the form. |
| `src/features/sales/quotations/quotation-form.ts` | New `tcsAmount` form value, a not-negative check, and it is sent in the create and update payloads. |
| `src/features/sales/quotations/types.ts` | `tcsAmount` on the quotation, and on the create and update inputs. |
| `src/features/sales/quotations/quotation-form-fields.tsx` | Quotation form uses the new layout, the split footer, and the GST % picked on each charge. |
| `src/features/sales/quotations/quotation-info-cards.tsx` | The saved quotation view shows a TCS Payable row when it is above 0. |
| `src/features/sales/sales-orders/sales-order-charges.tsx` | New `splitFooter` option on the charges box (editor and view). |
| `src/features/sales/sales-orders/sales-order-drawer.tsx` | Sales order form uses the new layout and the picked GST %. No TCS input. |
| `src/features/sales/sales-orders/sales-order-lines-view.tsx` | Saved sales order uses the new layout. |
| `src/features/sales/invoices/invoice-totals-panel.tsx` | Invoice form uses the new layout, with TCS as an input row in the summary. The freight split on screen is removed. |
| `src/features/sales/invoices/invoice-view-page.tsx` | Saved invoice uses the new layout. Its GST breakup now includes the charges. |
| `src/features/sales/delivery-orders/delivery-order-form-page.tsx` | Challan summary: Item Total, Discount, Sub Total, CGST/SGST, one Additional Charges row, Round Off. The "Calculated on taxable items" wording is removed. |
| `src/features/sales/components/use-goods-tax-charges.ts` | no real change (still used with the option turned off) |
| `src/features/sales/delivery-orders/challan-totals.ts` | no real change (already used each charge's own GST %) |

## Why

The totals on screen did not add up top to bottom, and freight ignored the GST % chosen on its own row. The easy part was the row order. The real work was keeping one card that serves several screens (quotation, order, invoice, challan, and purchase screens that share it) without changing the screens that were not part of this task.

## How

**One shared card with a switch**: `QuotationTotalsCard` has a new `subtotalLayout` option. When it is off the card looks and works exactly as before, which keeps the purchase screens unchanged.

**GST on charges stays in CGST and SGST**: charges with GST (like packing 5% and insurance 18%) do add tax, so that tax is counted in the CGST/SGST rows. The breakup table shows the split by rate, and the footer on the left box no longer repeats it.

**TCS**: on the quotation and the invoice it is a number box in the TCS Payable row. The value is kept as typed text in the form so values like "5." are not lost while typing.

**Kept the same on purpose**: the grand total sum itself, the invoice "close the order rounding" logic, and the print documents were not changed.

## Decisions made

**Sub Total is the items only (after discount).** The charges are shown on their own line after the GST. The other layout (charges inside the Sub Total) was not picked, because the user chose items only.

**No TCS input on the sales order.** The order does not carry TCS in the backend, and the invoice rounding depends on that. TCS is entered on the quotation and the invoice.

**No TCS and no GST breakup table on the delivery challan.** The challan has no TCS today and never had a breakup table, so only the summary rows were changed.

## Notes

- `src/features/sales` lints clean with eslint, and `npx tsc -b` passes.
- The saved sales order and invoice screens read the totals from the saved charges, so documents saved before this change still show the old freight split until they are saved again.

## Next steps

- Apply the same layout to the printed quotation, order, invoice and challan PDFs, which still use their old summary.
- Remove the "follows goods tax" switch from Master Data > Charges if nobody needs it any more.

## Test plan

**Automated tests (no automated tests for these files):**
- [x] `npx tsc -b`: passes
- [x] `npx eslint src/features/sales`: no errors or warnings
- [ ] Component tests for the totals card: none exist for it, not added here

**Manual checks (local):**
- [ ] Quotation form with the example charges (freight 150 at 0%, packing 10% at 5%, insurance 0.5% at 18%), tax inclusive on and off - not opened in a browser in this session
- [ ] Type a TCS amount on the quotation and the invoice and check the total, round off and the saved value after reload - not checked, needs the backend migration 113 first
- [ ] Sales order drawer, saved sales order, saved invoice and delivery challan summaries - not checked on screen, only type-checked and linted
- [ ] Purchase order and supplier quotation screens (they share the totals card) - not checked, they keep the old layout because the new option is off by default
