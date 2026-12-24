# 2026-12-17 - polish-qty-label (frontend)

## Summary

There was no Polish Qty to pick on a rate charge, and the work order QR label always printed Holes and Cutouts, even for glass that only goes through grinding and polishing. This PR adds Polish Qty, shows the Grinding and Polish quantity columns on Add Product when the rate needs them, and makes the label print only the counts for the work centres on the product. A printed label preview was seen with "Grinding 1, Polishing 1".

## What changed

| File | Change |
|---|---|
| `src/features/products/charge-quantity-source.ts`, `types.ts` | Adds Polish Qty to the Quantity list on Edit Rate. |
| `src/features/order-booking/add-product-modal.tsx` | Works out which charge quantity columns to show, from the rate's charges and the ticked work centres. |
| `src/features/order-booking/size-details-panel.tsx` | New Charge Configuration columns for Grinding and Polish quantity. The table scrolls sideways when they show. Part of the diff is formatting only. |
| `src/features/order-booking/entry-table.tsx` | Optional minimum width with sideways scroll. Group headings stay on one line. |
| `src/features/order-booking/api.ts`, `schema.ts` | Send and read `polishQty` and the rate's quantity charges. |
| `src/features/order-booking/charges-table.tsx`, `src/components/ui/select.tsx` | Dropdowns in the charges table open upwards when there is little room below, instead of shrinking. |
| `src/features/production-scan/barcode-labels.ts` | Builds the counts line from the piece's work centres. Prints `POL` for the polishing work centre on the route line. |
| `src/features/production-scan/types.ts` | Grinding and polish counts on a piece size. |
| `src/lib/pdf/barcode-pdf.ts` | The label takes one counts line in place of fixed Holes and Cutouts. |

## Why

The person at the machine should only see the work that applies to the piece, with a route line short enough to read.

## How

**Counts line**: Holes and Cutouts print when the route has Fabrication. Grinding and Polishing print when the route has that work centre and the count is above 0. Otherwise the line is left empty.

**Route name**: any work centre code containing "POLISH" prints as `POL`. Only the label changes, the master data is not touched.

## Decisions made

**Shorten on the label, not in the master.** The polishing work centre code is `POLISHING`. Changing the code would affect other records and screens.

## Notes

- Needs the backend PR and its migration 291.
- Fabrication, grinding and polishing are recognised by the work centre's code or name, so a work centre with an unrelated name will not show its counts.

## Test plan

**Automated tests (no frontend tests run):**
- [x] `tsc --noEmit -p tsconfig.app.json`: passes, after the one line fix in `final-invoice-preview-modal.tsx` (commit `7c6ae0b7`).
- [ ] `eslint`: no clean result recorded.

**Manual checks (local):**
- [x] Add Product showed the Grinding and Polishing quantity columns with values.
- [x] Label preview showed "Grinding 1, Polishing 1" and no Holes or Cutouts.
- [ ] Label route showing `POL` after the last change - not checked.
- [ ] Label for a Fabrication piece, and a thermal size label - not checked.
- [ ] Charges table dropdowns opening upwards - not checked.
