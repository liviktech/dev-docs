# 2026-12-10 - credit-control-erp-settings (backend)

## Summary

Before this PR a sales order could be confirmed however much the customer already owed, the invoice due date was typed by hand, rates and quantities could carry 3 or more decimals, and a purchase bill could be saved with a line that was not in the item master. This PR adds a credit limit and credit days per customer, blocks confirming an order over the limit (only the Director can override, with a reason), works out the due date from the credit days, limits decimals, and makes every purchase bill line use a real item. Orders within the limit, and customers with no limit, confirm as before, and this was checked against a copy of the dev database.

**A fixed, non-editable tax mode is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/087_customer_credit_and_unit_decimals.sql` (new) | Credit limit and credit days on customers. Override who, when and why on sales orders. Weight, length and volume units go down to 2 decimals, count and pack units to 0. |
| `src/database/seeds/admin/001_uom.sql` | KG, GM and LTR now 2 decimals instead of 3. |
| `src/modules/sales/customer/customer.repository.ts`, `customer.service.ts`, `customer.schema.ts`, `customer.types.ts` | Save and return the two new fields, and work out what a customer currently owes. |
| `src/modules/sales/sales-order/sales-order.service.ts` | Credit check on confirm. A draft order also returns the credit figures so the screen can warn early. |
| `src/modules/sales/sales-order/sales-order.schema.ts`, `sales-order.types.ts`, `sales-order.repository.ts`, `sales-order.controller.ts` | Confirm accepts an override reason, passes the user's role through, and stores who overrode and when. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts`, `sales-invoice.repository.ts` | Due date is invoice date plus the customer's credit days, and a due date sent by the screen is ignored. Rates are limited to 2 decimals. |
| `src/modules/sales/sales-invoice/sales-invoice.schema.ts` | Comments only, no real change. |
| `src/modules/sales/quotation/quotation.schema.ts`, `src/modules/purchase/purchase-order/purchase-order.schema.ts`, `src/modules/purchase/supplier-quotation/supplier-quotation.schema.ts` | Rate can have at most 2 decimals. The quotation schema also covers sales orders. |
| `src/modules/master-config/uom/uom.service.ts` | A unit cannot be saved with more decimals than its type allows. |
| `src/modules/master-config/item/item-usable.ts` | New check that every item id exists. |
| `src/modules/purchase/purchase-bill/purchase-bill.schema.ts`, `purchase-bill.service.ts` | A bill needs at least one line, and every line needs a real item. |

## Why

The client requirement (RFQ: ERP Settings and Charges, Eyegen Medical LLP) asks for six settings: tax mode, decimals, credit control, automatic due date, item master only, and no negative stock. Most of the work is in credit control, mainly deciding what counts as money owed. Negative stock was already blocked, so it needed checking only and no code.

## How

**What the customer owes**: for each confirmed order, whichever is bigger of the order total or what has been invoiced against it, less receipts. Invoices with no order are added the same way. Foreign currency is converted to rupees. Draft orders do not count, and an order is never counted twice after it is invoiced.

**Credit check**: it runs when the order is confirmed, not when it is saved. If owed plus this order is over the limit, confirm fails with `409 CREDIT_LIMIT_EXCEEDED`. An override sent by anyone but the Director fails with `403 CREDIT_OVERRIDE_NOT_ALLOWED`. The customer row is locked during the check, so two orders confirmed at the same moment cannot both take the same remaining credit.

**Blank values**: a blank credit limit means no limit. A limit of 0 blocks every order. Blank credit days means the invoice is due on its own date.

**Decimals**: saved quantities are not rewritten by the migration. Only what can be entered from now on changes.

## Decisions made

**Tax mode stays selectable.** The requirement says rates are entered before GST and users cannot change that. We were asked to keep the Inclusive / Exclusive choice, so no backend change was made for it.

**Only the Director can override the credit limit.** A new permission was not added. The requirement says admin override, and the Director is the admin role in this system.

**A fine rate copied from a sales order is still accepted on its invoice.** An order priced per box and billed by the piece carries a rate like 166.66666667. A strict 2 decimal check would have made that order impossible to invoice. A typed rate with 3 decimals is still rejected.

## Notes

- Run `npm run migrate`. No new permissions, so `root:seed` is not needed for this PR.
- Merge this before the frontend PR. The new screens send and read fields that only exist here.
- Existing customers have no credit limit and no credit days. Nothing is blocked for them, and their invoices are due on the invoice date until someone fills these in.
- The API no longer rejects a due date earlier than the invoice date, because the due date is not taken from the request any more.

## Next steps

- Fill in credit limit and credit days on existing customers.

## Test plan

**Automated tests (the repo has no test suite, so build and checks only):**
- [x] `npm run build`: passes, re-run on the branch after merging `dev`.
- [x] `npm run check:permissions`: OK, 209 codes in use, all in the catalogue.

**Manual checks (local, throwaway scripts against a copy of the dev database, 61 of 61 passed, run before the latest merge from `dev`):**
- [x] Customer: credit limit and days save. A negative limit and fractional days are rejected.
- [x] Order within the limit confirms. Order exactly at the limit confirms. Over the limit is blocked.
- [x] Non-Director is blocked and gets 403 on an override. A blank reason is rejected. A Director override records who and when.
- [x] No limit never blocks. A limit of 0 blocks. Two confirms at the same moment: only one passes.
- [x] Invoiced orders are not counted twice, a receipt frees up credit, and a USD order is counted in rupees.
- [x] Due date: invoice date plus 30 days, moves when the invoice date is edited, same day when there are no credit days.
- [x] Decimals: fractional pieces, 3 decimal rates and 1.234 KG rejected. 1.23 KG accepted. Invoicing part of a box priced order works.
- [x] Purchase bill: free text, unknown item and empty bill rejected. A valid bill saves.
- [x] Stock: selling 6 from a batch of 5 is blocked, 5 is allowed, and stock never goes negative.
- [x] GST in both tax modes: 1000 exclusive gives 180 tax, 1180 inclusive gives 1000 plus 180.
- [x] Sales list screens' endpoints and the sales order and invoice PDFs still load.
