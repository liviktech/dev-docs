# 2026-12-22 - item-country-checks (frontend)

**Companion PR**: `eyegen-tool-backend` - `<backend PR link>` (country table, migration 131, seed and two endpoints). Merge and deploy the backend first. The country fields load from it.

## Summary

Country fields had no codes and item country registrations took a typed code, so the two could drift apart, and nothing warned about selling an unregistered item abroad. This PR shows Country Code and Country as a linked pair loaded from the server, warns on proforma and invoice screens, shows what each Device Class means and makes Quantity Per Box mandatory for FG and OEM items. It builds and the changed files lint clean. No screen was tried in the running app.

**The warning does not block saving on purpose** - existing items may have no registrations entered.

## What changed

| File | Change |
|---|---|
| `src/features/lookups/country-fields.tsx` (new) | Country Code and Country pair. Picking one fills the other |
| `src/features/lookups/api.ts`, `queries.ts`, `types.ts`, `src/lib/query-keys.ts` | Country list lookup |
| `src/features/party/party-fields.tsx`, `address-dialog/address-form-panel.tsx` | Customer and supplier addresses use the pair |
| `src/features/party/constants.ts` | Fixed list of 38 countries removed |
| `src/features/master-data/company-profile/country-state-fields.tsx` | Uses the pair |
| `src/features/master-data/items/country-registrations-fields.tsx` | Picks the country instead of typing a code. India is not offered |
| `src/features/sales/components/registration-warning.tsx` (new) | Warning for items not registered, or expired, in the ship-to country |
| `src/features/sales/proforma-invoices/proforma-invoice-form-page.tsx`, `proforma-invoice-detail-page.tsx` | Show the warning |
| `src/features/sales/invoices/invoice-form-fields.tsx`, `invoice-view-page.tsx` | Show the warning |
| `src/features/master-data/items/view-fields.ts` | Device Class options with meanings, for example "A - Low Risk" |
| `src/features/master-data/items/quick-add-fields.tsx` | Device Class meanings, star on Quantity Per Box, clearer Packing description |
| `src/features/master-data/items/quick-add.ts` | Quantity Per Box required for FG and OEM, "Country is required" message |

## Why

Registrations only help if the app can match them to where the goods go. A blank Quantity Per Box also printed one box label per unit.

## How

**Country pair**: one component for every country field. A saved value that is not in the list stays shown and is not cleared.

**Warning**: uses the ship-to country, or the billing country when there is no ship-to address. Nothing shows for India or a cancelled invoice. The proforma detail page shows it only while the proforma is issued.

**Quantity Per Box**: enter 1 for an item that ships one per box.

## Decisions made

**Warn, do not block.** Chosen over blocking so current exports are not stopped.

## Notes

- Addresses now offer only the 10 seeded countries (before, 38).
- Existing FG and OEM items with a blank Quantity Per Box ask for it on their next save.
- Old documents without a saved customer copy need the customer view right for the warning to show.
- Quotation, sales order and delivery screens do not show the warning.

## Next steps

- Add the warning to sales orders if the client wants it earlier.

## Test plan

**Automated tests (no test files):**
- [x] `npx tsc -p tsconfig.app.json --noEmit`: passed
- [x] `npx eslint` on the changed files: passed
- [x] `npx vite build`: passed

**Manual checks (local):**
- [ ] Country fields on customer, supplier, company and item screens - not tried, needs the migration and seed
- [ ] Warning on proforma and invoice with a Thailand ship-to - not tried
- [ ] Quantity Per Box and Device Class on the item screen - not tried
