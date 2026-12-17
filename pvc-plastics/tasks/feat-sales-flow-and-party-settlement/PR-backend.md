# 2026-12-17 - sales-flow-party-settlement (backend)

## Summary

Payments and receipts were tied to one order or one bill at a time, the sales steps were in the wrong order, and stock was reserved from finished goods at order confirmation. This PR adds party wise settlement (many bills in one payment, extra paid, refunds), moves sales to Quotation, Sales Order, Proforma Invoice, Work Order, Sales Invoice, lets one delivery order cover several work orders of one customer, and removes the customer credit limit. The backend builds.

**Advance payments to suppliers are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/027_party_settlement.sql` (new) | Payment and receipt entry type (payment or refund), batch id, bank fields on supplier payments, sales order short close, and a table for extra paid money used on another bill |
| `src/database/migrations/028_sales_flow.sql` (new) | Links a receipt to a proforma and an invoice to a work order, one live proforma per sales order |
| `src/shared/finance/` (new) | Shared ledger, pending bills, batch payment, refund, extra paid and settlement routes for both sides |
| `src/modules/purchase/purchase-payment/` | Uses the shared settlement routes, saves bank details, a supplier payment now needs a purchase bill |
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | Paid and extra amounts come from the ledger |
| `src/modules/purchase/purchase-bill/purchase-bill.service.ts` | Paid amount comes from the ledger, list returns the linked PO that still has goods to receive |
| `src/modules/sales/sales-receipt/` | Receipts need an invoice, shared settlement routes, refunds counted as money out |
| `src/modules/sales/proforma/` | Proforma is raised from a confirmed sales order, customer approval can record an advance |
| `src/modules/sales/sales-order/` | Confirm no longer allocates stock or checks credit, allocation endpoints removed, short close added |
| `src/modules/sales/sales-invoice/` | An invoice bills one completed work order, in full or in parts, and shows the advance |
| `src/modules/sales/delivery-order/` | Created from one or more work orders of the same customer, quantity capped by what is invoiced |
| `src/modules/sales/customer/customer.routes.ts` | Customer statement shows refunds as debits |
| `src/modules/accounts/vouchers.service.ts` | Open bills for vouchers use the same ledger |
| `src/shared/utils/party.helper.ts` | Credit limit removed from customer create, read and update |
| `src/shared/constants/feature-registry.ts` | "Payments" renamed to "Payment Receipts" |

## Why

A user should be able to pick a customer or supplier, see every pending bill, and pay all or some of them. Sales should follow the real process, where goods are made against the order and billed after production, so reserving finished stock at confirmation did not make sense.

## How

**One ledger**: `loadLedger` works out what is paid, open and extra for each order and bill, and pages and checks read from it.

**Batches**: entries saved together share a batch id, so verifying or cancelling one does the same to the others.

**Extra paid**: money paid above a bill stays on the order. It can be used on another bill without new money moving, or recorded as a refund.

**Locking**: money changes are locked per customer or supplier so two users cannot settle the same balance.

**Work orders**: invoices and delivery orders take their items from completed work orders, using quantity that passed quality check.

## Decisions made

**A supplier payment needs a purchase bill.** Paying against a PO was removed, so a supplier cannot be paid before their bill is entered. Payments already on a PO still count toward its bill.

**The customer credit limit is removed, not hidden.** The old database columns are left in place and are no longer read.

**One invoice bills one work order, one delivery order can cover many.** Delivery is often combined for the same customer, billing is kept per work order.

## Test plan

**Automated tests (build only):**
- [x] `npm run build` (type check and compile): passed

**Manual checks (local):**
- [ ] Pay several bills of one supplier in one payment, then cancel it
- [ ] Record a refund of extra paid on both purchase and sales
- [ ] Quotation to sales order to proforma with an advance, then work order and sales invoice
- [ ] Create one delivery order from two work orders of one customer and dispatch it
