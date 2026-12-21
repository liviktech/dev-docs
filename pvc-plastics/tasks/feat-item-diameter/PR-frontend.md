# 2026-12-17 - item-diameter (frontend)

## Summary

The app had no way to record or show the diameter of a finished good. This PR adds a Diameters master screen, a required diameter in the item popup, and a Diameter column on the items, sales, production and inventory screens and sales printouts. It also fixes the item popup showing "Create Item" while editing. The frontend builds, and nothing was checked in a browser.

## What changed

| File | Change |
|---|---|
| `src/features/items/pages/DiametersPage.tsx` (new) | Master screen with one field, diameter in mm |
| `src/utils/diameter.ts` (new) | Shows "110 mm", or a dash when there is none |
| `src/routes/AppRoutes.tsx`, `components/layout/Sidebar.tsx`, `config/appConfig.ts`, `features/auth/permissions.ts` | Route, menu and permissions for the new screen |
| `src/features/items/components/ItemCreateModal.tsx` | Required Diameter dropdown for finished goods. Title and button say Edit Item and Save Changes in edit mode |
| `src/features/items/components/ItemImportModal.tsx` | New last CSV column "Diameter (mm)" |
| `src/features/items/` (ItemsPage, api, types, index) | Diameter column, view detail and API calls |
| `src/features/sales/` | Diameter in item dropdowns, line tables and view modals |
| `src/components/commercial/DocumentPrintModal.tsx`, `features/purchase/components/PurchaseDocumentSheet.tsx` | Diameter column on sales printouts, hidden on purchase documents |
| `src/features/production/` | Diameter on work order and QC screens |
| `src/features/inventory/` | Diameter column on stock, movements and rejected stock, and a diameter filter in Record Opening Stock |
| `src/services/masterApi.ts` | Adds `diameterMm` to the item type |

## Why

Each pipe diameter is a separate item with its own rate and stock, so users need to choose it and see it wherever the item appears.

## How

**Dropdowns read the master**: only active diameters are offered, but an item keeps its own diameter even if that one is later deactivated.

**Column only when useful**: sales printouts show the column only when a line has a diameter.

## Notes

- Merge and deploy the backend `feat/item-diameter` changes and run its migration first.
- Users may need to sign out and in to see the Diameters menu.

## Test plan

**Automated tests (build only):**
- [x] `npm run build` (type check and bundle): passed, with the existing large chunk warning

**Manual checks (local):**
- [ ] Add a diameter, create a finished good with it, and edit it - not checked in a browser
- [ ] Open a quotation, sales order and work order and check the Diameter column - not checked in a browser
- [ ] Print a sales document and check the column layout - not checked in a browser
