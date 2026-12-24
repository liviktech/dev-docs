# 2026-12-15 - sales-flow-cleanup (frontend)

## Summary

The sales flow had too many statuses and buttons, and no clean way to ask a customer for an advance before picking. Quotations had Sent, Approved and Rejected steps, a draft sales order could be saved and confirmed in one go, proforma invoices were created from a small box on the sales order, and advance receipts needed a verify step. This PR cleans up the four screens (quotations, sales orders, proforma invoices, receipts) so the flow reads Draft, Confirm, Create PI, Advance Receipt, Pick List. It also moves the Billing menu into one entry with tabs.

The frontend type check (`tsc -b`) and `npm run build` pass, and the changed sales folders lint clean. The only lint errors left are in `header-date-picker.tsx` and `module-loader-context.tsx`, which this PR does not touch. The advance receipt page (pick a customer, clear it, pick again), the Debit Notes tab and the sidebar were checked in the browser. The other new screens were checked by build and read-through only, see the test plan.


## What changed

| File | Change |
|---|---|
| `src/features/sales/quotations/quotations-page.tsx`, `types.ts`, `queries.ts`, `quotation-action-items.ts` | Tabs are Draft, Confirmed, Expired, Cancelled, All. Statuses are Draft, Confirmed (stored as ACCEPTED), Expired, Cancelled. Confirm in the row menu opens a confirmation dialog. Row menu for a Draft is Confirm, View, Edit, Cancel. Tour button commented out. |
| `src/features/sales/quotations/quotation-confirm-dialog.tsx` (new) | The one short confirmation used by the list and the view page. |
| `src/features/sales/quotations/quotation-detail-page.tsx`, `quotation-header.tsx`, `quotation-order-dialog.tsx`, `quotation-edit-page.tsx` | View page header has only Edit and Confirm (plus Create Sales Order and Send Email once confirmed). The Quotation Lifecycle block and its Cancel button are gone. "Customer Approval" now reads "Quotation Confirmed". The Create Sales Order dialog is one sentence and its button is "Cancel". |
| `src/features/sales/quotations/quotation-decision-dialog.tsx`, `quotation-steps.ts` | Deleted. Nothing uses them any more. |
| `src/features/sales/quotations/quotation-totals-card.tsx` | New `proformaAdvance` prop: shows "Advance (x%)" and "Outstanding Amount" under the Grand Total. |
| `src/features/sales/status.ts` | Quotation label is "Confirmed". Sales order DRAFT reads "Open". New proforma list status colours and a label helper (Pending, Partly Received, Confirmed, Cancelled). |
| `src/features/sales/sales-orders/sales-order-new-page.tsx`, `sales-order-edit-page.tsx` | Only Cancel and Save, and Save is the teal primary button. A saved order is Open. |
| `src/features/sales/sales-orders/sales-order-reserve-body.tsx`, `types.ts` | The confirm dialog now lets you pick lots and quantities per line (oldest manufacture date first, released lots only, never more than the ordered quantity) and asks for a required Expected Delivery date, filled from the order. |
| `src/features/sales/sales-orders/sales-order-detail-page.tsx`, `sales-order-header.tsx` | Header has only Edit and Confirm Order (Create PI once confirmed). Preview, Cancel and the tour button are gone from this page. |
| `src/features/sales/sales-orders/sales-order-advance-card.tsx` | Create Pick List moved here and stays disabled until the advance is in (tooltip "Generate PI and advance receipt"). Create PI sits beside it. An "Override Advance Payment" checkbox (with a reason) lets an approver pick without the advance. |
| `src/features/sales/sales-orders/sales-orders-page.tsx`, `sales-order-action-items.ts` | Row menu gets Preview and Cancel (with a confirm dialog) and Create PI. The status column reads Open or Confirmed. |
| `src/features/sales/sales-orders/sales-order-view-details.tsx`, `sales-order-lines-view.tsx`, `sales-order-lines-card.tsx` | View details can hide payment terms, delivery terms, contact, phone and currency, and show an extra field in Document Details (used by the PI pages). The lines view passes the PI advance to the totals card. |
| `src/features/sales/proforma-invoices/proforma-invoices-page.tsx`, `api.ts`, `queries.ts`, `types.ts` | Tabs are Pending, Confirmed, All. Create PI button opens the order picker. Row menu is Create Receipt, View, Edit. |
| `src/features/sales/proforma-invoices/proforma-order-picker-dialog.tsx` (new) | Searchable table of confirmed sales orders that have no PI yet (order, customer, dates, items, total). |
| `src/features/sales/proforma-invoices/proforma-invoice-form-page.tsx` (new) | Create and Edit PI as a full page in the sales order layout. Document Details, an Advance Details section (currency, exchange rate, Advance with a switchable amount or percent and a summary box), line items with the advance in the totals, and a Payment Terms editor that starts from the sales order's terms. |
| `src/features/sales/proforma-invoices/proforma-invoice-detail-page.tsx` (new) | View page: status badge in the header, Create Receipt and Edit (no Cancel), picking note, advance receipts table, the order details without payment or delivery terms, a locked Advance Details section, the lines and the payment terms. |
| `src/routes/sales/proforma-invoices.tsx`, `proforma-invoices_.$proformaId.tsx` (new), `src/routeTree.gen.ts` | Routes for the PI list and view. The new and edit routes are in the untracked files `proforma-invoices_.new.tsx` and `proforma-invoices_.$proformaId.edit.tsx`. The route tree is generated. |
| `src/features/sales/receipts/receipts-tab.tsx`, `receipt-type-dialog.tsx` (new) | Create Receipt opens a small dialog: Invoice Receipt or Advance Receipt, with padding. No PI step in the dialog. |
| `src/features/sales/receipts/receipt-new-page.tsx`, `advance-proforma-select.tsx` (new), `api.ts`, `queries.ts`, `types.ts`, `receipt-action-items.ts` | An advance receipt opened from the dialog has a searchable customer field that lists only customers whose PI still has an advance due. The page stays an advance form when the customer is cleared. |
| `src/features/sales/pick-lists/pick-lists-page.tsx`, `packing-lists/packing-lists-page.tsx` | Pick list tabs are Picked, Cancelled, All. Packing list tabs are Packed, Verified, Cancelled, All. |
| `src/features/sales/pick-lists/pick-list-new-page.tsx` | The sales order choice lists only orders whose PI is Confirmed (old-flow orders stay). |
| `src/components/layout/nav-items.ts`, `admin-sidebar.tsx`, `header-breadcrumbs.tsx`, `module-tabs.tsx`, `src/features/pwa/mobile-shell.tsx` | Billing is one sidebar entry with tabs Invoices, Receipts, Credit Notes, Debit Notes. Tabs can share a page and tell apart by a search value. The title under the breadcrumbs shows the tab name. |
| `src/features/sales/invoices/invoices-page.tsx`, `receipts/receipts-page.tsx`, `outward/note-pages.tsx`, `outward/shared.tsx` | Show the Billing tabs. Notes pages title reads Credit Notes or Debit Notes instead of Invoices. |
| `src/features/sales/invoices/api.ts`, `queries.ts`, `types.ts`, `invoice-form.ts`, `invoice-edit-page.tsx`, `invoice-totals-panel.tsx`, `invoice-view-details.tsx`, `invoice-advance-panel.tsx` (new) | Earlier work on this branch (advance adjusted against an invoice). Not part of the cleanup above. |
| `src/components/document/document-ui.tsx`, `src/features/auth/permissions.ts`, `route-permissions.ts` | Field error under a `DocumentField`, the receipt verify permission code and the proforma route right. These came from the earlier advance work. |
| `src/features/sales/quotations/quotation-header.tsx` imports, `src/features/sales/sales-orders/sales-order-lines-card.tsx` | Small edits for the new labels and a "Reserved" chip. |

