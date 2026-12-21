# 2026-12-19 - quotation-pi-receipts (backend)

**Companion PR**: `eyegen-tool-frontend` - `<frontend PR link>` (the screens that use these changes, including the Due and Credit columns on the customer list). Merge and deploy this backend first.

## Summary
Receipts could not take more money than was due, the server built PDFs printed the UPI ID with no QR, and a proforma could only change its advance and notes. This PR keeps extra money as customer credit that later invoices use, draws the UPI QR, lets Edit PI change the confirmed order, adds a supplier balance, and returns balances on the customer list. No database migration is needed.

## What changed

| File | Change |
|---|---|
| `src/modules/sales/sales-receipt/sales-receipt.schema.ts`, `sales-receipt.service.ts` | New `asCredit` receipt: no invoice, no proforma, not capped by what is due, follows the receipt approval settings |
| `src/modules/sales/sales-receipt/sales-receipt.repository.ts` | An order's received amount counts credit moved in from or out to other orders |
| `src/modules/sales/shared/cross-order-credit.sql.ts` (new) | The shared SQL for that moved credit |
| `src/modules/sales/sales-invoice/sales-invoice.repository.ts`, `sales-invoice.service.ts` | An invoice can use the customer's credit from other orders, also invoices with no sales order |
| `src/modules/sales/customer/customer.repository.ts` | The credit limit figure counts moved credit correctly |
| `src/modules/sales/proforma/proforma.ts` | PATCH takes optional order changes (needs `SALES.SO.EDIT`). Detail returns `orderLockReason` |
| `src/modules/sales/sales-order/sales-order.schema.ts`, `sales-order.service.ts` | Rules for changing a confirmed order from its proforma |
| `src/modules/purchase/supplier/supplier.routes.ts`, `supplier.controller.ts` | New `GET /:id/balance` under the suppliers route (needs `PURCHASE.SUPPLIER.VIEW`) |
| `src/modules/reports/payables/payables.service.ts` | Supplier balance worked out from the same movements as the Vendor Ledger |
| `src/modules/sales/customer/customer.service.ts`, `customer.types.ts`, `customer.repository.ts` | The customer list returns each customer's ledger balance per currency |
| `src/shared/pdf/business-document.pdf.ts` | Draws the UPI QR in the bank box and grows the box for a long UPI ID |
| `src/modules/sales/quotation/quotation.service.ts` | Passes the UPI payee name to the PDF |

The UPI payee name is also passed from `sales-order.service.ts` and `sales-invoice.service.ts`, listed above.

## Why
Customers sometimes pay more than the balance and that money had nowhere to go. The other changes back the frontend requests.

## How
**Customer credit**: A receipt with no invoice and no proforma is free credit. When an invoice is issued it takes the order's own advance first, then the customer's credit in the same currency, oldest first. The existing `advance_adjustment` table records the use, so cancelling the invoice gives it back.

**Changing a confirmed order**: Allowed only while there is no receipt, pick list, delivery or invoice on the order. Totals and percentage charges are recalculated, stock is re-reserved when a quantity changes, and an increase over the credit limit needs a Director with a reason.

**UPI QR**: Built with the same QR helper already used for labels, shown only when the layout has bank details and UPI ID switched on.

## Decisions made
**Credit works across the customer's orders.** Keeping it to the same order would leave it stuck once that order is fully invoiced.

**No new column for credit.** A receipt with neither invoice nor proforma is treated as credit. This means older receipts of that kind are now usable on other orders too.

**Edit PI writes to the sales order.** A separate copy on the proforma would let the invoice differ from it.

## Notes
- With receipt approval switched on, credit can be used only after the receipt is verified.
- Quotations and sales orders saved before a UPI ID was added to the Company Profile still print no QR, they use their saved company copy.
- Editing an address from Edit PI changes the customer record and takes a fresh customer copy onto the order, including any other customer changes made since.
- Credit receipts count towards the advance received on the order they are recorded on.
- Customer balances (list and quotations) follow the customer ledger, which leaves out credit and debit notes.

## Test plan
**Automated tests (none exist for these files):**
- [x] `npx tsc --noEmit`: passes
- [ ] `npm run build`: not run

**Manual checks (local):**
- [x] Built a sample PDF with a long UPI ID: the QR and the two line ID sit inside the box
- [x] Changed a confirmed order's quantity, delivery date and shipping number against the configured database inside a rolled back transaction: line, total, date and number updated. The order had no reserved stock, so re-reserving is not covered
- [x] Recorded a credit receipt in a rolled back transaction: it was offered to another order of the same customer, to an invoice with no order, and lowered the customer's outstanding amount
- [x] Compared customer list balances with the customer ledger on the configured database for the 2 customers with a balance in the first 10: both matched
- [ ] Issue an invoice that uses the credit, then cancel it and check the credit comes back - not run
- [ ] Save a receipt above the due amount through the API with approval on and off - not run
- [ ] Credit limit override when an Edit PI increase goes over the limit - not run
- [ ] `GET` supplier balance against the Vendor Ledger for the same supplier - not run
