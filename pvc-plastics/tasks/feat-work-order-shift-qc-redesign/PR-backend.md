# 2026-12-18 - work-order-shift-qc-redesign (backend)

## Summary

Work orders, shift entries and QC are rebuilt around the new design. Production is now recorded per shift (pieces, raw material, coils, scrap), raw material is taken out of stock when a shift entry is submitted, and QC has one row per work order with a card for every submitted shift batch. Accepted pieces are moved to stock in a separate step. Recipes, extrusion lines, reject reasons and a wastage limit are new masters. Delivery, invoice, rejected stock and dashboard now read the new data.

Old QC data is left as it is. Work orders finished before this change keep their old per item QC rows.

**Photo upload for QC is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/038_shift_qc_lot_line_link.sql` (new) | Points lots made from shift QC at their work order line, so delivery, invoice and GST can find them |
| `src/database/migrations/039_work_order_shift_qc_redesign.sql` (new) | Adds `master.extrusion_line`, `master.reject_reason` (6 reasons seeded per tenant), `master.item_recipe` and `item_recipe_line`, `wastage_limit_pct` on `production.production_setting`, and the shift columns on `work_order_production`. Adds `work_order_production_helper`, `work_order_production_material` and `work_order_coil`. QC status now allows `HELD`, with checklist, checker, reject reason and hold columns |
| `src/database/migrations/040_work_order_production_batch_optional.sql` (new) | Batch number can be empty, because a draft or a no-run shift has none yet |
| `src/database/migrations/041_qc_scrap_kg.sql` (new) | Adds `qc_scrap_kg` for the bad part of a partly good coil |
| `src/database/migrations/042_work_order_extrusion_line.sql` (new) | Adds `line_id` to `production.work_order`, the extrusion line the work order was approved onto |
| `src/modules/production/shift-entry.service.ts` (new) | Entry options, add, update, delete and submit of a shift entry |
| `src/modules/production/production-master.service.ts` (new) | Extrusion lines, reject reasons, wastage setting, employee list and recipes |
| `src/modules/production/production.service.ts` | QC list is one row per work order. New batch functions: get QC for a work order, hold, release hold, approve, move to stock. Old per item QC kept for old data |
| `src/modules/production/work-order.service.ts` | Work order detail returns shift entries with helpers, materials and coils. Old production functions removed. Finish needs every entry submitted and all pieces produced |
| `src/modules/production/production.routes.ts`, `production.validation.ts` | New endpoints and schemas for shift entries, masters, recipes and QC batches |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Billable quantity uses the completed shift batches when the work order has no old QC row |
| `src/modules/inventory/inventory-rejected/inventory-rejected.service.ts` | Rejected stock lists rejected pieces for every product of a work order, and scrap kg from shifts and QC |
| `src/modules/dashboard/dashboard.service.ts` | Production totals and the activity feed count only submitted shifts where the line ran. Label changed from kg to pcs |

## Why

The old flow could not show one QC per work order, could not hold a single batch, had no coil tags and had no recipe. Raw material was not tied to the shift that used it. The design asks for all of this, with QC and raw material kept apart.

The real work was the QC list (one row per work order but old rows still shown), the stock link to sales, and the shift submit that must take raw material safely.

## How

**Shift entry**: a draft can be edited freely and does not touch stock. Submit checks stock, takes raw material oldest lot first with one issue movement per lot, saves the material rows, locks the entry and sets QC to pending. If anything fails the whole submit is rolled back.

**One work order in progress per line**: approving a work order now needs an extrusion line. If another work order is already in progress on that line, approve is refused with the name of the running work order. The line row is locked during approve so two approvals cannot both pass. Shift entries of that work order are always made on its line.

**Order quantity**: the order quantity is in pieces (pipes or coils). Metres are pieces times the item length. A part coil counts as 1 piece. Produced pieces per product can never go above the ordered pieces.

**Batch number and coil tags**: the batch number is made automatically as date, 3 digit sequence and shift letter A or B. Coil tags are the batch number plus `-C01`, `-C02` and so on.

**Wastage**: wastage is automatic, raw used minus good weight. The limit percentage only flags a shift, it never blocks. True loss is wastage minus recorded scrap and start-up lumps. Expected kg comes from the recipe (kg per metre) times the metres.

**QC**: one row per work order, shown as `QC-` plus the work order number. Each submitted shift becomes a batch card. A batch can be held and released on its own. Approve saves the checklist, checker, accepted pieces (or good metres per coil) and the reject reason. QC never changes raw material.

**Move to stock**: a separate step. A pipe batch makes one lot. A coil batch makes one lot per accepted coil, with the tag as the lot number and quantity 1. Every lot is linked to the work order line.

**Where numbers go**: accepted pieces go to finished stock and then delivery and invoice. Rejected pieces and scrap kg go to rejected stock.

## Decisions made

**Raw material is final at submit.** It is not returned and has no link to QC, as agreed.

**Wastage is calculated, not typed.** This avoids two numbers that disagree. The limit is a tenant setting that only flags.

**Setup masters reuse the work order view and approve permissions.** No new permission rows were added.

**Recipe is kg per metre of output.** Not per batch, so it scales with any quantity.

**No photo upload in QC for now.** Left out on request.

**Old QC data is not converted.** Work orders without shift entries keep their per item QC rows and the old approve and move popups.

## Notes

- Existing lots made from shift QC are repointed by migration 038, so older stock keeps working in delivery and invoice.
- Single line work orders with older production rows get their `work_order_line_id` filled in by migration 039.
- Raw material groups (Master, Add-on, Colour, Additive) are read from the item brand name. A brand with another name falls into Additive.
- Invoicing is still allowed for the full ordered quantity when no batch has been moved to stock yet.

## Next steps

- Add downtime to the new work order detail page (the downtime popup is still only on the work order list).
- Add own permissions and feature registry entries for the production setup page.
- Seed lines, reject reasons and the wastage limit for tenants created later.

## Test plan

**Automated tests (build and type checks):**
- [x] Backend `npm run build` (tsc and migration copy): passing
