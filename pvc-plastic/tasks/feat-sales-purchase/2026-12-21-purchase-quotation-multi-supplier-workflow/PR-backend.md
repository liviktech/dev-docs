# 2026-12-21 - purchase-quotation-multi-supplier-workflow (backend)

**Companion PR**: `pvc-plastic-frontend` — `PR-frontend.md`. Merge this PR first and run migrations `056`, `057`, and `058` before using the frontend.

## Summary
Updates the Purchase Quotation and Purchase Order backend to support:
- Attaching multiple suppliers to a single `DRAFT` purchase quotation (`purchase.purchase_quotation_supplier`).
- Sending a `DRAFT` quotation (`SENT` status via `POST /purchase/purchase-quotations/:id/send`).
- Confirming a quotation (`CONFIRMED` status via `POST /purchase/purchase-quotations/:id/confirm`), selecting one winning supplier and removing unselected suppliers so only the selected supplier remains.
- Restricting Purchase Order creation and linking to `CONFIRMED` quotations only (reverting to `CONFIRMED` when unlinked or when a PO is cancelled).
- Filtering `compareQuotation` to open (`DRAFT` / `SENT`) quotations only.
- Deleting `CANCELLED` quotations via `DELETE /purchase/purchase-quotations/:id`.

`npm run migrate` and `npm run build` (`tsc`) both pass.

## What changed

### pvc-plastic-backend
| File | Change |
|---|---|
| `src/database/migrations/056_purchase_quotation_confirm_and_batch.sql` (new) | Adds `CONFIRMED` to `purchase.purchase_quotation` status check, plus `batch_id`, `confirmed_at`, and `confirmed_by`. |
| `src/database/migrations/057_purchase_quotation_suppliers.sql` (new) | Creates `purchase.purchase_quotation_supplier` (`supplier_id`, `tax_type`, `supplier_gstin`, `supplier_state`, `supplier_snapshot`, `is_selected`, `sort_order`) and backfills existing quotations. |
| `src/database/migrations/058_purchase_quotation_sent.sql` (new) | Adds `SENT` to `purchase.purchase_quotation` status check, plus `sent_at` and `sent_by`. |
| `src/modules/purchase/purchase-quotation/purchase-quotation.routes.ts` | Supports `supplierIds` on create/update, `SENT` and `CONFIRMED` in list status filter, `POST /:id/send`, `POST /:id/confirm` (with optional `{ supplierId }`), and `DELETE /:id`. |
| `src/modules/purchase/purchase-quotation/purchase-quotation.service.ts` | Syncs attached suppliers in `purchase.purchase_quotation_supplier`; returns `suppliers` on list/detail (all while `DRAFT`/`SENT`, only selected once `CONFIRMED`/`CONVERTED`); adds `sendQuotation`, `confirmQuotation`, `deleteQuotation`; restricts `compareQuotation` to `DRAFT`/`SENT` quotes. |
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | Requires `CONFIRMED` quotation status in `createDirectPO`, `createPoFromQuotation`, and `updatePurchaseOrder`; reverts unlinked/cancelled PO quotations back to `CONFIRMED`. |

## Why
Buyers need to record one purchase quotation for multiple suppliers, send it, compare/select one winning supplier, confirm it before it becomes eligible for Purchase Order creation, and clean up cancelled quotations.

## Test plan
- [x] `npm run migrate` in `pvc-plastic-backend`: applied migrations `056`, `057`, and `058`.
- [x] `npm run build` (`tsc`) in `pvc-plastic-backend`: passes with 0 errors.
