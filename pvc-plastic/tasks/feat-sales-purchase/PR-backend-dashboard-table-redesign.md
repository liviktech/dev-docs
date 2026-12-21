# 2026-12-18 - dashboard-summary-and-production-updates (backend)

## Summary

The dashboard endpoint previously returned only basic active counts and 6 recent work orders with no time-window filtering, financial totals, time-series buckets, stock values, top products, or cross-module activity feed. This PR extracts dashboard aggregation into a dedicated `dashboard.service.ts` supporting `?days=7|30|90`, includes `proformaId` in QC list rows, and simplifies work order approval to `{ remarks }` without stock picks or shift selection (committed in `b0035e9`). Backend TypeScript build (`npm run build`) passed; live database query execution against PostgreSQL was not run in this session.

## What changed

| File | Change |
|---|---|
| `src/modules/dashboard/dashboard.service.ts` (new) | Adds `parseDashboardDays` (`7`, `30`, or `90`, defaulting to `30`) and `getDashboardSummary` querying tenant-scoped current/previous sales and purchase totals, production output, stock value, bucketed `salesSeries`, `purchaseSeries`, `productionSeries`, `stockTrend`, `topProducts` (with inventory balance fallback), recent work orders, and `recentEvents`. |
| `src/app.ts` | Replaces inline `/api/dashboard/summary` and `/api/v1/dashboard/summary` query handler with calls to `parseDashboardDays(req.query.days)` and `getDashboardSummary(req.tenantId!, days)`. |
| `src/modules/production/production.service.ts` | Adds `p.id AS "proformaId"` to both branches of `listQc` so frontend QC rows carry the linked proforma ID. |
| `src/modules/production/production.validation.ts` | Simplifies `approveWorkOrderSchema` to `z.object({ remarks })`, removing `shift` and `picks`. |
| `src/modules/production/work-order.service.ts` | Updates `approveWorkOrder` to transition the work order from `PENDING` to `IN_PROGRESS` with `remarks` only, removing raw material stock deduction and `shift` persistence on approval. |

## Why

The redesigned frontend dashboard requires real period-over-period KPIs, chart series (`Sales Overview`, `Purchase vs Sales`, `Stock Trend`), top-selling or stocked products, and a recent activity feed scoped to `tenant_id`.

## How

**Bucketed time-series with `generate_series`**: `getDashboardSummary` uses PostgreSQL `generate_series` with `1 day` (7D), `2 days` (30D), or `7 days` (90D) buckets left-joined to `sales.sales_invoice`, `purchase.purchase_bill`, `production.work_order_production`, and `inventory.inventory_movement` so charts receive continuous buckets even on days with zero activity.

**Raw work order status codes**: `activities` now returns the raw `w.status` value (such as `IN_PROGRESS` or `COMPLETED`) rather than replacing underscores with spaces so frontend status badges match `STATUS_MAP` keys directly.

**Top products fallback**: If no non-cancelled sales invoices exist in the selected period, `topProducts` falls back to the top 4 stocked items from `inventory.inventory_balance`.

## Decisions made

**Kept dashboard metrics backward-compatible.** Preserved existing fields (`totalOrders`, `stockKg`, `rawMaterialStockKg`, `inProgressWorkOrders`, `pendingWorkOrders`, `pendingDispatches`, `activities`) alongside the new chart fields so any existing consumers continue to work without breaking.

## Test plan

**Automated tests:**
- [x] `npm run build` (`tsc` + migration copy): passed with exit code `0`
- [ ] Unit/integration tests for `getDashboardSummary` and `approveWorkOrder`: not added in this change set

**Manual checks (local):**
- [ ] Call `GET /api/v1/dashboard/summary?days=7`, `30`, and `90` against a populated PostgreSQL tenant database to verify bucket totals and query latency - not run against a live DB in this session
