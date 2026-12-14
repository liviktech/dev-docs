# 2026-12-03 - invoice-draft-approve-send (backend)

## Summary

A sales invoice used to be issued the moment it was saved, and it could not be stopped from billing more than its sales order held. This PR gives invoices a Draft, Approved, Sent flow. A new invoice is saved as a DRAFT and only becomes money owed (status `ISSUED`) when someone with the new approve permission approves it. An approved invoice can then be marked as sent. It also stops an invoice from billing more than the sales order has left, and makes the last invoice of an order take whatever rounding the earlier ones left, so they add up to the order total.

Existing invoices stay `ISSUED`, so they keep working as before. Nothing was run against a database or the API. No automated tests exist for these files.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/070_sales_invoice_approval.sql` (new) | Allows status `DRAFT`, makes it the default, and adds `approved_by`, `approved_at`, `sent_by`, `sent_at`. Written to be safe to run twice. |
| `src/database/seeds/admin/002_permissions.sql` | New permissions `SALES.INVOICE.APPROVE` and `SALES.INVOICE.SEND`. CREATE and EDIT descriptions now say "draft". |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | `createInvoice` saves a draft. `updateInvoice` only works on a draft (the receipt check is gone, a draft has no payments). `cancelInvoice` works on a draft or an approved invoice. New `approveInvoice` and `sendInvoice`. `prepareInvoice` now checks over-billing and closes the rounding on the last invoice. |
| `src/modules/sales/sales-invoice/sales-invoice.billing.ts` (new) | `findOverBilling`: pure check that an invoice does not bill more than the order has left, per charge and in total. Allows 1 rupee of tolerance. |
| `src/modules/sales/sales-invoice/sales-invoice.totals.ts` | New `closeOrderRounding`. The doc comment now says the total is rounded to the nearest rupee (it was wrong before). |
| `src/modules/sales/sales-invoice/sales-invoice.repository.ts` | `findSoForInvoice` now locks the order row and reads its total and charges. New `listBilledInvoicesOfSo`, `billsRestOfSoQuantities`, `markInvoiceApproved`, `markInvoiceSent`. Lists return `approvedAt`, `sentAt` and a `DRAFT` count and filter. Paid amount only counts against an `ISSUED` invoice. |
| `src/modules/sales/sales-invoice/sales-invoice.controller.ts`, `sales-invoice.routes.ts` | New `POST /:id/approve` and `POST /:id/send`, guarded by the new permissions. Create now answers "Draft invoice saved". |
| `src/modules/sales/sales-invoice/sales-invoice.schema.ts`, `sales-invoice.types.ts` | `DRAFT` added to the status and payment filters. New row and API fields `approvedAt`, `sentAt`, and the extra order fields. |
| `src/modules/sales/sales-order/sales-order.repository.ts` | Order "Invoiced" stage and invoice payment status only look at `ISSUED` invoices. New `invoice_count`. The order total is now rounded to a whole rupee. |
| `src/modules/sales/sales-order/sales-order.service.ts`, `sales-order.types.ts` | New `fullyInvoiced` flag on the order: nothing left to bill except invoice rounding. |
| `src/modules/sales/pick-list/pick-list.repository.ts` | A pick list counts as invoiced while its invoice is not cancelled (so a draft holds it too). |
| `src/modules/sales/sales-receipt/sales-receipt.repository.ts` | Receipt lookups match the order's `ISSUED` invoice only, not a draft. |
| `src/modules/e-invoice/e-invoice.snapshot.ts`, `src/modules/tally/tally.sources.ts` | Error message changed to "Only an approved invoice can go to ..." No logic change, the `ISSUED` check was already there. |

## Why

Invoices need a review step before they count as money owed, and the same sales order can be invoiced in parts, so each part must not push the total past the order. The rest (rounding, the `fullyInvoiced` flag, the pick list and receipt filters) follows from drafts existing.

The status flow was easy. The real work is the over-billing check and the rounding, because both have to agree with what the frontend previews.

## How

**Status flow**: `DRAFT` to `ISSUED` (approve) to sent. "Sent" is not a status. It is just `sent_at` and `sent_by` on an `ISSUED` invoice. Cancel works from `DRAFT` or `ISSUED`. An `ISSUED` invoice still cannot be cancelled while its order has receipts. Approve and send both lock the invoice row first and reject the wrong status or a second send.

**Drafts count against the order**: a draft is included in what an order has "billed" and holds its pick list, so two drafts cannot bill the same items twice. It is not money owed: payment status, the order's Invoiced stage, receipts, e-invoice and Tally all look only at `ISSUED`.

**Over-billing check**: `findSoForInvoice` locks the order row (`FOR UPDATE`), so two invoices saved at once cannot both take the same remainder. `findOverBilling` then compares each charge, and the total, with what the other live invoices of that order already billed. Amounts are before TCS and round off, which the order does not carry. It fails with `INVOICE_CHARGE_EXCEEDS_ORDER` or `INVOICE_EXCEEDS_ORDER`.

**Rounding on the last invoice**: `billsRestOfSoQuantities` says whether this invoice plus the earlier ones cover every ordered quantity. If so, `closeOrderRounding` sets its total to the rounded order total minus what the earlier invoices took, so the invoices add up to the order. It only does this when the gap is rounding sized (up to 1 rupee per invoice). A bigger gap is left alone, as a real difference.

**Kept the same on purpose**: the invoice number is still taken when the draft is saved. Totals are still worked out on the server and never taken from the client.

## Decisions made

**"Sent" is a timestamp, not a status.** Adding a `SENT` status would have changed every filter and report that looks for `ISSUED`. Using `sent_at` keeps an approved invoice `ISSUED` everywhere. No email is sent from here, it only records that it went out.

**Existing invoices stay `ISSUED`.** The migration changes only the default for new rows. Old invoices were issued on save, so they are already "approved".

**Order totals are rounded to a whole rupee.** The order and its invoices now round the same way, which is what lets the last invoice close the gap. The difference from subtotal plus tax is shown as round off.

**Editing a draft no longer checks receipts.** A draft cannot have payments, and approved invoices cannot be edited at all, so the old receipt check had nothing left to do.

## Bugs found while testing (already there before, not fixed here)

**1. Error codes `TALLY_INVOICE_CANCELLED`.** The Tally refusal for a non-approved invoice still uses this code, even though the message now says "approved". It was named for the cancelled case only. Only the message was changed, so callers that match on the code are not affected.

## Notes

- Migration 070 must be run, and the permissions need `npm run root:seed` (as the migration header says). Roles that could create and edit invoices do not get approve or send automatically. Someone has to grant them.
- The `ISSUED` status text in a few queries was changed to `<> 'CANCELLED'` on purpose in the pick list code, so drafts hold a pick list. Receipt and order-stage queries went the other way, to `= 'ISSUED'`, so drafts do not count there. Worth a look from the reviewer on each one.
- Nothing was run against a real database, so the SQL (in particular `billsRestOfSoQuantities` with `unnest`) is read, not executed.

## Next steps

- Add unit tests for `findOverBilling` and `closeOrderRounding`. Both are pure and easy to test.
- Decide whether `TALLY_INVOICE_CANCELLED` should be renamed.

## Test plan

**Automated tests (none added):**
- [ ] No test file covers the invoice workflow, `findOverBilling` or `closeOrderRounding` - not added in this PR.
- [ ] Backend build / type check (`npm run build`) - not run.

**Manual checks (local):**
- [ ] Save an invoice and confirm it is a draft, then approve it and mark it as sent - not run, the API was not started.
- [ ] Try to bill more than the sales order has left, and confirm the error - not run, same reason.
- [ ] Split an order into two invoices and confirm they add up to the order total - not run, same reason.
- [ ] Run migration 070 on a database with existing invoices and confirm they stay `ISSUED` - not run, same reason.
