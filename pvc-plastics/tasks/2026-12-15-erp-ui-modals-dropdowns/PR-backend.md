# 2026-12-15 - erp-ui-modals-dropdowns (backend)

## Summary

Added missing reference IDs (`quotationRequestId`, `goodsReceiptId`, `purchaseOrderId`) to Purchase listing queries so linked document codes render as clickable links in the UI.

## What changed

| File | Change |
|---|---|
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | Added `sq.quotation_request_id AS "quotationRequestId"` to `listPurchaseOrders` |
| `src/modules/purchase/purchase-return/purchase-return.service.ts` | Added `pr.goods_receipt_id AS "goodsReceiptId"` and `pr.purchase_order_id AS "purchaseOrderId"` to `listPurchaseReturns` |

## Verification

- `npm --prefix pvc-plastic-backend run build` (`tsc`) passed with exit code `0`.
