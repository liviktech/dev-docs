# 2026-12-17 - list-screen-improvements (frontend)

## Summary

List screens were not consistent: many had no Created At column, row actions showed as icons on some rows and as a menu on others, related document numbers took up a lot of space, and invoices had no quick preview. This PR fixes those across Sales, Purchase, Production, Inventory, Master and Administration, adds a clearer work order progress view, and fixes the State field defaulting to Maharashtra on new suppliers and customers. The build and lint were run.

## What changed

| File | Change |
|---|---|
| `src/components/shared/createdAtColumn.tsx` (new) | One shared Created At column for list tables |
| `src/components/shared/CodeList.tsx` (new) | Shows the first number with "+N", and opens the full list on click or hover |
| `src/components/shared/PageSizeSelect.tsx` (new) | Small rows per page dropdown for table footers |
| `src/components/shared/RecordViewModal.tsx` (new) | Read only view popup for master records |
| `src/features/production/progress.ts` (new) | Works out produced and moved to QC counts for a work order |
| `src/features/production/components/WorkOrderProgress.tsx` (new) | Progress cell and the popup with one bar per shift entry |
| `src/components/shared/RowActionsMenu.tsx` | All row actions are now in the three dot menu. Added a `preview` button that stays outside the menu |
| `src/components/shared/Pagination.tsx` | Uses `PageSizeSelect`. Page sizes are now 5, 10, 15, 20, 25 |
| `src/components/shared/LinkedDocLinks.tsx` | Uses `CodeList` |
| `src/utils/formatters.ts` | Added `formatCreatedAt` (for example 17/12/2026, 03:41 pm) |
| `src/components/commercial/PartyFormPage.tsx` | State starts empty with a "Select state" option |
| `src/components/commercial/PartyMasterView.tsx` | Uses the shared Created At column |
| `src/features/sales/pages/{Quotations,Proformas,SalesOrders,DeliveryOrders,SalesInvoices,SalesReceipts}Page.tsx` | Created At column. Proformas and Sales Invoices also get the preview button, and the "Print Tax Invoice" menu item is replaced by it |
| `src/features/purchase/pages/{Rfqs,PurchaseOrders,GoodsReceipts,PurchaseBills,PurchasePayments,PurchaseReturns}Page.tsx` | Created At column. Purchase Bills also gets the preview button |
| `src/features/sales/components/ProformaModal.tsx`, `src/features/purchase/components/PurchaseBillModal.tsx` | New `printOnly` option to open just the print preview |
| `src/features/inventory/pages/{InventoryStock,RejectedStock,InventoryLocations}Page.tsx` | Created At column |
| `src/features/inventory/pages/InventoryMovementsPage.tsx` | "Moved At" is now "Created At" in the shared format |
| `src/features/inventory/components/StockItemDetailModal.tsx` | Created At column in the lot table |
| `src/features/items/pages/{Uoms,Categories,Brands,Diameters,HsnMaster}Page.tsx` | Created At column, plus a View action that opens `RecordViewModal` |
| `src/features/items/pages/ItemsPage.tsx` | Created At column and View action. Raw Materials tab hides Diameter, Finished Goods tab hides Raw Material Type |
| `src/features/admin/{Users,Roles}Page.tsx`, `src/features/employees/EmployeeDirectoryTab.tsx` | Created At column |
| `src/features/production/components/WorkOrderTab.tsx` | Batch numbers use the expandable list. New Progress column on In Progress and Completed |
| `src/features/production/pages/ProductionQcPage.tsx` | Created At column, with Actions kept as the last column |
| `src/features/{sales,purchase,inventory,production}/types.ts` | Added the `createdAt` and `sentToQcQuantity` fields |

## Why

To make the list screens look and behave the same way, so users can see when a record was made, preview an invoice in one click, and follow how far a work order has moved.

## How

**Shared pieces first**: The column, code list, page size dropdown and view popup are each one component, so the pages only add a line or two.

**Preview button**: `RowActionsMenu` takes a `preview` prop and draws it as its own icon next to the menu. It opens the same print preview the detail popup uses.

**Work order progress**: There are two stages, Production and Moved to QC, both counted in pieces. A work order with more than one product, or with no shift entries, is treated as sent to QC in full once it is completed.

## Decisions made

**All row actions go in the menu.** Before, one or two actions showed as icons. Now every page using `RowActionsMenu` shows the same three dot menu, including Accounts, Expenses and Employees.

**Batch numbers are underlined text, not badges.** They do not open anything, so they should not look like document links.

**The Items view popup still shows both Diameter and Raw Material Type.** Only the table columns are hidden by tab.

**Tables with their own action buttons are not included on purpose**, because they do not use `RowActionsMenu`.

## Notes

- This needs the matching backend branch `feat/list-screen-improvements` for the inventory and QC Created At values and for the moved to QC count.

## Test plan

**Automated tests:**
- [x] `npm run build` (`tsc -b && vite build`): passed.
- [x] `npm run lint`: exits with code 0, with React hook warnings.
