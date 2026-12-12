# 2026-12-10 - credit-control-tax-mode (frontend)

## Summary

Before this PR there was nowhere to set a customer's credit terms, the invoice due date was typed by hand, and switching between Exclusive and Inclusive tax kept the same rate, so the bill total silently changed. This PR adds credit limit and credit days to the customer form, warns on orders over the limit with a Director override, shows the due date as a calculated field, and converts rates when the tax mode changes (50 becomes 59 at 18% GST, and back). The rate conversion was checked live on all six screens that have the Pricing choice.

**Removing the Inclusive / Exclusive choice is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/party/party-details-card.tsx`, `form-values.ts` | New "Credit Terms" section (Credit Limit and Credit Days) on the customer form. |
| `src/features/sales/customers/types.ts`, `form-mapping.ts`, `src/features/purchase/suppliers/supplier-form-mapping.ts` | Send and read the two new fields. The supplier file only changes because it shares the form values. |
| `src/features/sales/sales-orders/credit-limit-notice.tsx` (new) | The over the limit warning. |
| `src/features/sales/sales-orders/sales-order-detail-page.tsx`, `sales-order-confirm-dialog.tsx`, `types.ts` | Warning on a draft order, reason box for the Director, and the reason shown on an order confirmed over the limit. |
| `src/features/sales/invoices/invoice-due-date.tsx` (new) | Read only due date, invoice date plus the customer's credit days. |
| `src/features/sales/invoices/invoice-form.ts`, `invoice-order-field.tsx` | The due date is no longer validated, sent, or copied from the sales order. |
| `src/features/sales/components/invoice-shipping-card.tsx` | "Invoice Due Date" input removed from the sales order form. |
| `src/lib/tax-mode.ts` (new) | One shared place that converts rates between the two tax modes. |
| `src/features/sales/quotations/quotation-form-fields.tsx`, `sales-orders/sales-order-drawer.tsx`, `invoices/invoice-form-fields.tsx` | Converts rates when Pricing changes on quotation, sales order and invoice. |
| `src/features/sales/quotations/quotation-lines-grid.tsx` | Picking an item in Inclusive mode adds GST to its master rate. Rupee discounts follow the converted rate. |
| `src/features/sales/components/use-supply-type-tax.ts`, `quotations/quotation-tax-fields.tsx`, `invoices/invoice-header-fields.tsx` | Choosing "Export Without Tax Payment" in Inclusive mode takes the GST out of the rate, and puts it back on switching away. |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx`, `rfqs/components/quotation-entry-page.tsx`, `purchase-bills/purchase-bill-form-page.tsx` | Same rate conversion on purchase order, supplier quotation and purchase bill. |

## Why

The client requirement (RFQ: ERP Settings and Charges, Eyegen Medical LLP) asks for credit control and an automatic due date. The rate conversion was asked for after comparing our app with another billing tool, where changing the tax mode keeps the total the same.

## How

**Converting a rate**: Exclusive to Inclusive multiplies by (1 + GST%), the other way divides. Each line uses its own GST % and the result is rounded to 2 decimals.

**Switching back and forth**: the original rate is remembered, so 100 Inclusive becomes 84.75 and returns to exactly 100, not 100.01.

**What is left alone**: percentage discounts, additional charges (always before GST), and saved documents. Opening a saved document never converts anything, only changing the dropdown does.

**Credit warning**: the backend sends the figures and enforces the block. The screen only shows them.

## Decisions made

**The Inclusive / Exclusive choice stays.** The requirement says rates are before GST and not editable. We were asked to keep the choice.

**Item master rates are treated as before GST.** So in Inclusive mode a master rate of 50 fills in as 59. Filling 50 would have taken the GST out of our price.

**Export without tax lowers the rate in Inclusive mode.** Otherwise the export customer would pay the GST amount as part of the price although no GST is charged.

## Bugs found while testing (already there before, not fixed here)

**1. Lint error in `purchase-bill-form-page.tsx` line 380** (`setState` inside an effect). This code was there before this change. It does not break the build.

## Notes

- Merge the backend PR first and run its migration.
- Some quantity boxes still let you type a third decimal. The backend rejects it on save with a message.
- A converted rate is rounded to 2 decimals, so a total can differ by a few paise after switching modes.
- Item default rates are converted on sales screens only, because the purchase screens do not fill in a rate.
- The build prints a warning about `eval` from a third party package. The build still succeeds.

## Next steps

- Limit the quantity boxes to the unit's decimals, so the error shows while typing.
- Fix the lint error above.

## Test plan

**Automated tests (the repo has no test suite, so build and checks only):**
- [x] `npm run build`: passes, re-run on the branch after merging `dev`.
- [ ] `npx eslint` on changed files: 1 error and 2 warnings. The error is older than this change (see above).

**Manual checks (local, against a copy of the dev database, Director login, run before the latest merge from `dev`):**
- [x] Sales quotation: 3 x 50 at 18% showed 150, switching to Inclusive showed rate 59 and 177, switching back showed 50.
- [x] Sales quotation: a 15 rupee discount became 17.70 and back. Picking an item with master rate 50 in Inclusive mode filled 59.
- [x] Sales quotation, sales order and invoice: Export Without Tax in Inclusive mode showed rate 50 with 0% GST, and Regular restored 59.
- [x] Sales order: saved in Inclusive mode, reopened with rate 59, and switching showed 50.
- [x] Purchase order and supplier quotation: rate and rupee discount converted both ways.
- [x] Purchase bill: 50 became 59 and the amount went from 150 to 177.
- [x] Over the limit draft order showed the warning. The confirm button stayed disabled until a reason was typed, then the reason showed on the order.
- [x] Customer view showed Credit Terms. A new invoice showed the due date 45 days after the invoice date.
- [ ] Any login other than the Director on screen - not set up. The block for other roles was checked through the API.
- [ ] Editing and saving the credit fields through the customer form - not clicked through, saving was checked through the API.
- [ ] Mobile screens, importing items from Excel, and a purchase bill created from a purchase order - not tested.
