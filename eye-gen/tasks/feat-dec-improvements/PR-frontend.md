# 2026-12-14 - dec-improvements-sales-forms (frontend)

## Summary

The sales forms were uneven. The quotation had no currency, the sales order showed a Currency field far from the customer, the invoice had no bank, shipping bill or files, and credit and debit notes were a thin page with one block of lines. Spinners sat at the top left of pages, a long charge name was cut off with no way to read it, and the status dialog flashed "Deactivate" after you activated something. This PR brings these forms to one layout and fixes those problems. It changes the Add Customer and Add Supplier pages, the quotation, the sales order, the invoice and the credit and debit note pages.

Both repos build (`npm run build`, tsc and vite), and the changed files lint with no errors. Nothing was clicked through in a browser and it was not run against the new backend, so the screens are checked by build and read-through only. No automated tests exist for these files.

**Debit and credit notes still need an invoice** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/sales/components/currency-fields.tsx` (new) | One Currency and Exchange Rate pair used by the quotation and the sales order. The rate shows only for a non-INR currency, is editable, has a larger ₹ cell at its right end, and its help text is in an info icon. |
| `src/features/sales/quotations/quotation-tax-fields.tsx`, `quotation-header-fields.tsx`, `quotation-form-fields.tsx`, `use-quotation-form.ts`, `quotation-form.ts`, `types.ts` | Currency and rate sit under GSTIN in Customer & Tax Details. Prices are converted when the currency or rate changes. Expected Delivery, Payment Terms and Delivery Terms are removed. The new quotation fills Terms with the customer's own terms first, then the Master Data ones. |
| `src/features/sales/quotations/quotation-header.tsx`, `quotation-info-cards.tsx`, `quotation-lines-card.tsx`, `quotation-order-dialog.tsx`, `quotations-page.tsx`, `quotation-document.ts` | Amounts show in the quotation's own currency instead of a fixed ₹. |
| `src/features/sales/sales-orders/sales-order-drawer.tsx`, `types.ts`, `sales-order-view-details.tsx` | Payment Terms, Delivery Terms and Supply Note are removed. Currency and rate move under GSTIN. The bank card is now "Bank, Notes & Attachment" and fills Notes from the customer. Shipping fields are renamed "Shipping Bill No / Date / Port". |
| `src/features/sales/components/invoice-shipping-card.tsx` | Currency is gone from this card. Shipping bill fields on one row. |
| `src/features/sales/sales-orders/sales-order-charges.tsx`, `src/features/master-data/charges/value-type-toggle.tsx`, `src/components/ui/truncated-text.tsx` (new) | The GST select is narrower. A long charge name is cut with "..." and shows a tooltip. The ₹ / % switch is compact and sits inside the value box. |
| `src/features/sales/sales-orders/list-search.ts`, `sales-orders-page.tsx`, `src/features/sales/sales-module-page.tsx` | The Sales Orders page opens on the current month like the other lists, and "All Dates" is a choice kept in the URL. |
| `src/features/sales/invoices/invoice-form-fields.tsx`, `invoice-header-fields.tsx`, `invoice-due-date.tsx`, `invoice-order-field.tsx`, `invoice-customer-block.tsx`, `invoice-form.ts`, `types.ts`, `invoice-new-page.tsx`, `invoice-edit-page.tsx` | Invoice Details is now Invoice No, Invoice Date, Due Date, Type. A user Reference # sits beside Sales Order. Read-only currency and rate show under GSTIN. Invoice & Shipping Details shows for export types only. The bottom card is Bank, Notes & Attachment with files saved with the invoice. The customer's terms come first, then the Master Data terms. |
| `src/features/sales/invoices/invoice-currency-fields.tsx` (new) | Read-only currency and exchange rate of an invoice, taken from its order. |
| `src/features/sales/invoices/invoice-view-details.tsx`, `invoice-view-page.tsx` | View page shows the reference, the shipping bill, and Bank, Notes & Attachment. |
| `src/features/sales/outward/note-pages.tsx`, `api.ts`, `shared.tsx`, `src/routes/sales/notes.tsx`, `notes_.new.tsx`, `src/components/layout/nav-items.ts` | Credit Notes and Debit Notes are two tabs. Each tab has its own "New Credit Note" or "New Debit Note" button that opens the same form for that purpose. The form has Note Details, Customer & Tax Details (read-only, from the invoice), a lines table, a Settlement card for credit notes, a summary with CGST, SGST or IGST, Notes & Attachment and Terms. Cancel and Create use the same buttons as the invoice page. The menu entry is "Credit & Debit Notes". |
| `src/features/master-data/terms/document-terms-field.tsx` | New `partyTerms` prop: the customer's or supplier's terms go first, then the Master Data terms. Changing the party refills them until the text is edited. |
| `src/components/document/document-ui.tsx` | `DocumentField` can show an info icon with a tooltip. |
| `src/features/party/party-link-field.tsx`, `src/components/ui/async-search-select.tsx`, `src/features/party/types.ts`, `party-details-card.tsx` | The copy field reads "Select Supplier" or "Select Customer" with an info icon. A company that already exists on this side is greyed out with a reason. Clearing it also clears the copied fields. Hovering an option shows the full name. |
| `src/features/party/party-form-page.tsx`, `src/features/sales/customers/customers-tab.tsx`, `customer-form-page.tsx` | An inactive customer has no Edit action. Merged with dev's `sections` prop. |
| `src/components/ui/loader.tsx`, `src/features/master-data/company-profile/require-company-profile.tsx`, the material indent pages and `purchase-return-detail-page.tsx` | New `PageLoadingState` puts the first-load spinner in the centre of the main area. Create and edit pages no longer show it at the top left. |
| `src/components/ui/confirm-status-modal.tsx` | The dialog keeps what it showed until it has closed, so "Activate" no longer flashes red "Deactivate". |
| `src/lib/document-files.ts` | Adds the invoice and note file kinds. |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx` | Passes the supplier's terms to the terms field. |

