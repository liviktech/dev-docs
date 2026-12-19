# 2026-12-17 - item-diameter (backend)

## Summary

Finished goods had no diameter, so the same pipe in two sizes could not be kept as separate items with their own rate and stock. This PR adds a diameter master (mm), makes diameter required for finished goods, allows one item per name and diameter, and returns the diameter to the sales, production and inventory screens. It also fixes item editing, which was failing on removed columns, allows HSN/SAC to be edited, and saves GST and sale rate changes. The backend builds, and the diameter flows were checked with a database script that was rolled back.

**Wall thickness and pressure class are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/031_item_diameter.sql` (new) | `master.diameter` table, `diameter_id` on items, existing finished goods set to 110 mm, diameter permissions given to roles that have the matching unit permissions |
| `src/modules/items/diameters/` (new) | List, lookup, create, update, activate and deactivate diameters. A diameter used by items cannot be edited |
| `src/modules/items/items.routes.ts` | Adds `/items/diameters` |
| `src/modules/items/item/item.schema.ts` | Accepts `diameterId`, requires it when creating a finished good. Update now accepts `views`, so GST and sale rate are saved |
| `src/modules/items/item/item.service.ts` | Duplicate check is name and diameter, diameter is locked once the item has stock or orders. Removes dropped columns from edit and revise, fixes the update query numbering, removes the HSN/SAC lock, saves the sales view on update |
| `src/shared/constants/permissions.ts`, `feature-registry.ts` | New diameter permissions and the Diameters page |
| `src/modules/sales/` (quotation, sales order, proforma, delivery order, sales invoice services) | Lines return `diameterMm` |
| `src/modules/inventory/` (balance, lot, movement services) | Rows return `diameterMm` |
| `src/modules/production/work-order.service.ts`, `production.service.ts` | Work orders and QC return the diameter |
| `src/modules/master/master.routes.ts` | Returns `diameterMm` for items |

## Why

Pipes of different diameters are different products with their own rate and stock. Only finished goods need it, raw materials are unchanged.

## How

**Diameter lives on the item**: documents read it from the item, so older documents show it too and no line table changed.

**Locked once used**: because documents read it live, the diameter cannot change after the item has stock or orders.

**One item per name and diameter**: "PVC pipe 110 mm" and "PVC pipe 200 mm" can both exist, a second "PVC pipe 110 mm" is rejected.

## Decisions made

**Diameter only, no thickness.** Two pipes with the same name and diameter but a different wall thickness or pressure class cannot be separate items unless their names differ.

**Existing finished goods are set to 110 mm** by the migration, so the required field is filled for old data.

## Notes

- Run `npm run migrate` after pulling. Migrations do not run on server start.
- Users may need to sign out and in to see the Diameters menu.
- The old `POST /master/items` route can still create a finished good without a diameter. The frontend does not use it.
- Credit notes, debit notes and GST e-invoice documents do not show the diameter.

## Test plan

**Automated tests (build and script only):**
- [x] `npm run build` (type check and compile): passed
- [x] Temporary database script, rolled back: create, duplicate and lock rules, item list and lookup, sales, work order, QC and stock reads all behaved as expected

**Manual checks (local):**
- [ ] Edit an item and change HSN/SAC, GST and sale rate - not checked by hand
- [ ] Add a diameter and create the same finished good in two sizes - not checked by hand
