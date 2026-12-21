# 2026-12-19 - pipe-spec-sales-wo-flow (frontend)

## Summary

Adds the Pipe Spec Mapping screen and simplified Finished Pipe / Raw Material item form, removes all Proforma Invoice pages and modals, adds quotation customer/admin approvals with advance recording and multi-quotation sales order creation, adds piece-based invoicing (`BillablePiecesModal`), removes the manual Finish Work Order button, and collapses multi-batch cells in invoice lines using `CodeList`.

## What changed

| File | Change |
|---|---|
| `src/features/items/pages/PipeSpecMappingPage.tsx` (new), `src/features/items/components/pipe-spec/` (new) | New Pipe Spec Mapping page and interactive DN x SDR chart editor with design factor `C` and OD/ovality overrides |
| `src/features/items/components/item-form/` (new), `src/features/items/pages/ItemsPage.tsx`, `api.ts`, `types.ts`, `index.ts`, `SimpleMasterPages.tsx` | Rebuilds Item creation/editing for Finished Pipe and Raw Material; deletes legacy `CategoriesPage.tsx`, `ItemAttributesTab.tsx`, `ItemCreateModal.tsx`, `ItemDetailsTab.tsx`, `ItemImportModal.tsx`, `ItemQualityTab.tsx`, `ItemSuppliersTab.tsx`, `ItemWorkflowBar.tsx`, and `itemFormState.ts` |
| `src/features/sales/pages/ProformaFormPage.tsx`, `ProformasPage.tsx`, `src/components/commercial/ProformaPrintModal.tsx`, `src/features/sales/components/ProformaModal.tsx`, `ProformaPrintPreviewModal.tsx`, `PartyApprovalModal.tsx` (deleted) | Removes Proforma Invoice UI, print modals, and party approval modal |
| `src/features/sales/components/AdvanceModal.tsx` (new), `QuotationPickerModal.tsx` (new), `BillablePiecesModal.tsx` (new), `SalesDocumentCharts.tsx` (new) | Adds advance payment modal, multi-quotation picker for creating a sales order, QC'd in-stock piece/coil picker for invoicing, and quotation/SO summary charts |
| `src/features/sales/pages/QuotationFormPage.tsx`, `QuotationsPage.tsx`, `SalesOrderFormPage.tsx`, `SalesOrdersPage.tsx`, `SalesInvoiceFormPage.tsx`, `SalesInvoicesPage.tsx`, `SalesQuotationModal.tsx`, `ConfirmSalesOrderModal.tsx`, `WorkOrderPickerModal.tsx`, `salesPrintMapper.ts`, `api.ts`, `types.ts` | Supports `pieces` alongside metres, quotation customer/admin approvals, multi-quotation SOs, SO advance recording, piece-based invoicing, and `CodeList` hover/click popover for `displayLots` in the invoice `Batch no.` column |
| `src/features/production/components/SalesOrderPickerModal.tsx` (new), `ApproveWorkOrderModal.tsx`, `ViewWorkOrderModal.tsx`, `WorkOrderTab.tsx`, `ProductionPage.tsx`, `ProductionQcPage.tsx`, `ProductionQcWorkOrderPage.tsx`, `ShiftEntryPage.tsx`, `WorkOrderDetailPage.tsx`, `api.ts`, `types.ts` | Creates work orders from confirmed SO lines, displays `soNumber` and pieces/metres, and removes the manual Finish Work Order button, confirmation dialog, and `finishWorkOrder` API call |
| `src/features/inventory/pages/StockTab.tsx`, `StockItemDetailModal.tsx`, `src/features/purchase/components/PurchaseLineItemModal.tsx`, `PurchaseOrderPage.tsx`, `PurchaseQuotationPage.tsx`, `src/features/dashboard/pages/DashboardPage.tsx` | Updates item/stock/purchase/dashboard screens for removed SDR filter and updated item/work-order fields |
| `src/routes/AppRoutes.tsx`, `src/components/layout/Sidebar.tsx`, `src/config/appConfig.ts`, `src/features/auth/permissions.ts`, `src/components/commercial/StatusBadge.tsx`, `src/components/shared/DocumentStepper.tsx`, `src/services/masterApi.ts` | Adds Pipe Spec route/nav/permissions, removes Proforma and SDR routes/nav/permissions, and updates status badges/stepper |

## Why

The frontend needed to match the new pipe engineering spec workflow, streamlined two-type item setup, proforma-free sales flow (quotation approvals, multi-quotation sales orders, piece-based invoicing), and automatic work order completion on QC stock movement.

## How

**Pipe spec & item form**: `PipeSpecMappingPage` edits Grade + PN mappings, design factor `C`, and DN x SDR overrides. `item-form/` scopes fields to Finished Pipe or Raw Material with automatic item naming.

**Sales flow**: `QuotationsPage` and `SalesOrdersPage` add summary charts (`SalesDocumentCharts`), quotation approval/advance actions, and `QuotationPickerModal` to combine multiple accepted quotations into one sales order. `SalesInvoiceFormPage` uses `BillablePiecesModal` to pick QC-completed pieces/coils and renders `displayLots` with `CodeList` (`variant="badge"`) so only the first batch shows with `+N` and hovers/clicks open the full list.

**Work order detail**: `WorkOrderDetailPage` removes the Finish Work Order button and confirmation state since work orders auto-complete in the backend when all batches move to stock in QC.

## Decisions made

**Reuse `CodeList` for invoice batch pills.** Replaced the stacked badge list in `SalesInvoiceFormPage` with `CodeList` (`variant="badge"`) to match `WorkOrderTab` and `LinkedDocLinks` rather than building a second popover component.

## Test plan

**Automated tests:**
- [x] `npm run typecheck` in `pvc-plastic-frontend`: passed with exit code 0
- [x] `npm run lint` in `pvc-plastic-frontend`: passed with 0 errors (127 pre-existing warnings)

**Manual checks (local):**
- [ ] Full browser walkthrough of Pipe Spec Mapping, Sales Invoice `CodeList` batch hover, and Work Order Detail without Finish button: not run in browser after final edits
