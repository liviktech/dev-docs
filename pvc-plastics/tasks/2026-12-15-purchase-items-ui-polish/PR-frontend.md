# 2026-12-15 - purchase-items-ui-polish (frontend)

## Summary

Standardized the Purchase module, Suppliers, and Items listing pages with reusable `SlimPageHeader`, `FilterBar`, and `DateRangeFilter` components, fixed RFQ comparison behavior to compare without auto-accepting, and updated the Items page with a `Colour` field, inline `Status` toggle, `DetailModal` view, and permanent `Delete` action.

## What changed

| File | Change |
|---|---|
| `src/components/shared/FilterBar.tsx` (new) | Reusable horizontal filter bar with segmented status tabs on the left and search/dropdowns on the right |
| `src/components/shared/SlimPageHeader.tsx` (new) | Compact single-row page header without description/subtitle |
| `src/components/shared/DateRangeFilter.tsx` | Replaced inline date inputs with a dual-month popover date range picker and `getThisMonthDateRange()` helper |
| `src/components/shared/DataTable.tsx` | Added empty-state row inside `<TableBody>` so table headers remain visible when there are 0 records |
| `src/components/commercial/PartyMasterView.tsx` | Updated Suppliers/Parties page to use `SlimPageHeader` and `FilterBar` |
| `src/features/purchase/pages/RfqsPage.tsx` | Added `Clone RFQ` row action, separated `PO` column, removed `#` from header, and adopted `SlimPageHeader`, `FilterBar`, and header `DateRangeFilter` |
| `src/features/purchase/pages/RfqDetailPage.tsx` | Removed duplicate header `Compare`/`Clone` buttons, placed `Compare` in `FilterBar`, changed `Compare` to fetch comparison only, and redesigned the comparison table sorted lowest-to-highest with manual supplier selection |
| `src/features/purchase/pages/PurchaseOrdersPage.tsx` | Adopted `SlimPageHeader`, `FilterBar`, header `DateRangeFilter`, and removed `#` from `PO` column |
| `src/features/purchase/pages/GoodsReceiptsPage.tsx` | Adopted `SlimPageHeader`, `FilterBar`, header `DateRangeFilter`, and removed `#` from `GRN` column |
| `src/features/purchase/pages/PurchaseBillsPage.tsx` | Adopted `SlimPageHeader`, `FilterBar`, header `DateRangeFilter`, and removed `#` from `Bill` column |
| `src/features/purchase/pages/PurchasePaymentsPage.tsx` | Removed `By Purchase Order` view-mode toggle, adopted `SlimPageHeader`, `FilterBar`, header `DateRangeFilter`, and removed `#` from `Payment` column |
| `src/features/purchase/pages/PurchaseReturnsPage.tsx` | Adopted `SlimPageHeader`, `FilterBar`, header `DateRangeFilter`, and removed `#` from `Return` column |
| `src/features/items/types.ts` | Added `colour` and removed `productRefCode` and `categoryId`/`categoryName` from `ItemSummary` |
| `src/features/items/api.ts` | Added `itemsApi.delete(id)` |
| `src/features/items/components/ItemCreateModal.tsx` | Added optional `Colour` input, hid `SKU Code`, and added `editItem` support for editing items in-modal |
| `src/features/items/components/ItemDetailsTab.tsx` | Removed `item.productRefCode` reference |
| `src/features/items/components/itemFormState.ts` | Removed `d.productRefCode` reference |
| `src/features/items/pages/ItemsPage.tsx` | Removed `Product Ref`, `Category`, and `Approval` columns; added `Colour` and `Item Type` (`Raw Material` / `Finished Goods`); renamed `Active` to `Status` with inline toggle; opened `DetailModal` on row/SKU click; added `Delete` confirmation |
| `src/features/items/index.ts` | Removed `ItemDetailPage` export |
| `src/routes/AppRoutes.tsx` | Removed `/items/:itemId`, `/items/:itemId/edit`, and replaced Purchase/Sales detail routes with modals |
| `src/components/ui/Dropdown.tsx` (new) | Reusable searchable dropdown with portal positioning and amber active/focus styling |
| `src/components/ui/DatePicker.tsx` (new) | Reusable single-date calendar popover with portal positioning |
| `src/components/ui/FormField.tsx` | Delegated `Select` to `Dropdown` and `Input type="date"` to `DatePicker` across the app |
| `src/components/ui/Modal.tsx` | Portaled to `document.body` with blurred backdrop (`backdrop-blur-sm`) and compact header |
| `src/components/layout/Sidebar.tsx` | Enabled expanding multiple sidebar modules simultaneously |
| `src/components/shared/Loader.tsx` | Updated `fullHeight` to `flex-1 min-h-0 py-12` to prevent scrollbar flash |
| `src/components/commercial/StatusBadge.tsx` | Standardized status badge colors (`CLOSED` and `RECEIVED` as `success`, `PARTIALLY_PAID`/`PARTIAL` as `warning`, `QC_REJECTED` as `danger`) |
| `src/features/purchase/components/*Modal.tsx` (new) | Added `SupplierQuotationModal`, `PurchaseOrderModal`, `PurchaseBillModal`, `GoodsReceiptModal`, and `PurchaseReturnModal` |
| `src/features/sales/components/*Modal.tsx` (new) | Added `SalesQuotationModal`, `ProformaModal`, `SalesOrderModal`, and `DeliveryOrderModal` |
| `src/features/accounts/*`, `admin/*`, `expenses/*`, `inventory/*`, `items/*`, `manufacturing/*`, `settings/*`, `dashboard/*` | Adopted `SlimPageHeader`, `FilterBar`, header `DateRangeFilter`, and normalized table cell font styling (`text-sm font-normal text-slate-950`) |
| `src/features/items/pages/ItemDetailPage.tsx` (deleted) | Removed standalone item detail/edit page |

## Why

To make listing headers, filter bars, and date range pickers consistent across Purchase and Suppliers, allow manual supplier selection in RFQ comparison, and simplify Item Master management into modal-based view/edit/delete flows.

## How

**Shared `FilterBar` and `SlimPageHeader`**: Built `FilterBar` with `bg-brand-primary` active tabs on the left and `ml-auto` search/dropdowns on the right, and `SlimPageHeader` with `px-4 py-2.5` and `size="md"` action buttons.

**`DateRangeFilter` default**: Added `getThisMonthDateRange()` so Purchase listing pages initialize with the current month selected.

**RFQ Comparison**: `RfqDetailPage` calls `rfqApi.comparison(detail.id)` instead of `rfqApi.compare(detail.id)` so comparing does not auto-accept or auto-reject quotations.

## Test plan

**Automated tests:**
- [x] `npm --prefix pvc-plastic-frontend run build` (`tsc -b && vite build`): passed with exit code `0`.

**Manual checks (local):**
- [ ] Verify Purchase listing pages, RFQ comparison, and Items page create/edit/view/status-toggle/delete flows in the browser.
