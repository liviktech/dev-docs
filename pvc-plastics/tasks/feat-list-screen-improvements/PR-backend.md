# 2026-12-17 - list-screen-improvements (backend)

## Summary

The list screens need a Created At value for inventory and production QC rows, and the work order list needs to know how many pieces were sent to QC. This PR adds those fields to three existing queries. The build was run.

## What changed

| File | Change |
|---|---|
| `src/modules/inventory/inventory-balance/inventory-balance.service.ts` | Stock by item now returns `createdAt`, taken from the newest lot of that item |
| `src/modules/production/production.service.ts` | QC list now returns `createdAt` |
| `src/modules/production/work-order.service.ts` | Work order list now returns `sentToQcQuantity` |

## Why

The frontend branch `feat/list-screen-improvements` shows these values.

## How

**Stock by item**: The query now joins `inventory.inventory_lot` and takes the latest lot `created_at`.

**QC list**: For shift entries, `createdAt` is the time the entry was sent to QC. For the other QC rows it is the work order completion time.

**Work order list**: `sentToQcQuantity` is the sum of produced quantity over shift entries whose QC status is not `NOT_SENT`.

## Test plan

**Automated tests:**
- [x] `npm run build` (`tsc`): passed.
