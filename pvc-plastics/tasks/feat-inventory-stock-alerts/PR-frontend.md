# 2026-12-18 - inventory-stock-alerts (frontend)

## Summary

Inventory worked out bags from the raw material type name (25 kg or 30 kg) and had no pieces or low stock view. It now uses the Bag (kg) saved on each item, shows finished goods in pieces, and flags items below their Minimum Stock. `npx tsc -b` passes and `oxlint` shows only warnings that were already there. The screens were not opened in a browser and there are no automated tests.

## What changed

| File | Change |
|---|---|
| `src/features/inventory/pages/InventoryStockPage.tsx` | Bags use the item's Bag (kg). New Quantity (Pcs) column for finished goods stocked in metres. A red "Low, min" badge under the quantity when stock is below minimum. New Low Stock tab and Low Stock card. |
| `src/features/inventory/components/OpeningStockModal.tsx` | Raw material bags fill kg from the item's Bag (kg). Finished goods stocked in metres get an optional Quantity (Pcs) that fills the metres from the item's length. Item, location, unit and quantity stay required. |
| `src/features/inventory/pages/InventoryStockPage.tsx` (columns and filters) | New Grade, Colour, PN and SDR columns, and the Diameter column is now called DN. Grade, PN, SDR and DN filter dropdowns next to the search box. |
| `src/features/inventory/components/OpeningStockModal.tsx` (layout) | The item dropdown shows only the item name. Once an item is picked, its code, grade, colour and bag (raw material) or PN, SDR, DN and supply form (finished good) appear as read-only fields in a two column form. The old Diameter pre-filter was removed because the details now show after picking. |
| `src/features/inventory/components/StockItemDetailModal.tsx` | New Item Details section at the top of the stock detail popup: code, name, type, grade, unit, tax profile, GST and HSN, plus colour, bag and minimum stock for raw materials, or PN, SDR, DN, supply form, length, thickness, weight per metre and sales rate for finished goods. Any empty value shows a dash. |
| `src/features/inventory/api.ts`, `types.ts` | `listLowStock` and the new row fields. |
| `src/lib/bags.ts` | `resolveBagKg` (item Bag (kg) first, then the old type rule), `metresPerPiece`, and `bagsToKg` takes the item bag weight. |

## Notes

The goods receipt screen in purchase still uses the old type rule for bags. It was not changed here.
