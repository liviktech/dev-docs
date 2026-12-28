# 2026-12-16 - enquiry-fir-print-fixes (frontend)

## Summary

This PR updates the printed Order Booking and Proforma Invoice (logo with brand name, company name under the title, "Powered by" footer on the Proforma Invoice), adds enquiry delete, reworks FIR extra work and the customer material screens, and improves low stock handling in Order Booking. The type check passes. The Order Booking print was looked at during the work, the other items were not checked live.

## What changed

| File | Change |
|---|---|
| `src/components/document-brand.tsx` (new) | Black and white logo with "RUBINE TUFF" at the top left of document sheets. |
| `src/components/powered-by.tsx` (new) | "Powered by" with the Livik logo at the foot of the Proforma Invoice. |
| `public/logo-mark-bw.svg`, `public/livik-logo.png` (new) | The two logo files. |
| `src/features/order-booking/booking-preview-modal.tsx` | Uses the new brand. Print has no browser header or footer, and shows the order number and print time at the bottom right. |
| `src/features/order-booking/order-booking-pdf.ts` | Downloaded PDF gets the logo with name. Also used by the mobile order PDF. |
| `src/features/pi-status/components/proforma-invoice-sheet.tsx` | New logo with name, and the footer on the last page. |
| `src/features/pi-status/components/proforma-pdf-data.ts` | Name under the title is the company name, not the brand name. |
| `src/features/dispatch/components/gate-pass-modal.tsx`, `src/features/pwa/dispatch/mobile-gate-pass.tsx` | Same company name change for gate passes. |
| `src/features/order-booking/api.ts` | Submit asks about stock first. New shortage list call. |
| `src/features/order-booking/header-detail-tab.tsx`, `queries.ts` | A button next to the status opens the stock shortage of a short order. |
| `src/features/order-booking/stock-warning.ts`, `stock-warning-dialog.tsx` | Submit Anyway is offered past the block level too. The dialog can also be view only. Party material sizes fall back to the sizes needed. |
| `src/features/order-booking/products-tab.tsx` | View in the row menu (read only popup). Discount apply and cancel are icon buttons, and totals update as soon as the save succeeds. The diff is large because of whitespace or line endings, use `git diff -w` to see the real change (about 100 lines). |
| `src/components/ui/table-action-buttons.tsx` | Confirm button can show a loading spinner. |
| `src/features/enquiries/api.ts`, `capabilities.ts`, `enquiries-page.tsx`, `enquiry-row-menu.tsx` | Delete for open enquiries, with a confirm popup. |
| `src/features/fir/fir-piece-config-dialog.tsx`, `fir-piece-config.ts`, `api.ts` | Extra work is now rows of a charge and a quantity (hole and cutout charges), with Add New Charge. The original holes are shown above. |
| `src/features/inventory/customer-material-tab.tsx` | New columns (products, count, sheets, area) and more fields in the lot view. |
| `src/features/inventory/components/add-customer-material-dialog.tsx` | Only Purchase Products are offered. Layout tidy up. |
| `src/features/inventory/components/customer-material-view-dialog.tsx`, `customer-lot-offcut-section.tsx` | Same card and table style as procurement, with more columns. |
| `src/features/inventory/components/purchase-dialog.tsx` | Small alignment fix. |
| `src/lib/messages/errors.ts` | New error messages. |

## Why

Printed documents needed the brand logo and the registered company name, without the browser's own header and `localhost` footer. The other changes follow the enquiry, FIR, customer material and stock fixes on this branch.

## How

**Shared sheet pieces**: the logo and footer are two small components with inline styles, because Print copies the sheet into a frame without the app CSS.

**No browser header or footer**: the Order Booking print uses a page margin of 0. The spacing is put back inside the page with a table whose head and foot repeat on each page.

**Stock check on submit**: `submitOrderBooking` calls the check route first. If glass is short it raises the same error the server would, so the screens that call it did not change.

## Decisions made

**Colour logo stays in the app.** Only printed documents use the black and white logo. The sidebar and login keep the colour one.

**Order number and print time at the bottom right.** The order number and date are already at the top, so the footer only helps to identify a loose page.

## Notes

- Needs the backend PR (new routes, migrations).
- The "Powered by" logo comes from a small source image (200 x 200). A larger file would print sharper.
- The Order Booking print no longer has browser page numbers. The downloaded PDF still has them.
- The PI PDF from the Print Options window has its own layout and does not have the new logo or footer.
- An old customer lot saved under a sales product shows an empty Product field when edited, so the user has to pick a Purchase Product.
- The "Products (Count)" column in Customer Material always shows 1, because each row is one lot.

## Next steps

- Add the logo and footer to the Print Options PI PDF if wanted.

## Test plan

**Automated tests (no frontend tests run):**
- [x] `tsc --noEmit -p tsconfig.app.json`: passes.
- [ ] `eslint` on the changed files: fails with 231 problems (205 errors, 26 warnings). It was not checked how many are older than this branch.

**Manual checks (local):**
- [x] Order Booking print: logo with name, company name, order number and print time all showed on one page.
- [ ] Order Booking footer after removing "Powered by" - not checked again.
- [ ] PI preview, print and download with the footer, in portrait and landscape - not run.
- [ ] Order Booking and PI downloaded PDFs - not run.
- [ ] Submit a short order, then Submit Anyway - not run.
- [ ] Enquiry delete, FIR extra work, customer material screens - not run.
