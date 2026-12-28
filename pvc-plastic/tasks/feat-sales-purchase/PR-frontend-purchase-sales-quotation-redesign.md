# 2026-12-18 - purchase-sales-quotation-redesign (frontend)

**Companion PR**: `pvc-plastic-backend` - `<backend PR link>`. Merge the backend first and run its migrations 035 and 036.

## Summary
The purchase and sales screens did not look like the new mock-ups. This PR rebuilds the Purchase Quotation (replacing RFQ) and Purchase Order screens, and changes the Sales Quotation editor and the Sales Invoice detail page to the new layout and fields, in the app theme. `npx tsc --noEmit -p tsconfig.app.json` passes. Nothing was opened in a browser, and lint could not run because the frontend has no ESLint config.

**The sales quotation view page and the invoice dispatch inputs are not included on purpose** - see "Decisions made". This was a choice, not a miss.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/features/purchase/components/DocumentFormParts.tsx` (new) | Shared field, section, summary row and number formatting pieces. Also used by the sales pages. |
| `src/features/purchase/pages/PurchaseQuotationPage.tsx`, `PurchaseQuotationsPage.tsx` (new) | New, view and edit page, list, compare, convert to PO. |
| `src/features/purchase/pages/PurchaseOrderPage.tsx` (new) | New, read-only and edit modes. Stepper, approve, send by email or WhatsApp link, print, create GRN, record advance. |
| `src/features/purchase/pages/PurchaseOrderFormPage.tsx`, `RfqListPage` and related `Rfq*Page.tsx`, `SupplierQuotationModal.tsx` (deleted) | Replaced by the pages above. |
| `src/features/purchase/types.ts`, `api.ts`, `index.ts`, `purchasePrintMapper.ts`, `PurchaseOrdersPage.tsx`, `PurchaseOrderModal.tsx` | Updated for the new documents. The RFQ print builder is removed. |
| `src/routes/AppRoutes.tsx`, `src/config/appConfig.ts`, `Sidebar.tsx` | New purchase quotation routes. Old `/purchase/rfqs/*` redirects. |
| `src/components/shared/DocumentStepper.tsx`, `src/components/commercial/StatusBadge.tsx`, `src/features/auth/permissions.ts` | Purchase flow step `QUOTATION`, `CONVERTED` status, `PO.APPROVE` permission. |
| `src/features/sales/pages/QuotationFormPage.tsx` | New layout: header fields, four stat cards, pipe items table (metres, pieces or coils, kg/m, weight, rate per metre, about rate per kg, last rate), printed notes, terms, summary with CGST and SGST or IGST, rounding, amount in words and advance required. |
| `src/features/sales/pages/SalesInvoiceDetailPage.tsx` | New layout: stepper, header fields, items with pieces and weight, e-Invoice and e-Way bill panels, dispatch and transport, notes, summary with received and balance due. Credit note button added. |
| `src/features/sales/types.ts`, `api.ts` | New quotation and invoice fields. `salesPeople` and `itemHints` calls. |

## Why
The screens needed to match the new paper formats and carry the pipe and dispatch details the backend now stores.

## How
**Quotation maths**: Pieces are `ceil(quantity / length)`. Weight is `quantity x kg per metre`. About rate per kg is the rate divided by kg per metre. Choosing an item fills length, kg per metre and last rate from the customer's earlier quotation, and the rate too when the price list is "Customer rate".

**Tax type**: Shown as IGST when the customer's state differs from the company state, otherwise CGST and SGST.

## Decisions made
**Quotation view stays a modal.** The view still opens the existing modal, which already prints and creates the sales order. The mock-up's view page with Edit, Revise, Send and Convert buttons is not built, and "Revise" does not exist.

**Invoice dispatch is read-only.** The detail page shows the dispatch fields, but the invoice edit form has no inputs for them yet.

**Resin rate is typed in.** There is no market rate feed.

## Bugs found while testing (already there before, not fixed here)
**1. ESLint cannot run.** The frontend has no `eslint.config.*`, so lint was skipped.

## Notes
- The e-Way bill panel is reused on the invoice page. It was not checked that it works there.
- Invoice batch chips and picking from finished goods stock are not built.
- Printed documents are unchanged.

## Test plan
**Automated tests (none added):**
- [x] `npx tsc --noEmit -p tsconfig.app.json` in `pvc-plastic-frontend`: passes.

**Manual checks (local):**
- [ ] Purchase quotation to purchase order to GRN flow - not run.
- [ ] New and edit sales quotation: coil and pipe lines, totals, advance - not run.
- [ ] Issued invoice page with the e-Invoice and e-Way bill panels - not run.
