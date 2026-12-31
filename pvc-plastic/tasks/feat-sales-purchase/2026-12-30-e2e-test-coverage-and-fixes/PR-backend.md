# 2026-12-30 - e2e-test-coverage-and-fixes (backend)

**Companion PRs**: `pvc-plastic-frontend` (Sales Orders `canCreateWorkOrder` button state and Virgin Resin recipe filter) and `pvc-plastics-e2e-tests` (expanded e2e coverage and `sales.spec.ts` quotation tab fix).

## Summary

Fixed the remaining production report and sales-order work-order eligibility bugs surfaced by `tests/edge/full-flow.spec.ts`: `daily-production` now excludes QC-rejected pipe weight from `goodKg`, `work-order-status` reports `produced` and `accepted` in metres to match `planned`, and `GET /sales/sales-orders` returns `canCreateWorkOrder` so orders with QC-rejected pipes can raise another work order.

## What changed

| File | Change |
|---|---|
| `src/modules/reports/definitions/production.reports.ts` | Subtracted `${PIPE}` from `pr.good_weight_kg` for `goodKg` in `daily-production`; updated `work-order-status` lateral subquery to compute `produced` and `accepted` using `PRODUCED_M` and `ACCEPTED_M` from `shift-output-sql.ts`. |
| `src/modules/sales/sales-order/sales-order.service.ts` | Added `canCreateWorkOrder` boolean to `listSalesOrders` rows, returning `true` when an order has no active work orders or has a non-cancelled work order with `rejected_qty > 0`. |

## Why

1. `daily-production` reported `goodKg` before subtracting rejected pipe weight (`pipeKg`), causing `goodKg + moldKg + pipeKg` to exceed `rawKg`.
2. `work-order-status` summed `pr.produced_qty` and `pr.accepted_qty` (pieces) against `wl.quantity` (metres) for straight pipes.
3. Sales orders with a completed work order that had QC rejections could not trigger a replacement work order from the Sales Orders screen.

## How

**Same unit conversion as costing**: `work-order-status` reuses `PRODUCED_M` and `ACCEPTED_M` from `src/modules/production/shift-output-sql.ts` with the same piece-count and coil lateral joins used by `work-order-costing.service.ts`.

## Test plan

**Automated tests:**
- [x] `npm run test:edge -- tests/edge/full-flow.spec.ts` (isolated edge DB + backend + frontend): 12 passed, 1 failed (`raw material is not received into the finished goods store` — pre-existing GRN warehouse suggestion issue).
- [x] `pipes rejected at quality check can be made again`: passed.
- [x] `the work order report counts planned and produced in the same unit`: passed.
- [x] `good weight leaves out the rejected pipes`: passed.
