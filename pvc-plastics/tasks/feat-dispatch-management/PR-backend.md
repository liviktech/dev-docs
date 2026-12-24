# 2026-12-21 - dispatch-management (backend)

## Summary

Replaced the legacy Delivery Order workflow with a unified Dispatch Management module under Sales (`sales.dispatch`). A single dispatch now supports multiple customers, invoices, and delivery destinations in one vehicle trip, plus direct Finished Goods, Raw Material, and Purchase Return dispatches, vehicle/driver/transporter masters, inline Gate Pass generation, and individual or consolidated GST E-Way Bill generation.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/059_dispatch_management.sql` (new) | Adds `master.vehicle`, `master.driver`, `master.transporter`, `sales.dispatch`, `sales.dispatch_consignment`, `sales.dispatch_item`, `sales.dispatch_document`, and `DSP`/`DC`/`GP` sequences. |
| `src/database/migrations/060_drop_delivery_orders.sql` (new) | Drops legacy `sales.delivery_order_line`, `sales.delivery_order_sales_order`, `sales.delivery_order`, and removes the `DO` sequence. |
| `src/database/migrations/061_dispatch_purchase_return.sql` (new) | Adds `PURCHASE_RETURN` to `sales.dispatch.dispatch_source` and links `purchase_return_id` / `purchase_return_line_id` on dispatch consignments and items. |
| `src/modules/sales/dispatch/dispatch.schema.ts` (new) | Zod validation schemas for dispatch creation/updates, Gate Pass, E-Way Bill, and vehicle/driver/transporter masters. |
| `src/modules/sales/dispatch/dispatch.service.ts` (new) | Business logic for eligible invoices, eligible purchase returns, FG/RM stock lots, vehicle/driver/transporter CRUD, lifecycle transitions, stock deduction on `Mark Dispatched`, stock reversal on cancel, Gate Pass generation, and GST E-Way Bill evaluation/generation. |
| `src/modules/sales/dispatch/dispatch.routes.ts` (new) | Express router mounted at `/api/v1/sales/dispatches` with RBAC permission checks, including `MANUAL_VEHICLE` enforcement. |
| `src/modules/sales/delivery-order/*` (deleted) | Removed legacy `delivery-order.routes.ts` and `delivery-order.service.ts`. |
| `src/modules/sales/sales.routes.ts` | Unmounted `/delivery-orders` and mounted `/dispatches`. |
| `src/modules/sales/sales-order/sales-order.routes.ts` | Added `DRAFT` and `CONFIRMED` to `flowStatus` query validation. |
| `src/modules/sales/sales-order/sales-order.service.ts` | Split `OPEN` flow status into `DRAFT` and `CONFIRMED`, and pointed order delivery progress and open-dispatch checks to `sales.dispatch`. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Updated `hasDeliveryChallan` and `canDeliver` to query `sales.dispatch_consignment` and `sales.dispatch_item`. |
| `src/modules/gst/gst.service.ts` | Updated `dispatchedDeliveryOf` to check `sales.dispatch_consignment` and `sales.dispatch` (`DISPATCHED` / `DELIVERED`). |
| `src/modules/inventory/inventory-movement/inventory-movement.service.ts` | Joined `sales.dispatch` on `DISPATCH` and `DISPATCH_CANCEL` movements instead of `sales.delivery_order`. |
| `src/modules/dashboard/dashboard.service.ts` | Updated `pendingDispatches` count to query `sales.dispatch` in `DRAFT`, `PENDING_DOCUMENTS`, or `READY_FOR_DISPATCH`. |
| `src/modules/settings/settings.routes.ts` | Replaced `DO` number format sequence with `DSP` and `DC`. |
| `src/shared/constants/permissions.ts` | Replaced `SALES.DO.*` permissions with `SALES.DISPATCH.*` (`VIEW`, `CREATE`, `EDIT`, `CONFIRM`, `DISPATCH`, `DELIVER`, `CANCEL`, `MANUAL_VEHICLE`). |
| `src/shared/constants/feature-registry.ts` | Replaced `sales.delivery_orders` with `sales.dispatches` and updated `sales.invoices` dependency. |

## Why

The old Delivery Order flow only supported one customer per challan, had no direct FG/RM or Purchase Return dispatch support, and split transport/Gate Pass/E-Way Bill actions across separate modals and screens. The new data model separates the dispatch header (`sales.dispatch`), per-customer/invoice/return consignments (`sales.dispatch_consignment`), item lines (`sales.dispatch_item`), and compliance documents (`sales.dispatch_document`) so one vehicle trip can carry multiple consignments with clean stock and GST tracking.

## How

**Multi-customer consignments**: Each `sales.dispatch` holds vehicle, driver, transporter, freight, and lifecycle state, while `sales.dispatch_consignment` holds each customer/supplier, GSTIN, destination, and invoice or purchase return reference.

**Stock deduction at Gate Out**: `confirmDispatch` validates vehicle/driver, balances, and stock availability without deducting inventory, moving the record to `PENDING_DOCUMENTS` or `READY_FOR_DISPATCH`. `markDispatched` requires a generated Gate Pass, deducts `inventory_balance` (or records `PURCHASE_RETURN` movement for `QC_REJECTED` returns) inside a `FOR UPDATE` transaction guarded by `stock_deducted`, and sets `DISPATCHED`. `cancelDispatch` reverses deducted stock and `purchase_return_line.dispatched_quantity` when `stock_deducted` is true and `stock_reversed` is false.

**GST E-Way Bill integration**: `evaluateEwayBillRequirements` checks the Rs 50,000 threshold and job-work rules per consignment. `generateEwayBillForDispatch` calls `getGstProvider()` and logs every attempt to `sales.gst_api_log` and `sales.dispatch_document`, never fabricating numbers when a provider call fails or consolidated EWB is unsupported on the live GSP adapter.

## Decisions made

**Removed legacy Delivery Order tables and routes instead of running both side by side.** Repointed `sales-invoice`, `sales-order`, `gst`, `inventory-movement`, `dashboard`, and `settings` to `sales.dispatch` and dropped `sales.delivery_order*` tables so there is a single source of truth for outward dispatches.

**Kept vehicle/driver masters under `master.vehicle` and `master.driver`.** Avoided duplicating employee or transporter records while supporting registered dropdown selection and permission-gated manual entry.

## Test plan

**Automated tests:**
- [x] `npm run build` (`tsc` + migration copy): passed with 0 errors.

**Manual checks (local):**
- [x] Verified `GET /api/v1/sales/dispatches/eligible-invoices` and `GET /api/v1/sales/dispatches/eligible-purchase-returns` SQL queries against the live UI.
- [ ] End-to-end automated API test suite for multi-customer E-Way Bills, partial invoice dispatches, and stock reversal on cancel.
