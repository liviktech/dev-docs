# 2026-12-14 - qr-codes-and-stock-preview (frontend)

## Summary

Work order pieces used barcode labels, and the approve screen did not show which stock would really be used. This PR moves the whole application to QR codes scanned by camera, shows a "Will be used on approval" box in the stock selection (desktop and mobile), keeps both leftover strips in the on screen stock calculation, and tidies two cards in Add Product. Old barcode labels still scan. All of it was checked in the browser.

## What changed

| File | Change |
|---|---|
| `src/features/production-scan/components/qr-image.tsx` (new) | Draws a QR code, with an "R" in the centre where asked. |
| `src/features/production-scan/components/stage-work-panel.tsx`, `src/features/pwa/work-orders/mobile-piece-detail.tsx` | Show the QR code of the piece for every stage. |
| `src/lib/pdf/barcode-pdf.ts`, `src/features/production-scan/barcode-labels.ts` | New printed label with a QR code, for A4 and 100 x 50 mm. The piece number is bold and the date is formatted. |
| `src/features/production-scan/scan-dialog.tsx` | Camera only, the handheld scanner tab is taken out. New scan frame on phones. QR wording and icon. |
| `src/features/production-scan/barcode-reader.ts` | Comment only, it still reads QR and the old barcode. |
| `src/features/pwa/components/scan-fab.tsx` | Scan button sits at the bottom centre, on the same line as New. QR icon. |
| `src/features/e-way-bill/components/ewaybill-slip.tsx` | QR code of the e-Way Bill number instead of a barcode. |
| `src/features/order-booking/barcode-print-button.tsx`, `work-order-print-menu.tsx`, `work-order-row-menu.tsx`, `replace-order-view-modal.tsx` | QR icon and wording. |
| `src/features/production-scan/operator-scan-panel.tsx`, `scan-detail-page.tsx`, `work-order-pieces-table.tsx` | QR icon on Scan, and "Piece Code" instead of "Barcode". |
| `src/features/pwa/work-orders/mobile-work-order-detail.tsx`, `src/features/pwa/reports/raw-glass-reports.tsx`, `src/features/reports/inventory/batch-consumption-report.tsx`, `src/lib/messages/errors.ts` | Same wording change. |
| `src/index.css` | Sweeping line animation for the phone scan frame. |
| `src/features/inventory/cutoff-engine.ts` | Both leftover strips of a cut, the same rule as the backend. |
| `src/features/order-booking/stock-use-preview.tsx` (new) | The "Will be used on approval" box. |
| `src/features/order-booking/work-order-stock-api.ts` | Call and types for the preview. |
| `src/features/order-booking/work-order-stock-section.tsx`, `src/features/pwa/work-orders/mobile-stock-section.tsx` | Show the box once every glass group has a pick. |
| `src/features/order-booking/work-center-panel.tsx` | Details column commented out and the rows made shorter, so the card lines up with Product Specification. |
| `src/features/order-booking/product-detail-panel.tsx` | Removed the empty space inside Product Specification. |

## Why

The team wants QR codes everywhere and no handheld scanner. The preview lets the user see the real lots and sheets before approving. The stock calculation on screen has to match the backend, which now keeps both strips. The two cards in Add Product had uneven heights and empty space.

## How

**Piece code only in the QR**: the QR holds the same code as the old barcode, so scanning and the API are unchanged.

**QR drawn as vectors**: on screen and in the label PDF, so it stays sharp when printed.

**Preview badges**: "Added by system" or "more than selected" marks stock the user did not pick, and picked stock that is not needed is listed.

**Commented out, not deleted**: the handheld scanner parts, the old barcode drawing and the Details column.

## Decisions made

**Camera only.** The handheld scanner option is removed. Stations need a phone, tablet or webcam.

**Old labels keep working.** The reader still accepts the old barcode until no glass with those labels is left.

**Our own e-Way Bill QR.** It holds the e-Way Bill number. It is not the signed QR of the government portal.

## Notes

- Merge together with the backend PR, the preview needs `POST /work-orders/:id/stock-preview`.
- The camera only opens over https or on localhost.

## Test plan

**Automated tests (build and type check passing):**
- [x] `tsc -b`: passed.
- [x] `vite build`: passed.
- [x] ESLint on the changed files: no new messages from this change.

**Manual checks (local):**
- [x] Checked in the browser: QR codes on the piece screens, label printing and scanning.
- [x] Checked in the browser: the scan window and the scan button on mobile.
- [x] Checked in the browser: the e-Way Bill slip.
- [x] Checked in the browser: the "Will be used on approval" box on desktop and mobile.
- [x] Checked in the browser: the routing and Product Specification cards in Add Product.
