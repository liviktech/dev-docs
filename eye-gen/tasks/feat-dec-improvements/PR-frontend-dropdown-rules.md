# 2026-12-18 - dropdown-rules (frontend)

## Summary

Sales and purchase dropdowns offered every approved item, with no hint about price, stock or overdue invoices. This PR filters the dropdowns, adds the warnings and shows why an order cannot be confirmed. It builds and type checks, but the screens have not been fully checked by clicking through.

**Payment term, price list, private label and lot rules are not included on purpose** - they need new masters or fields. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/master-data/types.ts` | New item lookup fields. |
| `src/features/sales/quotations/quotation-lines-grid.tsx` | Hides items not In Sales, notes a line that has one, shows stock on sales orders. Used by quotation, sales order and invoice. |
| `src/features/sales/quotations/min-price-warning.tsx` (new) | "Below minimum" note under the rate. |
| `src/features/sales/quotations/sellable-stock.tsx` (new) | Note when a line asks for more than the stock. |
| `src/components/import/import-items-menu.tsx` | Imports follow the same In Sales or In Purchase filter. |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx` | Hides items not In Purchase. Payment term defaults from the supplier's MSME details. |
| `src/features/sales/sales-orders/api.ts` | Call for stock availability. |
| `src/features/sales/sales-orders/queries.ts` | Query for stock availability. |
| `src/features/sales/sales-orders/sales-order-drawer.tsx` | Turns stock display on. |
| `src/features/sales/sales-orders/confirm-block-notice.tsx` (new) | Credit and overdue notices with one Director reason. |
| `src/features/sales/sales-orders/credit-limit-notice.tsx` | Adds the overdue notice. |
| `src/features/sales/sales-orders/sales-order-confirm-dialog.tsx` | Uses the shared block notice. |
| `src/features/sales/sales-orders/sales-order-reserve-body.tsx` | Uses the shared block notice. |
| `src/features/sales/sales-orders/sales-order-detail-page.tsx` | Shows the overdue notice. The override line now reads "Confirmed with a credit override". |
| `src/features/sales/sales-orders/types.ts` | Overdue figures on the order. |

## Why

These are rules from the client's "Dropdown Rules" sheet (task T20). Needs the matching backend PR (`dropdown-rules` backend).

## How

**Chosen items stay listed**: filtering never blanks a line that already holds an item.

**Warnings do not block**: minimum price and stock are notes only. Stock short means make to order.

**Minimum price**: compared after discount and before GST, in the line's unit and currency.

**PO payment term**: MSME supplier gets the agreed days, else 15 days. Others keep 45. Typed text is kept.

## Decisions made

**Medium suppliers are included in the PO default.** The client said all MSME categories. The purchase bill flags still cover only Micro and Small.

## Notes

- Deploy together with the backend. An older backend does not send the item flags, so the sales item list would be empty.
- The seeded "Supplier Payment Terms" text says "within 45 days" and can print next to "15 days net".
- A PO made from a supplier quotation still takes the quotation's payment terms.

## Next steps

- Reword the seeded supplier payment term text.
- Decide whether bill flags should include Medium suppliers.

## Test plan

**Automated tests (no test suite in this repo):**
- [x] `npm run build`: passes
- [x] `eslint` on the changed files: passes, one older warning on the PO create page (`form.watch`)

**Manual checks (local):**
- [ ] Dropdown filtering, warnings, stock text, overdue notice and PO default on screen - not clicked through before this PR, server rules were checked separately
