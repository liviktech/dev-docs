# 2026-12-21 - pipe-spec-and-quick-add (frontend)

## Summary

Added Quick Add (`+`) support to `Dropdown` and `Select`, wired Quick Add modals/pages across Items, Pipe Spec Mapping, Inventory Opening Stock, Sales, and Purchase screens, implemented SDR deletion & regeneration with dependency preview/migration in `MappingCard`, and standardized Step 1 and Production Setup row actions to use `RowActionsMenu`.

## What changed

| File | Change |
|---|---|
| `src/components/ui/Dropdown.tsx` | Added `onAddNew`, `addNewLabel`, and `highlightAddNew` props to render a sticky `+ Add ...` action at the bottom of the dropdown popover. |
| `src/components/ui/FormField.tsx` | Forwarded `onAddNew`, `addNewLabel`, and `highlightAddNew` props through `<Select>`. |
| `src/components/shared/QuickAddMasterModal.tsx` (new) | Reusable lightweight modal for 1-field and 2-field master creation with `e.stopPropagation()` on submit. |
| `src/features/items/pages/SimpleMasterPages.tsx` | Exported `GradeFormModal`, `PressureClassFormModal`, `SupplyFormModal`, `ColourFormModal`, and `TaxProfileFormModal` reusing the exact master page configs. |
| `src/features/items/components/item-form/fields.tsx` | Added `onAddTaxProfile` prop to `HsnTaxFields` and wired it to the Tax profile `<Select>`. |
| `src/features/items/components/item-form/FinishedPipeForm.tsx` | Converted `Form` (`supplyFormId`) from `PillGroup` to `<Select>` and wired Quick Add (`+`) for Grade, PN, Size DN, Form, Tax profile, and Sales ledger (`LedgerFormDialog`). |
| `src/features/items/components/item-form/RawMaterialForm.tsx` | Converted `Material type` (`brandId`) from `PillGroup` to `<Select>` and wired Quick Add (`+`) for Material type, Colour (`ColourFormModal`), Preferred supplier (`/purchase/suppliers/new`), Tax profile (`TaxProfileFormModal`), and Purchase ledger (`LedgerFormDialog`). |
| `src/features/items/api.ts` | Added `previewMappingDelete` and `deleteAndRegenerateMapping` to `pipeSpecApi`. |
| `src/features/items/components/pipe-spec/MappingCard.tsx` | Added editable MRS (MPa) and read-only Calculated SDR in the mapping modal; replaced inline row actions with `RowActionsMenu` kebab menu; added Delete & Regenerate confirmation modal with Old vs New SDR preview, editable C/SDR, affected items table, and Keep vs Update Existing Items options; wired `GradeFormModal` and `PressureClassFormModal`. |
| `src/features/items/components/pipe-spec/SizeChartCard.tsx` | Added DN (mm) dropdown and read-only SDR indicator in the Size Chart cell and OD/ovality modals. |
| `src/features/inventory/components/OpeningStockModal.tsx` | Wired `+ Add Item` (`ItemFormModal`) and `+ Add Warehouse Location` (`LocationModal`). |
| `src/features/production/pages/ProductionSetupPage.tsx` | Replaced inline row action buttons with `RowActionsMenu` kebab menu in both master and recipe tables. |
| `src/features/admin/VehiclesMasterPage.tsx` & `DriversMasterPage.tsx` | Exported `VehicleFormModal` and `DriverFormModal` for inline Quick Add. |
| `src/features/sales/pages/DispatchFormPage.tsx` | Removed `Manual` checkboxes for Registered Vehicle and Registered Driver; wired `+ Add Vehicle` (`VehicleFormModal`) and `+ Add Driver` (`DriverFormModal`). |
| `src/features/sales/pages/QuotationFormPage.tsx` & `SalesOrderFormPage.tsx` | Wired `+ Add Customer` (`/sales/customers/new`) and `+ Add Item` (`ItemFormModal`). |
| `src/components/finance/SettlementForm.tsx` | Wired `+ Add Customer` / `+ Add Supplier` on the party `<Select>`. |
| `src/features/purchase/components/PurchaseLineItemModal.tsx` | Wired `+ Add Item` (`ItemFormModal`) for Purchase Quotations and Purchase Orders. |
| `src/features/purchase/pages/PurchaseOrderPage.tsx` | Wired `+ Add Supplier` (`/purchase/suppliers/new`). |
| `src/features/purchase/pages/PurchaseBillFormPage.tsx` | Wired `+ Add Supplier` (`/purchase/suppliers/new`) and `+ Add Item` (`ItemFormModal`). |

## Why

Users creating items, quotations, orders, dispatches, or opening stock previously had to leave their current workflow to create missing master records. Additionally, Pipe Spec Mapping needed safe SDR archiving/regeneration with item-level dependency preview and auditability.

## How

- **Quick Add (`+`)**: `Dropdown` renders a sticky bottom action button inside its portal popover. Wherever a master modal already existed (`SimpleMasterPages`, `LocationModal`, `ItemFormModal`, `LedgerFormDialog`, `VehicleFormModal`, `DriverFormModal`), it is opened directly on the page; full-page party masters open `/sales/customers/new` or `/purchase/suppliers/new`.
- **SDR Delete & Regenerate**: `MappingCard` previews affected `FG` items and lets users choose between archiving while keeping existing items unchanged or migrating selected items to the new SDR.

## Test plan

**Automated tests:**
- [x] `npm run build` (`tsc -b && vite build`): passed with 0 errors.

**Manual checks (local):**
- [x] Verified `PipeSpecMappingPage`, `ItemFormModal`, `OpeningStockModal`, `DispatchFormPage`, `QuotationFormPage`, `SalesOrderFormPage`, `PurchaseOrderPage`, `PurchaseBillFormPage`, and `ProductionSetupPage` in the browser.
