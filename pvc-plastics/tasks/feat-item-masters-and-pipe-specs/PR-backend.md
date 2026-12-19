# 2026-12-18 - item-masters-pipe-specs (backend)

## Summary

Finished goods could only be saved with a name, one diameter and one sale rate, and GST was a free number. The pipe details a factory really needs (grade, pressure class, SDR, supply form, thickness, weight) and the stock settings of raw materials (colour, bag weight, min stock, preferred supplier) had nowhere to live. This PR adds six dropdown masters (Tax Profile, Supply Form, Pressure Nominal, SDR, Grade, Colour), the pipe specs on the item, and the new raw material fields. A finished good now has one supply form, so a coil and a straight pipe of the same spec are two separate items. Raw Material Types, Units (UOM), Nominal Diameter and the supplier list keep using their existing masters. `npx tsc --noEmit` and `npm run build` pass. No automated tests were added and the flow was not clicked through in a browser.

**Inventory and sales screens are not changed on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/033_item_masters_and_pipe_specs.sql` (new) | Tables `master.tax_profile`, `master.supply_form`, `master.pressure_class` and `master.sdr`. New item columns for tax profile, pressure class, SDR, outer diameter, ovality, weight per metre and remarks. Seeds default values and the `MTR` unit for every tenant, adds the permissions and gives them to roles that already manage units. |
| `src/database/migrations/034_item_grade_colour_single_supply_form.sql` (new) | Tables `master.grade` (with a type of raw material or finished goods) and `master.colour`. New item columns for grade, colour, bag weight, supply form and length. The single `thickness_mm` replaces thickness 1 and 2. Supply forms are all marked as having a length. Seeds grades PE100 and PE80 for both types and the colours Black, Blue and Natural. Adds the permissions. |
| `src/modules/items/simple-masters/simple-master.router.ts` (new) | One reusable router for a small dropdown master (lookup, paged list, create, edit, activate, deactivate). It can filter lookups by a query value, which the grade master uses for its type. |
| `src/modules/items/simple-masters/simple-masters.routes.ts` (new) | Config for the six masters: tax profile (stores the GST % and the CGST, SGST and IGST split), supply form, pressure class, SDR, grade and colour. |
| `src/modules/items/items.routes.ts` | Mounts `/items/tax-profiles`, `/supply-forms`, `/pressure-classes`, `/sdrs`, `/grades` and `/colours`. |
| `src/modules/items/item/item.schema.ts` | New item fields. Grade is required for raw materials and finished goods. Finished goods also require nominal diameter, pressure nominal, SDR and supply form. |
| `src/modules/items/item/item.service.ts` | Create, update, detail, list and revise handle the new fields. Duplicate check, grade type check, supply form length rule, GST from tax profile and spec locking are described below. |
| `src/shared/constants/permissions.ts` | `MASTER_DATA.TAX_PROFILE`, `SUPPLY_FORM`, `PRESSURE_CLASS`, `SDR`, `GRADE` and `COLOUR` (view, create, edit). |
| `src/shared/constants/feature-registry.ts` | Six new item master pages. The diameter page is now labelled "Nominal Diameter". |

## Why

The factory sells pipes that are identified by grade, diameter, pressure class and SDR, and the same pipe is sold as straight lengths or as a coil. The shared design for the Add Item form asked for dropdowns fed from master screens. Later requests added grade for both item types, colour, bag weight, min stock and a preferred supplier for raw materials, and one thickness for finished goods. The small masters were the easy part. The real work was the item rules: what makes a finished good unique and how the old single GST and sale rate keep working for invoices.

## How

**Small masters**: all six use one router and one config object, so they behave the same (tenant scoped, inactive values hidden from dropdowns, unique per tenant). A value that items already use can only have its name changed, not its code.

**Grade**: a grade is either for raw materials or for finished goods. The item form asks only for the grades of its own type, and the service rejects a grade of the wrong type. A grade name is unique within its type, so PE100 can exist once for raw materials and once for finished goods.

**Tax profile and GST**: the item stores the tax profile, and its existing `gst_rate` is copied from the profile on create and edit. Invoices and the GST code still read `gst_rate`, so they were not touched. CGST and SGST are half of the GST %, IGST is the full GST %.

**Supply form**: a finished good has one supply form and one length (for example 6 m length or 200 m coil). The rate per metre is saved as the item sale rate, so older screens keep showing a number. The per supply form price rows table from the first version is removed.

**Item identity**: a finished good is a duplicate when grade, pressure nominal, SDR, nominal diameter, supply form and length all match an active finished good. Raw materials are still checked by name only. The item name is typed by the user and is not part of the finished good check.

**Raw material fields**: colour, bag weight (kg) and grade are stored on the item. Min stock is saved in the existing item inventory settings and the preferred supplier in the existing default supplier of the item purchase settings, so no duplicate columns were added.

**Locked specs**: for finished goods, grade, nominal diameter, pressure nominal, SDR, supply form and length cannot be changed once the item has stock or orders (same rule diameter already had).

**Raw material unit**: any active unit can be chosen. The earlier "raw materials must be KG" check in the item service is removed.

**Kept the same on purpose**: Raw Material Types still come from `master.brand`, units from `master.uom`, and nominal diameter from `master.diameter` (only its label changed, the API path and permission names are unchanged).

## Decisions made

**One item per supply form.** The first version had one item with many price rows. The identity rule asked for later (grade, PN, SDR, DN and supply form) makes a coil and a straight pipe separate items, so the price rows were dropped.

**Length is part of the finished good identity.** The requested identity does not list length, but the generated name contains it (6 m length and 12 m length). Without it the second length could never be created.

**Grade name is unique per type, not across all types.** The request was unique across all grades, but the example names use PE100 for a finished good and raw materials can use the same grade. Unique per type allows both. Tightening it to one name overall is a one line change in migration 034.

**Coil has a length.** The design example shows "200 m coil", so every supply form now has a length and the migration switches the seeded coil to "has length".

**Tax profile holds the GST split.** Keeping the split on the profile makes it visible in one place.

**Finished goods use the unit MTR.** The design has no unit field for finished goods, so the form sends MTR. The migration adds it for every tenant.

**Bulk import is not extended.** Finished good rows in the import file would now fail on the new required fields, so the frontend blocks them with a message. Raw material import is unchanged.

## Notes

- `src/modules/master/master.routes.ts` and `src/database/seed.ts` are not part of this task. Their other edits come from the separate inventory location work in the same working tree.
- Old items are not converted. Existing finished goods have no grade, pressure class, SDR, supply form or tax profile until they are edited, and the supply price rows from the first version are dropped with the table.

## Next steps

- Inventory step: stock per item and the raw material stock unit now that KG is not forced.
- Sales order step: sales screens still read the single `sale_rate`, which now holds the rate per metre of the item's supply form.
- Add the new masters to the dev seed for fresh tenants.

## Test plan

**Automated tests (no test files added):**
- [x] `npx tsc --noEmit`: passes
- [x] `npm run build`: passes

**Manual checks (local):**
- [ ] Create, edit and list a finished good and a raw material through the API - not run, only the code was type checked.
- [ ] A finished good with the same grade, PN, SDR, DN, supply form and length is rejected - not run.
- [ ] A grade of the wrong type for the item is rejected - not run.
- [ ] Changing a spec field on an item that has stock is rejected - not run.
