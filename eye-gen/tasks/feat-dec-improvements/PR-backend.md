# 2026-12-14 - dec-improvements-sales-forms (backend)

## Summary

Several sales documents were missing fields the business needs. A quotation had no currency, so an export quote turned into an INR order. An invoice could not hold a bank account, a shipping bill or any files. Credit and debit notes had no reference, notes, terms, files or refund details. A customer could be deactivated while it still had quotes and orders, and the "Select Customer / Supplier" copy list let the same company be added twice. This PR adds all of these on the backend, and removes the Payment Terms, Delivery Terms and Supply Note fields that were not used for anything real.

Existing rows keep working: a quotation made before this is INR, an invoice or note made before this has empty values for the new fields. Both repos build (`npm run build`, which runs `tsc`). Nothing was run against a database or the API, so the four new migrations (102 to 105) are not yet applied and nothing here was tried live. No automated tests exist for these files.

**Debit and credit notes still need an invoice** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/102_quotation_currency.sql` (new) | Adds `currency_code` (default `INR`) and `exchange_rate` to `sales.quotation`. Safe to run twice. |
| `src/database/migrations/103_invoice_bank_shipping_files.sql` (new) | Adds `bank_name`, `shipping_no`, `shipping_date`, `shipping_port` to `sales.sales_invoice`, and a new `sales.sales_invoice_attachment` table with row level security. |
| `src/database/migrations/104_sales_note_details.sql` (new) | Adds `reference`, `notes`, `terms_and_conditions` to `sales.sales_note`, and a `sales.sales_note_attachment` table. |
| `src/database/migrations/105_sales_note_settlement.sql` (new) | Adds `settlement` (`ADJUST` or `REFUND`), `refund_mode`, `refund_account`, `refund_reference` to `sales.sales_note`. |
| `src/modules/sales/quotation/quotation.schema.ts`, `.types.ts`, `.repository.ts`, `.service.ts` | Quotation takes and returns `currencyCode` and `exchangeRate`. A foreign currency needs a rate and an active currency. Totals round to the rupee for INR and to 2 decimals otherwise. The PDF uses the currency symbol. Payment and Delivery Terms are no longer accepted or printed. |
| `src/modules/sales/quotation/quotation.controller.ts` | Passes the user id to the update so a changed rate can be saved with who changed it. |
| `src/modules/sales/quotation/notification/quotation-sent.templates.ts`, `quotation-sent.trigger.ts` | The default email and WhatsApp text no longer have the two terms lines. The two variables are still allowed so wording a company saved earlier keeps saving and sending. The total shows the currency code. |
| `src/modules/sales/sales-order/sales-order.service.ts`, `.repository.ts`, `.schema.ts`, `.types.ts`, `.controller.ts` | An order made from a quotation takes its currency and rate. Supply Note is removed from the schema, the save and update SQL and the response. Payment and Delivery Terms no longer print on the order PDF. A changed rate is saved to the currency master. The shipping fields print as "Shipping Bill No / Date / Port". |
| `src/modules/master-config/currency/currency.service.ts`, `currency.repository.ts` | New `syncCurrencyRateWithClient`: a rate typed on a quotation or order is saved as today's rate of that currency (corrects today's rate, or adds one dated today). It does nothing for INR, an inactive currency, or a rate that equals the current one. |
| `src/modules/sales/sales-invoice/sales-invoice.schema.ts`, `.types.ts`, `.repository.ts`, `.service.ts`, `.routes.ts` | Invoice takes `bankName`, `shippingNo`, `shippingDate`, `shippingPort` and returns them. The PDF prints the chosen bank and a shipping bill block. New attachment routes under `/sales/sales-invoices/:id/attachments`, changeable only while the invoice is a draft. The PDF "Reference No." now shows the user's reference first, then the order number. |
| `src/modules/sales/sales-invoice/notification/invoice-sent.trigger.ts` | The reference in the "sent" message follows the same order. |
| `src/modules/sales/sales-note/sales-note.ts` | Create takes `reference`, `notes`, `termsAndConditions`, and for credit notes `settlement`, `refundMode`, `refundAccount`, `refundReference` (a refund needs a mode). The invoice source now returns the customer, GSTIN, place of supply, currency, rate, invoice date and type. List can filter `kind=CREDIT` or `DEBIT`. New attachment routes for notes. The PDF prints the new fields. |
| `src/modules/sales/shared/goods-note.pdf.ts` | The shared note PDF can print terms and conditions. |
| `src/modules/sales/customer/customer.service.ts`, `customer.repository.ts` | A customer cannot be deactivated if it has any quotation or sales order (`CUSTOMER_HAS_SALES_DOCUMENTS`). |
| `src/shared/party/party-duplicate.ts` (new) | `findExistingParties`: tells which customers or suppliers already exist on the other side, by GSTIN, PAN or name. |
| `src/modules/sales/customer/customer.controller.ts`, `src/modules/purchase/supplier/supplier.controller.ts` | The copy-source lists return `alreadyExists` for each row. |
| `src/docs/swagger/sales.swagger.ts` | Supply Note removed from the order schema. |

## Why

The business asked for forms that behave like a real ERP: a quote in the customer's currency that carries to the order, an invoice that prints the right bank and an export shipping bill, and credit and debit notes with the same supporting fields as the other documents. The duplicate and deactivation rules came from review feedback: the same company could be added twice and a customer with open quotes could be switched off.

## How

**Currency on a quotation**: stored on the quotation with the rate at the time, so a later rate change never alters it. When the order is made from the quotation it copies both. The invoice already took the order's currency.

**Rate typed on a document updates the master**: when a user types a different rate on a quotation or order, saving also writes it as today's rate in Settings > Currencies. On an update it only does this when the rate or currency changed on that document, so re-saving an old order never overwrites a newer rate.

**Files**: invoices and notes reuse the shared `addAttachmentRoutes` helper, the same one sales orders use, and only allow changes while the document is a draft.

**Credit note settlement**: records how the credit goes back (adjust on the account, or refund by cash, cheque, card or e-transfer from a company bank account). It is information only. No payment or bank entry is created from it.

**Duplicate check**: matches on the same GSTIN, the same PAN, or the same name ignoring case. It only drives the disabled rows in the copy list. The existing GSTIN and PAN unique checks on save are unchanged.

## Decisions made

**Notes still need an invoice.** The reference form from another ERP allows a debit note with no invoice. Allowing that here would also change how the credit limit is worked out (it reaches notes through the invoice's order) and what the e-invoice for a note refers to, so it was left alone.

**The `supply_note` column is kept.** It is no longer read or written, but dropping it would lose old text for no benefit now. A later migration can drop it.

**Reference on an invoice is the user's own.** It used to be filled with the sales order number. That is no longer done, and the PDF falls back to the order number when the reference is empty, so old invoices print the same.

**Rate sync has no extra permission check.** Anyone who can save a quotation or order can change today's currency rate this way. This was asked for, but it is a wider reach than the Currencies screen has.

**Migration 104 and 105 are separate.** The settlement columns were first written into 104, then moved to 105 so they apply whether or not 104 has already run.

## Notes

- After merging `dev`, there are two files numbered 102: `102_quotation_currency.sql` (this PR) and `102_supplier_document_files.sql` (from dev). The names differ and the repo already has other duplicate numbers (two 100s and two 101s), so both run.
- The merge of `dev` into this branch had no conflicts in this repo, and the backend builds after it.
- Dropping a customer's deactivation is checked against every quote and order of any status, including cancelled ones, on purpose ("any").

## Next steps

- Run migrations 102 to 105 on each environment, then try an invoice with a bank and a shipping bill, a foreign currency quote turned into an order, and a credit note refund.
- Decide whether debit and credit notes may be raised without an invoice, and how the e-invoice should refer to them.
- Decide whether to drop `sales.sales_order.supply_note`.

## Test plan

**Automated tests (none exist for these files):**
- [x] `npm run build` (tsc and the migration copy): passes after the `dev` merge.

**Manual checks (local):**
- [ ] Not checked live: no database or API run. The four migrations were not applied. Covered only by the compile.
- [ ] Not checked: quotation to order with a foreign currency, the rate sync to Settings > Currencies, invoice and note attachments, credit note refund, deactivating a customer that has a quote, and the PDFs.
