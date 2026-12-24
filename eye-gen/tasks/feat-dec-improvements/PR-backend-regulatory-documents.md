# 2026-12-23 - regulatory-documents (backend)

**Companion PR**: `eyegen-tool-frontend` - `<frontend PR link>` (Regulatory tab, document screens, item licence dropdown and the red expired box). Merge and deploy the backend first, then run the migration and the admin seed, or the Regulatory tab has no tables and no rights.

## Summary

Company Profile kept only licence numbers, with no certificate, dates, renewal or history. This PR adds a register where each company defines its own document types and keeps its documents, files, renewals and history. Printing, box labels and layouts read licence numbers from the register once a number is moved there, and keep using the profile until then. An expired country registration now stops an invoice and a proforma invoice. The migration, services and sales checks were run on a throwaway local database.

**Reminders and notifications are not included on purpose** - they were ruled out for this task.

**Sales orders and packing are not blocked on purpose** - only the invoice and the proforma invoice stop on an expired registration.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/134_regulatory_documents.sql` (new) | One file for the whole feature: 4 tables (type, document, event, file) with row level security, and `company_profile.quick_view_keys`. Safe to run again |
| `src/database/seeds/admin/002_permissions.sql` | 3 rights: `MASTER_DATA.REGULATORY.VIEW`, `EDIT`, `MANAGE_TYPES` |
| `src/modules/master-config/regulatory/` (new) | Document types: list, add, edit, turn off |
| `src/modules/master-config/regulatory-document/` (new) | Documents: draft, activate, suspend, revoke, renew, entries, files, licence number list, move profile numbers into documents, and the numbers used in print |
| `src/modules/master-config/master-config.routes.ts` | Mounts both |
| `src/app.ts` | Allows the larger upload body on document files and entries |
| `src/modules/master-config/company-profile/*` | Reads numbers from the register once moved. Saves the numbers shown at the top of the tab. A number is printed only once |
| `src/modules/master-config/item/item-usable.ts` | New check that stops a sale when an item's registration for the country has expired |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Runs that check on save, edit and approval. Prints the numbers valid on the invoice date |
| `src/modules/sales/proforma/proforma.ts` | Runs that check on create and edit |
| `src/modules/sales/delivery-order/delivery-order.service.ts`, `packing-list/packing-list.print.ts` | Print the numbers valid on the document's date |
| `src/modules/production/manufacturing-order/manufacturing-order.service.ts`, `settings-layout/settings-layout.sample.ts` | Box label licence comes from the register when it is there |
| `src/modules/master-config/item/item.repository.ts`, `item.service.ts`, `item.types.ts` | Separate small change in its own commit: the item list returns the QC template and its status, for finished goods too |

## Why

The company needs to keep the certificates themselves, know when one is due or expired, and see what changed. The hard part was moving the numbers without breaking invoices, labels and saved layouts that already use them.

## How

**Nothing is fixed in code**: every document type is the company's own row, with its own rules for number, validity, files and printing.

**A renewal is a new document**: it points at the one it replaces. The old one stays in force until the new one starts.

**Status**: Draft, Active, Suspended and Revoked are saved. Expired, Upcoming and Replaced are worked out from the dates.

**GSTIN, PAN and CIN stay on the profile**: invoices, e-invoices and the tax split read them there. A type can be marked as the certificate of one of them. Such a type never prints.

**Expired registrations**: the country is the ship-to one, else the billing one, as saved on the document. The expiry date itself is still valid. India is not checked. An item with no registration only gets a warning.

## Decisions made

**One migration instead of six.** The feature was built with six files that were never pushed. They held a category table and a scope table that are no longer used. They are replaced by one file with the final structure, numbered after 133 from dev.

**The rule is on the server.** The screen shows the message, but the save and the approval are refused by the server.

**Different numbers only warn.** An old certificate can rightly carry an old number, so saving is allowed.

## Notes

- After the licence is moved into a document, receipts and the on-screen quotation print still read the old drug licence number from the profile. Invoices, delivery challans, packing lists and labels are correct.
- A local database that already ran the six older files keeps an unused category table, scope table and two unused columns. They do no harm. The new file runs on it without changing anything.
- The item Licence No. dropdown is a screen rule. The server still accepts any text up to 100 characters.

## Next steps

- Make receipts and the on-screen quotation print read the drug licence from the register.
- Decide whether box labels should print the item's own Licence No.

## Test plan

**Automated tests (no test files):**
- [x] `npx tsc --noEmit`: passed
- [x] `npm run check:permissions`: no new route is listed as unguarded

**Manual checks (local, throwaway database):**
- [x] All migrations on an empty database, then `npm run root:seed`: passed
- [x] Structure compared with the six older files: the same, except for the unused parts that were removed. Running the file a second time changed nothing
- [x] Type, draft, file, activate, endorsement and renewal through the services: worked, and only the active number was returned for print
- [x] A type marked as the GSTIN certificate: printing stays off even when the request asks for it
- [x] Invoice with an expired registration: save, edit and approval refused. After renewing it, the approval went through
- [x] Invoice with an item that has no registration: saved
- [x] Registration that expires today: accepted
- [x] Proforma invoice with an expired registration: refused, and created after the renewal
- [ ] Real invoice, challan and label PDFs - not generated after the last changes. The rule that prints a number once was tested directly