## Why

The brief was "Sales Quotation, Sales Order, PI and Receipt Cleanup". The steps in between were confusing: a quotation had to be marked as sent and then approved by the customer, a sales order was confirmed from the form, and the advance was asked for from a small box. The real work was the confirm dialog with lot choice, the PI pages and keeping the advance receipt page stable.

## How

**One confirm step**: A quotation goes Draft to Confirmed in one action, always through a dialog. A sales order is saved as Open and confirmed from its page or its row menu. The confirm dialog sends the chosen lots, the delivery date and the credit override reason in one call.

**Advance in the middle**: A confirmed sales order offers Create PI. The PI page takes an advance as an amount or a percent of the PI total. A receipt for that advance counts at once and moves the PI to Confirmed. Pick list creation stays disabled on the order until then.

**Receipts**: The type dialog only chooses Invoice Receipt or Advance Receipt. For an advance with no order given, the receipt page treats itself as an advance form whether or not a customer is picked, so the form no longer flips to the invoice layout.

**Billing tabs**: Billing is a tabbed menu entry like Pick and Pack. Credit Notes and Debit Notes share one page, so the tab bar tells them apart by the `kind` search value.

## Decisions made

**Tour buttons are commented out, not deleted.** You asked to hide them for now. The tour code and files stay so they can come back.

**Lots are chosen at confirm, as a hold.** Nothing leaves stock. The pick list screen does not yet default to the lots reserved here.

**Advance field shows the stored amount on the PI view page.** The PI stores an amount, so the locked switch shows the amount, not the percent.

**Contact, phone, payment and delivery terms are hidden on PI pages only.** The sales order pages still show them. Email is still shown on the PI pages because it was not in the list.

**Override needs a reason.** The ticked "Override Advance Payment" asks for a reason because the backend records one.

## Notes

- Existing pick lists and packing lists saved as drafts have no tab any more. They show only under All and their detail pages still have Mark as Picked and Mark as Packed.
- Old PIs saved with no terms show the sales order's terms on the view page.
- The Billing group entries in the sidebar are replaced by one Billing entry, so any saved bookmark to `/sales/notes?kind=debit` still works.

## Next steps

- Make the pick list screen default to the lots reserved at confirm.
- Decide what to do with draft pick lists and packing lists that already exist.
- Show the PI's own payment terms on the PI PDF (it still prints the sales order's terms).

## Test plan

**Automated tests (no automated tests exist for these screens):**
- [x] `npx tsc -b`: no errors.
- [x] `npm run build`: passes (only the existing lottie `eval` warnings).
- [x] `npx eslint src/features/sales`: no errors in the sales folders. Two files outside this PR (`header-date-picker.tsx`, `module-loader-context.tsx`) already had lint errors.

**Manual checks (local):**
- [x] Advance receipt page opened from Create Receipt: picked QA Test Customer (PI260002, 113.00 due), the proforma card and Bal 113.00 showed. Cleared it, the page stayed an advance form. Invoice receipt page still shows Total Receivables and the unsettled invoices table.
- [x] `/sales/notes?kind=debit`: the Billing tabs show with Debit Notes selected, the title reads "Debit Notes", the sidebar has one Billing entry.
- [ ] Quotation list and view, sales order confirm dialog, Create PI page and picker, PI view page, Create Receipt dialog, pick list and packing list tabs: not clicked through in a browser. Covered by build and type check only.
- [ ] Saving a receipt from the advance form after picking a customer: not run, to avoid changing the local data.
