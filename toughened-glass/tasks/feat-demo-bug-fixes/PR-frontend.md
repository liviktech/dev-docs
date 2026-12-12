# 2026-11-30 - sales-dispatch-and-invoice-fixes (frontend)

## Summary

Fixes two frontend issues in Sales / Order Booking / Final Invoice / PI Status:
- Invalidates related React Query caches (`dispatches`, `pi-status`, `proforma-invoices`, `work-orders`) on Final Invoice and PI Status mutations, and removes `refetchType: 'none'` on PI detail invalidation so navigated pages do not show stale data.
- Resolves work-centre process codes by `name` as a fallback to `code` so the clickable work-centre popup and Fabrication → disable `Block` rule work regardless of `master.work_center.code` values in the database.

## What changed

| File | Change |
|---|---|
| `src/features/final-invoices/queries.ts` | Invalidated `['dispatches']`, `['pi-status']`, `['proforma-invoices']`, and `['work-orders']` on Final Invoice create, update, status update, and payment mutations. |
| `src/features/pi-status/queries.ts` | Removed `refetchType: 'none'` on `[...PI_STATUS_QUERY_KEY, 'detail']` invalidation and added `['dispatches']` invalidation when `result?.status !== 'DRAFT'`. |
| `src/features/order-booking/process-details.ts` | Added `resolveWorkCenterProcessCode(code, name)` with a normalized `name` fallback (`CUTTING`, `GRINDING`, `FABRICATION`, `TEMPERING`, `STORE`, `WASHING`). |
| `src/features/order-booking/work-center-panel.tsx` | Used `resolveWorkCenterProcessCode(wc.code, wc.name)` so work centres are clickable even when `wc.code` differs. |
| `src/features/order-booking/add-product-modal.tsx` | Used `resolveWorkCenterProcessCode(r.code, r.name) === FABRICATION_WORK_CENTER_CODE` for `fabricationRow` so `Block` is disabled whenever Fabrication is active. |

## Why

- Final Invoice and PI Status mutations only invalidated their own module cache, leaving Dispatch, PI Status, and Work Orders stale until a manual browser refresh.
- `work-center-panel.tsx` and `add-product-modal.tsx` relied strictly on `wc.code` (`CUT`, `FAB`, etc.), which broke the clickable popup and `Block` restriction when `master.work_center.code` had different values.

## How

**Cross-module cache invalidation**: Each Final Invoice mutation's `onSuccess` invalidates `['dispatches']`, `['pi-status']`, `['proforma-invoices']`, and `['work-orders']` alongside `FINAL_INVOICE_QUERY_KEY`. `useUpdatePiStatusMutation` also invalidates `['dispatches']` on non-Draft transitions and refetches active PI detail queries.

**Work-centre name fallback**: `resolveWorkCenterProcessCode(code, name)` checks `isWorkCenterProcessCode(code)` first and falls back to `WORK_CENTER_NAME_TO_CODE[name.trim().toUpperCase()]`.

## Test plan

**Automated tests:**
- [x] `.\node_modules\.bin\tsc.cmd --noEmit`: exited with code 0.

**Manual checks (local):**
- [ ] Complete a Final Invoice payment and navigate to Dispatch without refreshing to confirm progress updates automatically.
- [ ] Open Add Product in Order Booking, tick Fabrication, and verify `Block` is disabled and work-centre names open their detail popup.
