# 2026-12-19 - pipe-spec-sales-wo-flow (backend)

## Summary

Rebuilds the item masters around Pipe Spec Mapping and finished-pipe vs. raw-material forms, removes proforma invoices so work orders link directly to sales orders, adds customer/admin quotation approvals with optional advances and multi-quotation sales orders, and updates work orders and invoicing to track both pieces and metres with automatic work order completion when all QC batches move to stock.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/044_remove_sdr_master.sql` (new) | Drops the SDR master dropdown and adds numeric `sdr` on `master.item` |
| `src/database/migrations/045_pipe_spec_mapping.sql` (new) | Adds `master.pipe_spec_map` and `master.pipe_size_chart` for Grade + PN to SDR and DN x SDR wall/weight cells |
| `src/database/migrations/046_pipe_spec_design_factor.sql` (new) | Adds MRS on `master.grade`, global design factor `C` on `master.pipe_spec_setting`, and per-mapping `design_factor` / `sdr_override` |
| `src/database/migrations/047_pipe_spec_od_ovality.sql` (new) | Adds `master.pipe_dn_spec` for per-DN OD max and ovality with overrides |
| `src/database/migrations/048_item_fg_rm_columns.sql`, `049_item_cleanup.sql`, `050_item_columns_catchup.sql` (new) | Adds finished-pipe and raw-material columns on `master.item` and drops unused legacy item columns, views, and workflow tables |
| `src/database/migrations/051_sales_line_pieces.sql` (new) | Adds `pieces` on quotation and sales order lines alongside `quantity` (metres) |
| `src/database/migrations/052_quotation_approval_advance_multi_so.sql` (new) | Adds customer/admin approval columns and optional advance on `sales.quotation`, plus `sales.sales_order_quotation` for multi-quotation sales orders |
| `src/database/migrations/053_remove_proforma.sql` (new) | Removes `proforma_invoice` links and points `production.work_order` directly at `sales.sales_order` |
| `src/database/migrations/054_work_order_sources.sql` (new) | Adds `production.work_order_source` so one product work order can serve multiple sales orders |
| `src/database/migrations/055_invoice_from_pieces.sql` (new) | Links `sales.sales_invoice_line` and `production.work_order_coil` to billed pieces/coils across sales orders |
| `src/modules/items/pipe-spec/` (new) | `pipe-spec.calc.ts`, `pipe-spec.service.ts`, and `pipe-spec.routes.ts` for SDR calculation, size chart generation, OD/ovality, and cell overrides |
| `src/modules/items/item/item-naming.ts` (new), `item.routes.ts`, `item.schema.ts`, `item.service.ts` | Replaces old item workflow and multi-tab item logic with finished-pipe / raw-material schemas and auto-naming; `item-workflow.ts` deleted |
| `src/modules/items/items.routes.ts`, `simple-masters.routes.ts`, `hsn-master.service.ts`, `uom.service.ts`, `master.routes.ts` | Mounts `/pipe-spec`, removes `/sdrs`, and reads `grade_id` / `brand_id` instead of dropped item columns |
| `src/shared/utils/item-spec-sql.ts` (new) | Shared SQL expressions for resolving SDR, wall min, and weight per metre from pipe specs |
| `src/modules/sales/proforma/` (deleted), `sales.routes.ts`, `src/database/seed.ts` | Removes proforma routes, service, and `PROFORMA` document sequence |
| `src/modules/sales/quotation/quotation.routes.ts`, `quotation.service.ts` | Adds customer approval (with optional advance), admin approval (`ACCEPTED`), and summary endpoint |
| `src/modules/sales/sales-order/sales-order.routes.ts`, `sales-order.service.ts` | Adds `from-quotations` multi-quotation SO creation, `/:id/advance` recording, `pieces` support, and summary endpoint |
| `src/modules/sales/sales-summary.service.ts` (new) | Summary counts and totals for quotations and sales orders |
| `src/modules/sales/sales-invoice/invoice-pieces.ts` (new), `sales-invoice.routes.ts`, `sales-invoice.service.ts` | Adds `/billable-pieces` and `/preview-pieces` to build invoices from QC'd in-stock pieces across work orders and sales orders |
| `src/modules/sales/delivery-order/delivery-order.service.ts`, `src/shared/finance/settlement.ts`, `party-settlement.ts` | Switches DO queries from proforma to `sales_order` and allocates SO advances proportionally across multi-order invoices |
| `src/modules/production/work-order-sources.ts` (new), `work-order.service.ts`, `production.routes.ts`, `production.service.ts`, `shift-entry.service.ts` | Adds work order candidate listing and creation from SO lines, tracks pieces and metres, removes manual `POST /work-orders/:id/finish`, and auto-completes work orders when all batches move to stock and no drafts or open downtimes remain |
| `src/modules/inventory/`, `src/modules/purchase/`, `src/modules/dashboard/dashboard.service.ts`, `src/modules/settings/settings.routes.ts` | Updates queries for cleaned-up item columns, removes shelf-life check on removed item column, and reads work order customers via `work_order_source` |
| `src/shared/constants/permissions.ts`, `feature-registry.ts` | Replaces `MASTER_DATA.SDR` with `MASTER_DATA.PIPE_SPEC` and removes `PROFORMA` permissions/features |

## Why

Items needed standardized pipe engineering specs (MRS, PN, design factor C, SDR, DN wall thickness, OD, ovality, weight/m) instead of free-form dropdowns. On the commercial and production side, proforma invoices added an extra manual step before work orders, and coil/pipe orders needed both pieces and metres tracked cleanly from quotation through work order, QC, and invoicing.

## How

**Pipe spec mapping**: `pipe-spec.calc.ts` computes SDR from Grade MRS, Pressure Nominal, and design factor `C`, snaps to standard SDRs, and derives wall thickness, OD max, ovality, and weight per metre per DN with optional per-cell overrides.

**Quotation to Sales Order**: Quotations move through customer approval (recording an optional advance receipt) and admin approval (`ACCEPTED`), and one sales order can combine multiple accepted quotations via `sales.sales_order_quotation`.

**Work orders and auto-completion**: Work orders are created from confirmed sales order lines (`production.work_order_source`), storing ordered metres on `work_order_line.quantity` while shift entries count pieces. `checkFinishable` verifies both `produced === targets.pieces` and `producedMetres` matching `targets.metres` (from `work_order_coil.length_m` for coils or `produced_qty * lengthPerPipeM` for pipes). `completeIfAllInStock` runs when QC moves a batch to stock, when an open downtime is closed, or when a remaining draft/non-run shift entry is cleared.

**Piece-based invoicing**: `invoice-pieces.ts` lists QC-completed in-stock pieces and coils per customer, previews tax/totals across sales orders, and marks billed coils/pieces on invoice creation.

## Decisions made

**Remove SDR simple master and proforma module.** Replaced both with pipe spec mapping and direct SO-to-work-order flow rather than maintaining parallel legacy paths.

**Remove manual Finish Work Order endpoint.** Work orders complete automatically once all batches are moved to stock in QC and no drafts or open downtimes remain, preventing premature completion before QC.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit` in `pvc-plastic-backend`: passed with exit code 0

**Manual checks (local):**
- [x] `npm run complete-stocked-orders` in `pvc-plastic-backend`: checked `WO260001` (coil work order with 10 coils / 1000 m moved to stock in QC) and transitioned it to `COMPLETED`
- [ ] Full end-to-end API smoke test across quotation, multi-SO, pipe spec, and piece-based invoicing: not run in this session
