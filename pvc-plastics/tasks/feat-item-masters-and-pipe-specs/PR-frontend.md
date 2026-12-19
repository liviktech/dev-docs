# 2026-12-18 - item-masters-pipe-specs (frontend)

## Summary

The Add Item popup only had a few fields and typed GST by hand. This PR rebuilds it to match the shared design: both item types are one 3 column form with no tabs, raw materials get grade, colour, bag weight, min stock and preferred supplier, and every choice (tax profile, supply form, pressure nominal, SDR, grade, colour, unit, raw material type, nominal diameter, supplier) is a dropdown fed from its master. Six new master pages are added and the Diameters page is renamed to Nominal Diameter. `npx tsc -b` and `oxlint` on the items folder pass. The screens were not opened in a browser.

**Inventory and sales screens are not changed on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/items/components/ItemCreateModal.tsx` | Rebuilt as the new Add Item popup. Raw material is one form. Finished good is one 3 column form with one supply form, length and rate. Edit loads the full item first. |
| `src/features/items/pages/SimpleMasterPages.tsx` (new) | One reusable master page (list, tabs, search, create and edit popup, activate and deactivate, view) used for Tax Profile, Supply Form, Pressure Nominal (PN), Standard Dimension Ratio (SDR), Grade and Colour. Grade and Colour ask for a name only; Grade also asks for a type. |
| `src/features/items/api.ts` | Client for the six new masters. Grades can be fetched for one item type. |
| `src/features/items/types.ts` | Types for the new masters and the new item fields. |
| `src/features/items/index.ts` | Exports the new pages. |
| `src/features/items/pages/DiametersPage.tsx` | Labels now say Nominal Diameter (DIA). No logic change. |
| `src/features/items/pages/ItemsPage.tsx` | Column and view label changed to Nominal Diameter. No logic change. |
| `src/features/items/components/ItemImportModal.tsx` | Finished good rows are rejected with a message to use Add Item, because they now need grade, PN, SDR and a supply form. |
| `src/routes/AppRoutes.tsx` | Routes for `/items/tax-profiles`, `/supply-forms`, `/pressure-classes`, `/sdrs`, `/grades` and `/colours`. |
| `src/config/appConfig.ts` | Menu and search entries for the new masters. Diameters entry renamed to Nominal Diameter (DIA). |
| `src/components/layout/Sidebar.tsx` | Maps the new paths to their feature keys. |
| `src/features/auth/permissions.ts` | Permission codes for the six new masters. |

## Why

The shared Add Item design asked for dropdowns fed from master screens instead of free typing, with the pipe specifications on the same form. Keeping values in masters means one spelling everywhere and one place to add a new PN, SDR, grade or colour. Grade, colour, bag weight, min stock and preferred supplier were added for raw materials, and grade and one thickness for finished goods, as a follow up request.

## How

**Masters**: the small master pages share one component, so they look and work like the Units page. Tax Profile also asks for the GST % and shows the CGST, SGST and IGST split. Supply Form has a switch for "sold in a fixed length". Grade has a Type dropdown (Raw Material or Finished Goods). Grade and Colour hide the separate code box and use the name as the code.

**Add Item popup**: it stays a popup, not a full page.
- Raw material: name, unit, raw material type, grade, colour, bag (kg), min stock, preferred supplier, purchase rate, tax profile, HSN, HSN description and remarks.
- Finished good: name, grade, DN, PN, SDR, thickness, weight per meter (kg), supply form, length, default sales rate (per MTR), GST (tax profile), HSN, HSN description, unit and remarks. There is no min stock on finished goods.

**Grade by item type**: the Grade dropdown only lists grades of the matching type. Switching between Raw Material and Finished Good clears the picked grade and reloads the list.

**HSN**: the HSN field suggests codes from the HSN master. Picking one fills the description and selects the tax profile with the same GST %, which the user can still change.

**Units**: raw materials choose any unit. Finished goods send the unit MTR without showing a field.

**Kept the same on purpose**: Raw Material Types come from the existing Raw Material Types screen, and the Units page is untouched.

## Decisions made

**Popup, not a full page.** The design shows a page, but the existing flow is a popup, so the popup is kept and widened.


**Finished good import is blocked.** Adding grade, PN, SDR and supply form columns to the import file was not asked for, so the import says to use Add Item instead.

## Notes

- Several other files in this working tree (inventory, purchase and sales pages, `masterApi.ts`, `ItemDetailsTab.tsx`) come from the separate inventory location work and are not part of this task.
- The preferred supplier list comes from the purchase supplier lookup. A user without purchase access sees an empty list.
- The screens were not opened in a browser, so the layout and the HSN suggestion behaviour have not been seen live.

## Next steps

- Inventory step: show and use stock per item and its min stock.
- Sales order step: sales screens still show the single sale rate, which now holds the rate per metre.
- Add grade, PN, SDR and supply form columns to the import file if finished good import is still wanted.

## Test plan

**Automated tests (no test files added):**
- [x] `npx tsc -b`: passes
- [x] `npx oxlint src/features/items`: no errors

**Manual checks (local):**
- [ ] Add a coil and a straight pipe with the same grade, PN, SDR and DN and see both saved - not run.
- [ ] Add a raw material with a grade, colour, bag, min stock, preferred supplier and a unit other than KG - not run.
- [ ] Open the Grade page and see only raw material or finished goods grades in the matching item form - not run.
- [ ] Open each of the new master pages, create, edit and deactivate a value - not run.
- [ ] Edit an existing finished good and see its fields load - not run.
