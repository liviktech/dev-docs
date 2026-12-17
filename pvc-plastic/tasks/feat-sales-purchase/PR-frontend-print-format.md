# 2026-12-16 - purchase-sales-print-format (frontend)

## Summary
Purchase RFQs, Purchase Orders, Sales Orders, and Sales Invoices previously shared the generic `DocumentPrintModal` without portrait/landscape switching, preview zoom, PDF download, or the company's actual printed stationery layout. This PR adds a shared app-themed A4 print preview modal (`DocumentPreviewModal`) and dedicated print sheets for Purchase (RFQ and Purchase Order), Sales Order, and Sales Tax Invoice matching the reference layouts and the app's charcoal and amber theme. Frontend `tsc -b && vite build` passed and `oxlint` passed with 0 errors on the touched print files; live browser print and PDF download were not clicked through in a running browser during this session.

**Other print modals (`ProformaPrintModal`, `QuotationPrintModal`, `GoodsReceiptModal`, `PurchaseBillModal`, `PurchaseReturnModal`, `DeliveryOrderModal`, `SalesQuotationModal`, and `ProformaModal`) are not changed on purpose** - the request covered Purchase RFQ/PO, Sales Order, and Sales Tax Invoice print formats. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `package.json`, `package-lock.json` | Added `jspdf` (`^4.2.1`) and `html2canvas-pro` (`^2.6.6`) for A4 PDF export from the print modal Download button. |
| `src/utils/sheetToPdf.ts` (new) | Clones the active print sheet off-screen and exports multi-page or fitted A4 portrait/landscape PDFs using `html2canvas-pro` and `jspdf`. |
| `src/utils/printDocumentHelpers.ts` (new) | Shared Indian number formatting, `DD/MM/YYYY` date formatting, GST state code / Place of Supply formatting, inter-state vs intra-state inference, and company/party address normalization. |
| `src/components/commercial/CompanyMonogram.tsx` (new) | Circular monogram SVG fallback rendered when a tenant logo URL is missing or fails to load. |
| `src/components/commercial/DocumentPreviewModal.tsx` (new) | App-themed A4 print preview modal (`bg-app-bg`, `bg-app-surface`, `border-app-border`, `bg-brand-primary`, `bg-brand-accent-soft`) with Portrait/Landscape toggle, 50% to 200% zoom controls, PDF Download, and hidden-iframe Print. |
| `src/utils/commercial.ts`, `src/features/purchase/types.ts`, `src/features/sales/types.ts` | Added `CompanySnapshot`, `PartySnapshot`, `PartyAddressSnapshot`, item classification/description fields, and invoice `bankName` / `customerSnapshot` fields. |
| `src/features/purchase/components/PurchaseDocumentSheet.tsx` (new) | Clean print sheet (`PURCHASE_SHEET_CSS` and `PurchaseDocumentSheet`) with logo, `M/s, <Company>`, Vendor/Customer Address, Deliver To, Date/Delivery Date, charcoal header table (`# | Item & Description | HSN/SAC | Qty | Rate | Amount`), Sub Total, IGST or CGST+SGST, Total, Notes, Terms & Conditions, and Authorized Signature. |
| `src/features/purchase/components/purchasePrintMapper.ts` (new) | Maps `PurchaseOrderDetail` and `RfqDetail` (including accepted quotation or linked PO pricing when available) into `PurchaseSheetData`. |
| `src/features/purchase/components/PurchasePrintPreviewModal.tsx` (new) | Wraps `DocumentPreviewModal` for RFQ and Purchase Order previews. |
| `src/features/purchase/pages/RfqDetailPage.tsx` | Replaced `DocumentPrintModal` on **Print RFQ** with `PurchasePrintPreviewModal`, loading company profile, accepted quotation or linked PO, and fallback supplier details. |
| `src/features/purchase/components/PurchaseOrderModal.tsx` | Replaced `DocumentPrintModal` on **Print PO** with `PurchasePrintPreviewModal`. |
| `src/features/sales/components/SalesOrderSheet.tsx` (new) | Boxed Tax Invoice print sheet (`SALES_SHEET_CSS` and `SalesOrderSheet`) with logo beside company block, 2-column metadata grid (`#`, `Date`, `Terms`, `Due Date`, `Place Of Supply`), `Bill To`, grouped `CGST (% / Amt) + SGST (% / Amt)` or `IGST (% / Amt)` table, `Total In Words`, `Notes`, `Terms & Conditions` with bank `Account Details`, `Sub Total`, `Rounding`, `Total`, `Balance Due`, and `Authorized Signature` box. |
| `src/features/sales/components/salesPrintMapper.ts` (new) | Maps `SalesOrderDetail` to `PurchaseSheetData` (`SALES ORDER`) and `SalesInvoiceDetail` to `SalesSheetData` (`TAX INVOICE`). |
| `src/features/sales/components/SalesOrderPrintPreviewModal.tsx` (new) | Wraps `DocumentPreviewModal` + `PurchaseDocumentSheet` for Sales Orders (supports both preloaded detail and fetching by `salesOrderId`). |
| `src/features/sales/components/SalesInvoicePrintPreviewModal.tsx` (new) | Wraps `DocumentPreviewModal` + `SalesOrderSheet` for Sales Tax Invoices (supports both preloaded detail and fetching by `invoiceId`). |
| `src/features/sales/components/SalesOrderModal.tsx`, `src/features/sales/pages/SalesOrdersPage.tsx` | Replaced `DocumentPrintModal` with `SalesOrderPrintPreviewModal` and added a **Print Sales Order** row action. |
| `src/features/sales/pages/SalesInvoiceDetailPage.tsx`, `src/features/sales/pages/SalesInvoicesPage.tsx` | Replaced `DocumentPrintModal` with `SalesInvoicePrintPreviewModal` and added a **Print Tax Invoice** row action. |

