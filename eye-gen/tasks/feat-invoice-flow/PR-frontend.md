# 2026-12-03 - invoice-draft-approve-send (frontend)

## Summary

The invoice screens had no draft stage: saving an invoice issued it, and it could be edited until a payment came in. This PR follows the new backend flow. A new invoice is saved as a Draft, edited while it is a draft, then approved and marked as sent from the invoice view page. It also fills a new invoice from a sales order with only what earlier invoices have not billed yet, previews the rounded total of the last invoice, and lets a pick list narrow the invoice lines. Several line tables got fixed column widths so the columns stop jumping.

Nothing was started or clicked through in the running app. No automated tests exist for these screens.

## What changed

| File | Change |
|---|---|
| `src/features/auth/permissions.ts` | Adds `SALES.INVOICE.APPROVE` and `SALES.INVOICE.SEND`. |
| `src/features/sales/invoices/types.ts`, `status.ts` | `DRAFT` added to the invoice status and payment filters. New `approvedAt` and `sentAt`. Draft badge style. |
| `src/features/sales/invoices/api.ts`, `queries.ts` | New `approveInvoice` and `sendInvoice` calls and hooks (`useApproveInvoice`, `useSendInvoice`). Create now says "Draft invoice saved". Sales order queries are reloaded after an invoice changes. |
| `src/features/sales/invoices/invoice-view-page.tsx` | Approve button on a draft and Mark as Sent on an approved invoice, each behind a confirm. Title reads "Draft Invoice" for a draft. A "Sent" badge shows once sent. Header actions now show for draft and approved. |
| `src/features/sales/invoices/invoices-page.tsx` | New Draft tab and badge with count. Button label is now "New Invoice". |
| `src/features/sales/invoices/invoice-action-items.ts` | A draft only gets View and Edit (no receipt or challan). Edit is removed from approved invoices. |
| `src/features/sales/invoices/invoice-edit-page.tsx` | Edit is allowed for a draft only. The message for other statuses is updated. |
| `src/features/sales/invoices/invoice-order-field.tsx` | Picking a sales order fills lines and also charges, using only the unbilled part. Waits for an order refetch first. Orders that are `fullyInvoiced` are no longer offered. Clearing the order clears the charges. |
| `src/features/sales/invoices/invoice-unbilled-charges.ts` (new) | `unbilledCharges`: the order's charges minus what earlier invoices billed. |
| `src/features/sales/invoices/invoice-pick-list-field.tsx` | Choosing a pick list now keeps only the picked items at the picked quantities. Choosing none restores the earlier lines. |
| `src/features/sales/invoices/invoice-pick-list-lines.ts` (new) | `pickListLines`: pure helper that works out the lines for a pick list. |
| `src/features/sales/invoices/invoice-final-total.ts` (new) | `useFinalInvoiceTotal`: previews the server's rounding on the invoice that bills the last of an order. |
| `src/features/sales/invoices/invoice-totals-panel.tsx`, `src/features/sales/quotations/quotation-totals-card.tsx` | The totals card takes an optional `payable` function to show the grand total from the hook above. The gap shows as Round Off. |
| `src/features/master-data/charges/document-charges.ts` | New optional `share` on a charge row. The amount follows the item value of this document, and the document that bills the rest takes what is left. |
| `src/features/sales/sales-orders/sales-order-charges.tsx` | Typing a value or switching between rupee and percent drops the automatic share. |
| `src/features/sales/sales-orders/sales-order-action-items.ts`, `types.ts` | Invoice action uses the server's `fullyInvoiced`. |
| `src/features/sales/sales-orders/sales-order-detail-page.tsx` | Round off line is now worked out as total minus subtotal minus tax. |
| `src/features/sales/components/sales-lines-table.tsx`, `quotations/quotation-lines-grid.tsx`, `sales-orders/sales-order-lines-view.tsx`, `delivery-orders/delivery-order-form-page.tsx`, `purchase/purchase-bills/purchase-bill-form-page.tsx`, `purchase/purchase-orders/components/purchase-order-create-page.tsx`, `purchase/rfqs/components/rfq-create-page.tsx` | Layout only. Fixed table layout with percentage column widths. No change in behaviour. |

## Why

The backend now creates drafts and needs an approve step, so the screens must show it. The charges and pick list changes make the form follow what the server checks, so users do not hit an over-billing error after typing a full order into a second invoice. The table widths were a separate tidy up on the same screens.

The status buttons and tabs were easy. The charge split and the pick list restore were the real work.

## How

**Draft, approve, sent**: a draft shows View and Edit in the list. Approve is on the view page and asks for confirmation, saying an approved invoice can only be cancelled. Mark as Sent asks first and says no email is sent. Both buttons use `PermissionButton` with the new permissions.

**Charges from an order**: the form loads the order's earlier live invoices, adds up their charges and item value, and fills only what is left. Each charge row gets a `share`: its left amount spread over the unbilled item value. The amount follows the item value of this invoice, and the invoice that bills the last items (within 1 rupee) takes all that is left. If the earlier invoices could not be loaded, charges are left empty and a toast says so.

**Pick list**: the lines before the pick list are remembered. A pick list keeps only its items at the picked quantities, and edits the user already made on a line are kept. Choosing no pick list restores the earlier lines.

**Rounding preview**: `useFinalInvoiceTotal` applies the same rule as the server's `closeOrderRounding`. It returns nothing when this is not the last invoice, so the normal rounding shows.

**Kept the same on purpose**: the server still works out the real amounts. The frontend numbers are a preview.

## Decisions made

**Mark as Sent is only a record.** It does not send an email. The confirm says so, so no one expects one.

**Charges are left empty if earlier invoices cannot be loaded.** The other option was to fill the full order charges. That could bill them twice, so empty is safer, and a toast tells the user to check.

**The share is dropped as soon as the user types.** A typed amount or a switch between rupee and percent means the user wants their own value, so the automatic split stops.

## Bugs found while testing (already there before, not fixed here)

**1. `useFinalInvoiceTotal` and the order field read every page of invoices.** To find the earlier invoices of one order they list the customer's invoices page by page and filter in the browser. There is no filter by sales order on the list API. It works but gets slower for a customer with many invoices.

## Notes

- Approve and send are separate permissions. A role that could create invoices before will not see Approve or Mark as Sent until it is granted them (needs the backend seed).
- The seven table files in the last row of the table above are layout only. Reviewers can skim them.
- Nothing was run in the browser, so the width changes were not looked at on a real screen.

## Next steps

- Add a sales order filter to the invoice list API and use it here.
- Add tests for `pickListLines`, `unbilledCharges` and `shareOf`. All three are pure.

## Test plan

**Automated tests (none added):**
- [ ] No test file covers the invoice form, the view page actions or the new helpers - not added in this PR.
- [ ] Frontend type check and lint - not run.

**Manual checks (local):**
- [ ] Create an invoice and confirm it shows as Draft, then Approve and Mark as Sent from the view page - not run, the app was not started.
- [ ] Create a second invoice on a part-billed order and confirm the charges show only the unbilled part - not run, same reason.
- [ ] Pick a pick list, then choose none, and confirm the lines come back - not run, same reason.
- [ ] Bill the last items of an order and confirm the total matches the rounded order total - not run, same reason.
- [ ] Look at the line tables with the new fixed widths on quotations, sales orders, delivery orders and the purchase forms - not run, same reason.
