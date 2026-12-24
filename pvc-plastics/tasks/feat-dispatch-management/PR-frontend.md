# 2026-12-21 - dispatch-management (frontend)

## Summary

Implemented the single-page Dispatch Management workflow under Sales (`DispatchesPage`, `DispatchFormPage`, `DispatchDetailModal`, `DispatchDocumentPreviewModal`), added `VehiclesMasterPage` and `DriversMasterPage` under Administration > System, connected Purchase Return dispatch to `/sales/dispatches/new`, split Sales Orders `Open` tab into `Draft` and `Confirmed`, and removed the legacy Delivery Order pages.

## What changed

| File | Change |
|---|---|
| `src/features/sales/pages/DispatchesPage.tsx` (new) | All Dispatches listing with KPI cards, stage tabs (`Draft`, `Pending`, `Dispatched`, `Delivered`, `Cancelled`, `All`) defaulting to `Draft`, type filter `<Dropdown>`, `CodeList` `+N` popovers for Customer and clickable Invoices/Refs, split Vehicle/Driver columns, and `RowActionsMenu` kebab actions. |
| `src/features/sales/pages/DispatchFormPage.tsx` (new) | Single-page Create/Edit Dispatch with two-column layout: collapsible sections (1. Source & Details for Sales Invoice, Finished Goods, Raw Material, Purchase Return; 2. Items Going Out; 3. Vehicle, Driver & Freight with `<Dropdown>` selectors; 4. Inline Gate Pass; 5. Inline E-Way Bill with Individual/Consolidated mode) and sticky Dispatch Summary with validation warnings and disabled-button tooltips. |
| `src/features/sales/components/DispatchDetailModal.tsx` (new) | View modal with 3-column metadata/vehicle/totals cards, dispatched items table, lifecycle actions (`Confirm Dispatch`, `Mark Dispatched`, `Mark Delivered`, `Cancel Dispatch`), and document preview triggers. |
| `src/features/sales/components/DispatchDocumentPreviewModal.tsx` (new) | Printable A4 monochrome preview and PDF download for Material Outward Gate Pass, Individual GST E-Way Bill (Form EWB-01) with real `qrcode` rendering and multi-EWB switcher, and Consolidated E-Way Bill (Form EWB-02). |
| `src/features/admin/VehiclesMasterPage.tsx` (new) | Full-height master table and add/edit modal for company and external vehicles under Administration > System. |
| `src/features/admin/DriversMasterPage.tsx` (new) | Full-height master table and add/edit modal for registered drivers under Administration > System. |
| `src/features/sales/pages/DeliveryOrdersPage.tsx`, `DeliveryOrderFormPage.tsx`, `DeliveryOrderModal.tsx`, `DispatchTransportModal.tsx` (deleted) | Removed legacy Delivery Order pages and modals. |
| `src/features/sales/types.ts` | Added Dispatch, Vehicle, Driver, Transporter, EligibleInvoice, EligiblePurchaseReturn, and E-Way Bill evaluation types. |
| `src/features/sales/api.ts` | Added `dispatchApi` methods for dispatches, eligible invoices/returns, stock lots, vehicles, drivers, transporters, Gate Pass, and E-Way Bill. |
| `src/features/sales/index.ts` | Replaced Delivery Order exports with `DispatchesPage` and `DispatchFormPage`. |
| `src/features/sales/pages/SalesOrdersPage.tsx` | Updated `FilterBar` tabs to `Draft`, `Confirmed`, `Invoiced`, `Delivered`, `Cancelled`, `All` defaulting to `Draft`. |
| `src/features/sales/pages/SalesInvoicesPage.tsx` & `SalesInvoiceDetailPage.tsx` | Updated `Create Delivery Order` buttons to navigate to `/sales/dispatches/new` using `PERMISSIONS.SALES.DISPATCH.CREATE`. |
| `src/features/purchase/pages/PurchaseReturnsPage.tsx` | Updated `Dispatch Return` action to navigate to `/sales/dispatches/new?purchaseReturnId=<id>`. |
| `src/features/admin/index.ts` | Exported `VehiclesMasterPage` and `DriversMasterPage`. |
| `src/features/auth/permissions.ts` | Replaced `SALES.DO.*` with `SALES.DISPATCH.*`. |
| `src/components/commercial/StatusBadge.tsx` | Added `PENDING_DOCUMENTS` and `READY_FOR_DISPATCH` badge mappings. |
| `src/components/layout/Sidebar.tsx` | Updated `PATH_TO_PAGE` mapping from `/sales/delivery-orders` to `/sales/dispatches`. |
| `src/config/appConfig.ts` | Replaced `Delivery Orders` with `Dispatch` under Sales, and added `Vehicles` and `Drivers` under Administration > System. |
| `src/routes/AppRoutes.tsx` | Added `/sales/dispatches/*`, `/admin/vehicles`, `/admin/drivers` routes and redirected `/sales/delivery-orders/*` to `/sales/dispatches`. |

## Why

The previous Delivery Order flow required navigating multiple screens and modals and did not support multi-customer trips, non-invoice inventory dispatches, purchase return dispatches, or inline Gate Pass and E-Way Bill generation. Consolidating everything into a single-page dispatch screen aligned with the application's light/dark theme tokens speeds up dispatch operations and keeps compliance documents tied to the physical trip.

## How

**Single-page workflow**: `DispatchFormPage` keeps all 5 form sections on one screen with a sticky right-hand summary. `Generate Gate Pass` and `Generate E-Way Bill` stay disabled with hover tooltips explaining missing fields (`vehicle`, `driver`, `distance`, `items`, or already generated).

**Theme & reusable UI**: All dispatch and master pages use `theme.css` tokens (`brand-primary`, `brand-accent-soft`, `app-surface`, `app-border`), shared `Dropdown`, `CodeList` (`+N` popover with clickable invoice previews), `RowActionsMenu`, `DataTable` pagination, and `StatusToggle`.

**Document printing & QR**: `DispatchDocumentPreviewModal` generates scannable QR codes via `qrcode` and renders separate A4 sheets for Gate Pass, Individual E-Way Bill, and Consolidated E-Way Bill, with browser print and `jspdf` + `html2canvas-pro` PDF export.

## Decisions made

**Defaulted `DispatchesPage` and `SalesOrdersPage` to the `Draft` tab.** Matched the rest of the ERP's list pages (`QuotationsPage`, `SalesInvoicesPage`, `PurchaseOrdersPage`, etc.) so operational screens open on actionable draft items first.

**Placed `Vehicles` and `Drivers` under Administration > System.** Kept item/pipe specifications separate under Master Data while grouping fleet and driver setup alongside Users, Roles, Employees, and Designations.

## Test plan

**Automated tests:**
- [x] `npm run typecheck` (`tsc -b --noEmit`): passed with 0 errors.
- [x] `npm run build` (`tsc -b && vite build`): passed with 0 errors.

**Manual checks (local):**
- [x] Verified `/sales/dispatches`, `/sales/dispatches/new`, `/admin/vehicles`, `/admin/drivers`, and E-Way Bill / Gate Pass A4 preview with QR code in the browser.
- [ ] Full manual QA pass across multi-customer consolidated E-Way Bill, partial invoice dispatch, and purchase return dispatch cancellation.
