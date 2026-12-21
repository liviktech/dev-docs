# 2026-12-18 - inventory-stock-alerts (backend)

## Summary

The stock list had no way to tell when a raw material was running low, even though raw materials now have a Minimum Stock on the item. This PR adds a low stock list that includes items with no stock at all, and it sends the item's own bag weight, pipe length and minimum stock with the stock list so the screen can show bags and pieces. `npx tsc --noEmit` passes. No automated tests were added and nothing was run against a live database or in a browser.

## What changed

| File | Change |
|---|---|
| `src/modules/inventory/inventory-balance/inventory-balance.service.ts` | The stock by item list now returns `bagWeightKg`, `lengthPerPipeM`, `minStock` and `isLowStock`. New `listLowStockItems` returns every active item whose stock on hand is below its minimum stock, including items with no stock rows. |
| `src/modules/inventory/inventory-balance/inventory-balance.schema.ts` | New `listLowStockQuerySchema` (page, page size, item type, search). |
| `src/modules/inventory/inventory-balance/inventory-balance.routes.ts` | New `GET /inventory/balances/low-stock`, protected by the same stock view permission. |
| `src/modules/items/item/item.service.ts` | The item lookup now also returns the bag weight, pipe length, grade, colour, PN, SDR and supply form, so opening stock can convert bags and pieces and show the item's details. |

The stock by item and low stock lists also return grade, colour, PN and SDR names. The stock by item list can be filtered by grade, PN, SDR and nominal diameter.

## How

Only items with a minimum stock above zero are checked. The check compares total stock on hand (all locations, reserved stock included) with the minimum stock, both in the item's own unit. The most short items come first. Opening stock, stock by location and the stock list already existed and were not changed.
