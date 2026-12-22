# 2026-12-18 - purchase-sales-quotation-redesign (backend)

**Companion PR**: `pvc-plastic-frontend` - `<frontend PR link>`. Merge this PR first and run the migrations before the frontend is used, otherwise the new screens call routes and columns that do not exist.

## Summary
Purchase and sales documents did not match the new mock-ups. Purchase used RFQs and supplier quotations, and purchase orders were created already approved. Sales quotations and invoices had no pipe details (coils, pieces, kg per metre) and no dispatch details. This PR replaces the RFQ with a Purchase Quotation, rebuilds the Purchase Order flow (draft, approve, send), and adds pipe and dispatch fields to sales quotations and invoices. `npx tsc --noEmit` passes. Both migrations have **not** been run and nothing was tested against a database or through the API.

**Running the migrations is not done on purpose** - see "Decisions made". This was a choice, not a miss.

## What changed

### pvc-plastic-backend
| File | Change |
|---|---|
| `src/database/migrations/035_purchase_quotation_and_po_redesign.sql` (new) | New `purchase.purchase_quotation` and line tables. New purchase order columns (quotation link, deliver to, tax type, payment and delivery terms, freight, created by, approved by, sent at and via). `SENT` added to the status check. `approved_at` no longer defaults. New line columns (item type, grade, bag size, bags). Old RFQ tables are kept. |
| `src/database/migrations/036_sales_quotation_pipe_and_invoice_dispatch.sql` (new) | Quotation: sales person, price list, resin grade, rate and date, load type, freight terms, advance %. Quotation line: pipe form, length, kg per metre, pieces, weight, last rate. Invoice: sales person, freight terms, transporter, vehicle, driver, load man, dispatched by and at. |
| `src/modules/purchase/purchase-quotation/` (new) | Service and routes at `/purchase/purchase-quotations`: next number, supplier info, item hints, list, create, get, compare, update, cancel. |
| `src/modules/purchase/rfq/` (deleted) | RFQ and supplier quotation module removed. |
| `src/modules/purchase/purchase-order/purchase-order.service.ts`, `.routes.ts` | Rewritten. Direct PO and PO from a quotation, both created as DRAFT. New `/:id/approve` and `/:id/send`. |
| `src/modules/purchase/purchase.routes.ts` | RFQ routers replaced by the purchase quotation router. |
| `src/modules/purchase/goods-receipt/goods-receipt.service.ts`, `src/shared/utils/party-settlement.ts` | `SENT` added to the PO status lists. |
| `src/shared/constants/permissions.ts`, `feature-registry.ts`, `feature-validator.ts`, `src/modules/settings/settings.routes.ts` | New `PURCHASE.PO.APPROVE` permission. "RFQ" relabelled "Quotations". |
| `src/modules/sales/quotation/quotation.service.ts`, `.routes.ts` | New header and pipe line fields in create, update, detail and the zod schema. New `GET /sales-people` and `GET /item-hints`. Pieces and weight are worked out on save. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts`, `.routes.ts` | New sales person and dispatch fields on update and detail. Detail also returns the quotation number, and pieces and weight per line, taken from the matching quotation line. |

## Why
The business wants quotations and orders that follow the new paper formats: resin type and bags for purchase, metres, coils and weight for sales pipes, and a dispatch block on the tax invoice.

## How
**Purchase order status**: DRAFT, then approve, then APPROVED, then send, then SENT. Goods can be received against APPROVED, SENT and PARTIALLY_RECEIVED orders.

**Pipe maths**: Quantity stays in metres and the rate stays per metre, using the existing columns. Pieces are `ceil(quantity / length)` and weight is `quantity x kg per metre`. Both are saved with the line.

**Partial updates**: The new header and dispatch fields are written by a separate update that only touches a field when it was sent, so older callers keep working. When a quotation is updated without lines, the existing lines are re-saved with their pipe fields so they are not lost.

**Invoice pipe details**: Invoice lines do not store pipe details. They are read from the quotation line of the same item on the linked sales order, so an invoice without a quotation shows none.

## Decisions made
**Migrations not run.** You asked for the files only. They are numbered 035 and 036 so they come after the existing 034.

**RFQ replaced, tables kept.** The RFQ code is deleted but its tables are left in the database so no data is dropped.

**Pipe details on lines, not on the item master.** Length and kg per metre can differ per quote, so they are saved on each line.

## Notes
- New purchase orders now need an approval step, so the `PURCHASE.PO.APPROVE` permission must be granted to the roles that approve.
- The sales people list reads active users of the tenant from `core.app_user`.

## Next steps
- Pick batches from finished goods stock (oldest first) onto invoice lines. Not built.
- Print templates still use the old layout.

## Test plan
**Automated tests (none added):**
- [x] `npx tsc --noEmit` in `pvc-plastic-backend`: passes.

**Manual checks (local):**
- [ ] Run migrations 035 and 036 - not run.
- [ ] Create, approve and send a purchase order; receive goods against it - not run.
- [ ] Create and edit a sales quotation with coil and pipe lines; check pieces and weight - not run.
- [ ] Open an issued invoice and check the dispatch fields and line weights - not run.
