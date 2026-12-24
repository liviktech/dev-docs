# 2026-12-15 - erp-ui-modals-dropdowns (frontend)

## Summary

Standardized headers, filter bars, date pickers, searchable dropdowns, status badges, serial links, and modal-based detail views across the application.

## What changed

| File | Change |
|---|---|
| `src/components/ui/Dropdown.tsx` (new) | Reusable searchable dropdown with portal positioning and amber active/focus styling |
| `src/components/ui/DatePicker.tsx` (new) | Reusable single-date calendar popover with portal positioning |
| `src/components/ui/FormField.tsx` | Delegated `Select` to `Dropdown` and `Input type="date"` to `DatePicker` across the app |
| `src/components/shared/FilterBar.tsx` | Replaced native `<select>` with `Dropdown` and added `icon` support on tabs |
| `src/components/ui/Modal.tsx` | Portaled to `document.body` with blurred backdrop (`backdrop-blur-sm`) and compact header |
| `src/components/layout/Sidebar.tsx` | Enabled expanding multiple sidebar modules simultaneously |
| `src/components/shared/Loader.tsx` | Updated `fullHeight` to `flex-1 min-h-0 py-12` to prevent scrollbar flash |
| `src/components/shared/PageHeader.tsx` | Vertically centered Back button (`items-center`) |
| `src/components/shared/DataTable.tsx` | Styled `SerialLinkButton` as amber reference badge with no underline on hover |
| `src/components/commercial/StatusBadge.tsx` | Standardized status badge colors (`CLOSED` and `RECEIVED` as `success`, `PARTIALLY_PAID`/`PARTIAL` as `warning`, `QC_REJECTED` as `danger`) |
| `src/features/purchase/components/*Modal.tsx` (new) | Added `SupplierQuotationModal`, `PurchaseOrderModal`, `PurchaseBillModal`, `GoodsReceiptModal`, and `PurchaseReturnModal` |
| `src/features/sales/components/*Modal.tsx` (new) | Added `SalesQuotationModal`, `ProformaModal`, `SalesOrderModal`, and `DeliveryOrderModal` |
| `src/features/purchase/*`, `src/features/sales/*` | Wired detail modals, removed stale detail pages/routes and `DocumentStepper`, filtered Purchase items to `RAW_MATERIAL`, restricted `Cancel Payment` to `RECORDED`, and replaced hardcoded form defaults with placeholders |
| `src/features/accounts/*`, `admin/*`, `expenses/*`, `inventory/*`, `items/*`, `manufacturing/*`, `settings/*`, `dashboard/*` | Adopted `SlimPageHeader`, `FilterBar`, header `DateRangeFilter`, and normalized table cell font styling (`text-sm font-normal text-slate-950`) |
| `src/config/appConfig.ts` | Renamed `RFQs & Quotes` to `Quotations` |

## Verification

- `npm --prefix pvc-plastic-frontend run build` (`tsc -b && vite build`) passed with exit code `0`.