## Why
The company's printed Purchase Orders, RFQs, Sales Orders, and Tax Invoices follow distinct stationery layouts (a clean charcoal-table order sheet for Purchase/Sales Orders, and a bordered grouped-GST invoice grid with bank details and balance due for Tax Invoices). Previewing, downloading as A4 PDF, and printing them needed a unified modal matching the PVC Plastics charcoal and amber UI theme rather than a hard-coded dark navy/cyan modal.

## How
**Shared preview shell and plain-CSS sheets**: `DocumentPreviewModal` handles portal rendering, keyboard Escape handling, `ResizeObserver` fit scaling, zoom controls, `jspdf` + `html2canvas-pro` download, and hidden-iframe `@page` printing. Both `PurchaseDocumentSheet` and `SalesOrderSheet` use scoped plain CSS (`PURCHASE_SHEET_CSS` and `SALES_SHEET_CSS`) so on-screen preview, browser print, and PDF export match.

**Snapshot and master fallback**: Mappers read `companySnapshot` and `supplierSnapshot` / `customerSnapshot` from the document first, overlay live `masterApi.getCompanyProfile()` and `user.tenantLogoUrl`, and fetch `suppliersApi.getById` or `customersApi.getById` only when the saved snapshot has no billing address.

**RFQ pricing resolution**: When **Print RFQ** is clicked on `RfqDetailPage`, if the RFQ has an accepted quotation (or linked PO), the page fetches those lines so `Rate`, `Amount`, and GST totals populate; otherwise unpriced lines show `-` in Rate/Amount and omit financial totals.

## Decisions made
**Applied the app's light header (`bg-app-bg`) with charcoal (`bg-brand-primary`) and amber (`bg-brand-accent-soft`) accents in `DocumentPreviewModal`.** The dark navy/cyan modal from the reference screenshot clashed with the rest of `pvc-plastic-frontend` (`Modal.tsx`, `FilterBar.tsx`, `Button.tsx`), so the modal chrome was aligned to `src/theme.css`.

**Moved the boxed Tax Invoice layout to Sales Invoices and used the clean order sheet for Sales Orders.** Initially the boxed format was placed on Sales Orders; per user clarification, Tax Invoice fields (`Invoice Date`, `Bill To`, `Account Details`, `Balance Due`) belong on `SalesInvoicePrintPreviewModal`, while `SalesOrderPrintPreviewModal` renders `SALES ORDER` using `PurchaseDocumentSheet`.

**Used client-side `jspdf` and `html2canvas-pro` for Download.** This avoids adding a server-side PDF renderer and produces A4 PDFs directly from the rendered sheet element.

## Notes
- `SalesInvoiceDetailPage.tsx` still has 1 pre-existing `oxlint` `react(set-state-in-effect)` warning on line 54 (`void loadDetail()`).

## Test plan
**Automated tests (`oxlint` on touched print files and full production build passing after final edit):**
- [x] `npx oxlint` on `CompanyMonogram.tsx`, `DocumentPreviewModal.tsx`, `printDocumentHelpers.ts`, `PurchaseDocumentSheet.tsx`, `PurchasePrintPreviewModal.tsx`, `SalesOrderSheet.tsx`, `salesPrintMapper.ts`, `SalesOrderPrintPreviewModal.tsx`, `SalesInvoicePrintPreviewModal.tsx`, `SalesInvoiceDetailPage.tsx`, and `SalesInvoicesPage.tsx`: 0 errors, 1 pre-existing warning (`SalesInvoiceDetailPage.tsx:54`).
- [x] `npm run build` (`tsc -b && vite build`): passed (built `dist/assets/index-Bh5D7XMt.js` in 762ms).
- [ ] Unit/component tests: none added for the print sheets or mappers.

**Manual checks (local):**
- [ ] Click **Print RFQ** on an open and a closed RFQ, **Print PO** in `PurchaseOrderModal`, **Print** / **Print Sales Order** on Sales Orders, and **Print Tax Invoice** on Sales Invoices in a running browser, and verify Portrait/Landscape toggle, Zoom, Download PDF, and browser Print output - not run in a live browser in this session.