## Why

The same patterns were repeated differently on each form, so users learned each page again. Pulling them into shared pieces (the currency fields, the terms field, the bank, notes and attachment card) makes the pages behave the same and means a fix lands everywhere. The loader, tooltip and dialog fixes came from review feedback on the screens.

## How

**Currency**: a form keeps its prices in one currency. Picking a currency fills the saved rate and converts the typed prices. Editing the rate converts again when you leave the box. Saving asks you to check the prices if they were converted at that moment.

**Credit and debit tabs**: the list is filtered on the server by `kind`. The URL carries `?kind=debit`, so the tab survives a refresh and the create button knows which form to open.

**Customer terms first**: the terms box fills a new document once, with the party's terms followed by the Master Data terms, and remembers what it filled so a later change of customer replaces it but never overwrites typing.

**Kept the same on purpose**: an invoice's currency and rate are read-only because the order sets them. A note's lines still have to match the invoice.

## Decisions made

**Notes still need an invoice.** The reference form from another ERP lets a debit note stand without one. That would also change the credit limit and the e-invoice, so it is left for a decision.

**Document stays on the note form.** For a credit note it chooses between Sales Return and Rate Adjustment, so it cannot go. For a debit note it is shown read-only as Additional Charge.

**Supply Note, Payment Terms and Delivery Terms are removed from the screens.** The Terms & Conditions section already covers them. The backend keeps the stored values but no longer reads or prints them.

## Bugs found while testing (already there before, not fixed here)

**1. Lint errors in route files.** `npm run lint` reports 44 errors, mostly "Fast refresh only works when a file only exports components" in files under `src/routes`. None of the files changed in this PR have an error (one old warning in `purchase-order-create-page.tsx` about `watch()`). They are older and affect nobody at runtime.

**2. "GST On Charges" ignores freight.** In the additional charges box, the footer sums each row's own GST % and leaves out a charge set to follow the goods' GST rate (freight). The totals card on the right is correct, the footer figure is lower. This was already there and is not changed here.

## Notes

- Merging `dev` conflicted in `src/features/party/party-form-page.tsx`. Dev replaced the `viewPanel` prop with `sections`. I kept dev's `sections` and this branch's `isEditable` rule, and rebuilt: it passes.
- Several screens need the backend migrations 102 to 105 before the new fields save.

## Next steps

- Click through each changed form with the new backend: quotation in a foreign currency, order from it, invoice with an export type, credit note with a refund, debit note tab, and the Add Customer and Add Supplier copy list.
- Show the real GST on charges (including freight) in the charges box footer.
- Fix the older lint errors in the route files.

## Test plan

**Automated tests (none exist for these files):**
- [x] `npm run build` (tsc and vite): passes before and after the `dev` merge.
- [x] `npm run lint`: no errors in any file changed here. The 44 errors in other files are old (see above).

**Manual checks (local):**
- [ ] Not checked live: the forms were not opened in a browser and not run against the new backend. Covered only by the build and lint.
