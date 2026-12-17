# 2026-12-16 - production-work-order (backend)

## Summary

The old manufacturing module is replaced by a simpler production flow: extruder production, pipe production, approval, QC, then stock. Units of measure now hold only a name and a value (the unit code), and opening stock can be entered in a unit other than the item's stock unit. A partial employee update no longer resets fields that were not sent.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/018_production_module.sql` (new) | Adds `production.extruder_run`, `pipe_run` and `qc_inspection`, the batch number sequence, and the pipe and QC permissions (given to roles that had the matching extruder rights) |
| `src/database/migrations/019_drop_old_production.sql` (new) | Drops the old manufacturing tables and `inventory_reservation.production_record_id`. Keeps `production.color` and `production.audit_log` |
| `src/database/migrations/020_uom_name_value_only.sql` (new) | Drops `uom_type`, `decimals` and `weight_kg` from `master.uom` |
| `src/modules/production/production.routes.ts`, `production.service.ts`, `production.validation.ts` | Rewritten for extruder runs, pipe runs, approval and QC |
| `src/modules/production/production.controller.ts`, `production.repository.ts` (deleted) | Old manufacturing code |
| `src/shared/constants/permissions.ts`, `feature-registry.ts`, `src/shared/utils/feature-validator.ts` | New production permissions and pages, old ones removed |
| `src/app.ts` | Dashboard numbers now come from the new production tables and raw material stock |
| `src/database/seed.ts`, `seedProduction.ts` | Seed only the batch sequence and colours for production, and name and code for units |
| `src/modules/items/uoms/uom.schema.ts`, `uom.service.ts` | Only code and name. A duplicate code that belongs to an inactive unit now says so and points to the Inactive tab |
| `src/modules/items/item/item.service.ts`, `src/modules/master/master.routes.ts` | Stop reading the dropped unit columns |
| `src/modules/inventory/inventory-lot/inventory-lot.schema.ts`, `inventory-lot.service.ts` | Opening stock accepts `uomId` and converts to the item's stock unit using the item's unit conversion |
| `src/modules/inventory/inventory-balance/inventory-balance.routes.ts` | Removes the old production material permission |
| `src/modules/hr/hr.routes.ts` | Employee update uses a schema without defaults |

## Why

The old manufacturing screens did not match how the plant works. The team needs extruder and pipe entries with approval and QC before goods reach stock. The unit master had fields the team does not use.

## How

**Extruder production**: saving a run takes Master plus Add-on kg of the chosen raw material from the approved raw material store, oldest lot first. Deleting a run with no pipe entries returns the material to the same lots.

**Pipe production**: entries are linked to an extruder run and move from Draft to Pending approval to QC. A rejected entry goes back to Draft with a reason.

**QC**: accepted and rejected quantities must add up to the produced quantity. A new lot is created, accepted goods go to the finished goods warehouse and rejected goods go to rejected stock.

**Opening stock units**: if the chosen unit differs from the item's stock unit, the quantity is converted with `master.item_uom_conversion`. Without a conversion the request fails with `UOM_CONVERSION_NOT_FOUND`.

## Decisions made

**Old manufacturing data is deleted.** Migration 019 drops the old tables and their data is not moved to the new ones.

**New migration files instead of editing old ones.** Each migration runs once, so changes go in 018, 019 and 020.

**Unit value is the unit code.** It cannot be changed when editing a unit.

**Unit weight is removed.** Opening stock no longer falls back to a unit weight, it needs a conversion on the item.

## Notes

- The raw material used in an extruder run must be stocked in KG.
- QC needs an active finished goods warehouse location, and a rejected stock location when something is rejected.

## Test plan

**Automated tests (no test suite, type check and build only):**
- [x] `npm run build` (`tsc`): passed.

**Manual checks (local):**
- [x] Ran the production flow end to end against a temporary PostgreSQL database: passed.
