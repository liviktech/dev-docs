# 2026-12-18 - sellable-packing (frontend)

## Summary

Sales screens listed only finished goods, several item fields had no screen, packing had no settings for rules or labels, and the Departments tab was two plain tables. This PR offers OEM and Trading items for sale, adds the packing and compliance cards on the item, adds Rules & Labels, auto split, weight warning and label buttons, and rebuilds the Departments tab from the Stitch "Card Grid" screen. It builds, but the screens were not fully checked by clicking through.

**Countries are still typed as codes on purpose** - a fixed country list will be added later.

## What changed

| File | Change |
|---|---|
| `src/features/lookups/queries.ts`, `master-data/types.ts` | Item lookup `sellable` filter and new types. |
| `src/features/sales/quotations/quotation-lines-grid.tsx`, `sales-orders/use-order-currency.ts`, `components/use-supply-type-tax.ts`, `invoice-exceptions/direct-lots-card.tsx` | Use the sellable item list. |
| `src/components/import/import-items-menu.tsx` | Sales imports accept sellable types. |
| `src/features/sales/quotations/sellable-stock.tsx`, `sales-orders/sales-order-confirm-dialog.tsx` | Wording about stock. |
| `src/features/master-data/items/quick-add-fields.tsx` | Device class, sterile and licence fields, a Packing card with a live summary, a Country Registrations card. |
| `src/features/master-data/items/quick-add.ts`, `item-details.ts`, `view-fields.ts` | Form values and save payload for the new fields. New OEM and Trading items start with In Sales ticked. |
| `src/features/master-data/items/item-details-tab.tsx`, `item-create-page.tsx`, `queries.ts` | One Save or Create button saves the item and its registrations. |
| `src/features/master-data/items/country-registrations-fields.tsx` (new) | Registration rows inside the item form. |
| `src/features/master-data/items/country-registrations-editor.tsx` (removed) | Replaced by the fields above. |
| `src/features/settings/packing/rules-tab.tsx` (new) | Weight tolerance, label size and handling marks. |
| `src/features/settings/packing/packing-settings-page.tsx`, `src/routes/settings/packing.tsx` | Adds the tab. |
| `src/features/settings/packing/packing-record-modal.tsx`, `transporters-tab.tsx` | Transporter default service. |
| `src/features/sales/packing-lists/packing-boxes.ts` | Auto split, estimated weight and the warning rule. |
| `src/features/sales/packing-lists/packing-list-form-page.tsx`, `packing-box-card.tsx` | Auto Split button, default marks, estimate and warning. |
| `src/features/sales/packing-lists/packing-list-detail-page.tsx`, `packing-list-row-actions.tsx` | Address Labels and Box Labels buttons, verify follows the setting. |
| `src/features/sales/packing-lists/api.ts`, `queries.ts`, `types.ts` | Packing settings calls and new fields. |
| `src/features/purchase/controls/departments-tab.tsx` | Division cards that filter a departments table (shared `DataTable`). |
| `src/features/purchase/controls/department-dialogs.tsx` (new) | Add and edit dialogs for divisions and departments. |

## Why

Client sheets for item types, item master fields and packing settings, and the Stitch screen for the department settings (project `1842131401545290592`).

Needs the matching backend PR (`sellable-packing` backend).

## How

**Item screen**: registrations are part of the item form, so there is one save.

**Auto split**: fills boxes by each item's quantity per box in its preferred carton. Items without one go into one last box. It replaces the boxes on the form.

**Departments**: selecting a division card filters the table and pre-selects that division in Add Department.

## Decisions made

**Departments differ from the Stitch screen.** Dialogs replace the inline forms, our status dropdown replaces the three-dot menu, rename was added and the header count badge was left out.

**Compliance fields are not mandatory yet.** What must be required is still to be agreed.

## Notes

- Deploy together with the backend and run migration 122.
- Logo and printed fields on packing labels follow the existing Address Label and Box Label layouts.

## Next steps

- Division profit centre on items and sales lines, and the other division gaps.
- Fixed country list.

## Test plan

**Automated tests (no test suite in this repo):**
- [x] `npm run build`: passes
- [x] `eslint` on the changed folders: passes

**Manual checks (local):**
- [x] Auto split and weight warning helpers checked with sample numbers (boxes of 10, 10, 5; warns at 0.9 kg against 0.7 kg, not at 0.71 kg)
- [ ] Item cards and single Save on screen - not checked after the change
- [ ] Rules & Labels and packing list screens - not checked after the redesign
- [ ] Departments tab and its dialogs - not seen, the app asked for sign in
