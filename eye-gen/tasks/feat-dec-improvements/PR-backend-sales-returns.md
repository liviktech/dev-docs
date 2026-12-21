# 2026-12-16 - sales-returns-credit-notes (backend)

## Summary

A sales return and its credit note used to be one document. Approving it took the goods in, put them on hold, lowered what the customer owed straight away, and QA could only release or scrap a whole line. Rate adjustments could only lower a price, additional charges were free text, and the reason list was fixed in code and in a database check. This PR makes the sales return its own physical document (Open until QC confirms it, then Verified), keeps the credit note as the financial document linked to it, and adds a configurable reason code master, rate adjustments in both directions and charge types for additional charges.

The backend type check (`npx tsc --noEmit`) passes, the permission check is clean for the new routes, and migrations 114, 115 and 116 were applied to the local database after backups. A scenario script (33 checks) and a second script for the automatic credit note ran against throwaway copies of the local database and all passed. The script files are not part of this PR, see the test plan.

**IRN for B2B and the 30 November cut-off warning are not included on purpose** - see "Decisions made" below. This was a choice, not a miss. The existing IRN link on credit notes and the credit note deadline report keep working.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/114_sales_return.sql` (new) | New tables `sales.sales_return`, `sales.sales_return_line`, `sales.sales_return_attachment` and `master.reason_code` (all with tenant isolation). `sales.sales_note` gets `note_kind` (CREDIT or DEBIT), `sales_return_id`, `reason_code_id`, `cgst`, `sgst`, `igst`, and its number can be empty until approval. Note lines get the return line, invoice line, original and revised rate, charge and HSN. Adds the CN and DN number series and seeds the reason codes. Existing approved sales return notes are copied into returns (Verified if QA had decided every line, Open if not) and stay linked, approved credit notes. |
| `src/database/migrations/115_fg_quarantine_location.sql` (new) | New stock purpose `FG_QUARANTINE` ("Quarantine (Finished Goods)"). Existing tenants get a matching location label and one location, "Sales Return Quarantine". |
| `src/database/migrations/116_fg_rejected_location.sql` (new) | New stock purpose `FG_REJECTED` ("Rejected (Finished Goods)"). Existing tenants get a matching location label and one location, "Sales Return Rejected". |
| `src/database/seeds/admin/002_permissions.sql` | New rights `SALES.RETURN.VIEW`, `CREATE`, `CONFIRM` and `MASTER_DATA.REASON_CODE.VIEW`, `CREATE`, `EDIT`. `SALES.NOTE.QA` stays in the list marked as retired. |
| `src/database/seeds/tenant/002_document_sequences.sql` | Adds the `SALES_CREDIT_NOTE` (CN) and `SALES_DEBIT_NOTE` (DN) series for new tenants. |
| `src/database/seeds/tenant/012_reason_codes.sql` (new) | Starter reason codes per document type for new tenants. |
| `src/database/seeds/tenant/013_sales_return_rights.sql` (new) | Copies the old note and charge rights to the new return and reason code rights, so no role loses access. |
| `src/modules/sales/sales-return/` (new, six files) | The sales return module. Create saves it Open and receives the goods into the chosen quarantine location. Confirm moves what passed to a finished goods location (same lot) and what failed to a rejected location. Cancel works only while Open and takes the goods back out. Also a source endpoint, a PDF and attachments. |
| `src/modules/sales/sales-note/sales-note.service.ts`, `sales-note.repository.ts`, `sales-note.schema.ts`, `sales-note.types.ts`, `sales-note.controller.ts`, `sales-note.routes.ts` (new) | The credit and debit note module, rewritten from the single `sales-note.ts` into the six file pattern. Credit note against a verified return, rate adjustment (a lower rate gives a credit note, a higher one a debit note, never mixed), additional charge with a charge type. Notes go through the approval engine, get their CN or DN number on approval, and store the CGST, SGST and IGST split. The old QA release and scrap endpoint is gone. |
| `src/modules/sales/sales-note/sales-note.ts`, `sales-note.reason-codes.ts` (deleted) | Replaced by the files above and by the reason code master. |
| `src/modules/sales/shared/invoice-source.ts` (new) | One place that loads an approved invoice, its lines and returnable lots, prices lines and splits GST. Both the return and the note modules use it, so the two screens apply the same rules. |
| `src/modules/sales/shared/stock-out.ts` | Removed the hold and QA helpers that are no longer used. Added helpers to receive into a chosen location, move quantity between two balances (QC release or reject) and take received goods back out. |
| `src/modules/sales/sales.routes.ts` | Registers `/sales-returns` and the new note router. |
| `src/modules/master-config/reason-code/` (new, six files) | Reason code master, one list per document type, deactivate instead of delete, open lookup by type. |
| `src/modules/master-config/master-config.routes.ts` | Registers `/reason-codes`. |
| `src/modules/master-config/charge/charge.service.ts` | New `requireSalesCharges` so a debit note can only use active charge types offered on sales. |
| `src/shared/approval/approval-catalogue.ts` | Adds the credit and debit note approval type. |
| `src/modules/sales/sales-invoice/sales-invoice.schema.ts`, `sales-invoice.repository.ts` | New `delivered=true` list filter (issued invoices whose shipment is delivered). What is owed now uses `note_kind` instead of the note type. |
| `src/modules/sales/customer/customer.repository.ts`, `src/modules/reports/receivables/shared/open-invoices.sql.ts`, `src/modules/reports/receivables/credit-utilisation/credit-utilisation.repository.ts`, `src/modules/reports/notes/credit-note-deadline/credit-note-deadline.repository.ts`, `src/modules/reports/gst/einvoice-register/einvoice-register.repository.ts` | Credit or debit is read from `note_kind`, because a rate adjustment can now be either. No other change. |
| `src/modules/reports/quality/returns-register/*` (schema, types, repository) | The register now reads sales returns, one row per line, with passed and failed quantity. The QA filter values are Pending, Passed, Partly Passed and Failed. |
| `src/modules/reports/quality/credit-notes-by-reason/credit-notes-by-reason.repository.ts` | Reads the reason name from the master instead of the fixed list, credit notes only. |
| `src/modules/reports/inventory/stock-ledger/stock-ledger.repository.ts`, `stock-ledger.types.ts` | Movements of a sales return show as document type `SALES_RETURN` with its number and customer. |
| `src/modules/inventory/inventory-location/inventory-location.schema.ts`, `inventory-location.types.ts` | The two new stock purposes are valid location types. |
| `src/modules/reports/inventory/shared/inventory-report.sql.ts`, `expired-quarantine/expired-quarantine.repository.ts`, `near-expiry/near-expiry.repository.ts`, `stock-position/stock-position.schema.ts` | `FG_QUARANTINE` counts as quarantine and `FG_REJECTED` as rejected in the stock reports. |

## Why

The brief was "Sales returns and adjustments: Sales Return, Rate Adjustment, Additional Charge with reason codes, returns to Quarantine" (IRN and the 30 November warning were left out on purpose). The analysis and plan are in `docs/EyeGen-Sales-Returns-Phase1-Analysis.md` and `docs/EyeGen-Sales-Returns-Implementation-Plan.md` in the EyeGen-Tool folder. Much of it already existed as one combined note, so the real work was separating the physical return from the financial credit note without changing what customers owe on existing invoices.

## How

**Sales return lifecycle**: Open (goods in quarantine, QC pending) to Verified, or Cancelled while Open. The returnable quantity of a lot is what the invoice sold minus what open or verified returns already took back, checked with the invoice row locked. Rate and GST come from the invoice line, never from the client. A return does not change what the customer owes.

**Confirm**: the caller sends the passed quantity per line, the rest counts as failed. Passed goods need a finished goods location and a reason, failed goods need a rejected location and a reason. An expired lot cannot be passed. Only the stock movement types that already existed are used (`HOLD`, `QC_RELEASE`, `QC_REJECT`, `ADJUSTMENT`). Sales allocation only reads `FG` locations, so quarantine and rejected stock can never be sold.

**Credit note from a return**: after Confirm, the controller drafts the linked credit note for what is still to credit (`createCreditNoteForReturn`). It uses the same create path as a note made by hand, so it follows the approval settings. If it fails, the return stays Verified, the failure is logged and the credit note can be made from the return. A credit note can only be raised for a Verified return and never for more than the returned quantity.

**Numbers**: CN and DN numbers are given on approval, so a cancelled draft leaves no gap. Notes numbered before this change keep their numbers. Returns keep the existing SR series.

**Reason codes**: each code belongs to one document type and is required on a return, a rate adjustment and an additional charge. The note keeps the code text next to the id so reports still read after a rename.

**Same logic for both screens**: `invoice-source.ts` is the single place for invoice loading, caps, pricing and tax, used by both modules.

## Decisions made

**Separate documents.** A Sales Return and a Credit Note are two documents, as in the requirement. The old combined note was kept as the credit note, so receivables, reports and the IRN link did not have to move.

**Confirm is one step.** Passed per line and the rest failed, no partial confirms, because a return is only Open or Verified. Rework is not built.

**Failed goods are credited too.** The automatic credit note covers every returned line, because the customer sent them back. The credit decision stays commercial. If only the passed quantity should be credited, change `createCreditNoteForReturn`.

**Only delivered invoices can be returned.** The API refuses an invoice whose shipment is not marked delivered, and the invoice list has a `delivered` filter. Invoices with no dispatch record (consignment, very old invoices) cannot have a return.

**New stock purposes instead of reusing Hold.** `FG_QUARANTINE` and `FG_REJECTED` keep customer returns apart from raw material quarantine and QA holds. The Sales Return Quarantine location is created by migration 115 for existing tenants and Sales Return Rejected by migration 116, because the form needs a place to start from. Tenants rename or add more in Master Data.

**Rate adjustments never mix directions.** One document is either a credit note or a debit note, because they are different tax documents. A decrease is capped per invoice line so the same line cannot be credited twice.

**CN and DN numbers on approval.** The old code took the number when the draft was created, even though the screen said "Given on Approval", so a cancelled draft left a gap in the series. New notes get their number on approval. Old notes keep theirs.

**Rights.** New `SALES.RETURN.*` rights copied from the old note rights. `SALES.NOTE.QA` is kept (marked retired) so the copy can run. Only the Director has the new rights until the other roles are given them.

**Not included on purpose.** Reversing invoice level freight and TCS on a return, rework, a lot recall check at confirm, a Tally export of sales credit and debit notes, and expiry of old draft quantity holds were left out to keep this change focused.

## Bugs found while testing (already there before, not fixed here)

**1. Seven routes still have no permission guard or open marker.** `npm run check:permissions` lists them. They are not in the files of this PR, so they were already there. They affect whoever can reach those routes without a right check.
## Notes

- Run `npm run migrate`, then `npm run root:seed`, then `npm run seed -- --all` so the rights, series and reason codes exist.
- Running migrate on the local database also applied the two earlier pending migrations, `113_purchase_order_currency` and `113_quotation_tcs`.
- Backups taken before each migration: `db-backups/eyegen_tool-before-sales-return.dump`, `eyegen_tool-before-fg-quarantine.dump` and `eyegen_tool-before-fg-rejected.dump`.
- Local data change, not in this PR: the existing location FG-REJ was changed to the Rejected (Finished Goods) type so the Confirm screen lists it. It held no stock. Do the same on any other database where the rejected store is a plain finished goods location, and move released stock out of it first.
- The local database has one tenant and no old draft sales return notes, so the draft case in the migration was not exercised.
- Invoices issued without lot rows (older flow) cannot be returned by lot. Use a rate adjustment for them.
- If an item appears on two lines of one invoice, a return takes the rate of the first line.

## Next steps

- Reverse invoice level freight, charges and TCS proportionally on a return.
- Add rework as a QC outcome and a lot recall check at confirm.
- Export sales credit and debit notes to Tally.
- Give the other roles the new rights in Roles and Rights.

## Test plan

**Automated tests (no automated tests exist in this repo, checks below were scripts run against copies of the local database):**
- [x] `npx tsc --noEmit`: no errors.
- [x] `npm run check:permissions`: OK, all codes in use are in the catalogue, and none of the new routes are flagged.
- [x] Scenario script, run on a throwaway copy of the local database (33 checks, all passed): return Open puts goods in quarantine and FG is unchanged, return above the sold quantity, a non quarantine location, a date before the invoice and a reason of another document type are all refused, credit note refused while the return is Open, confirm refused without a pass reason or to a non FG location or with passed above returned, confirm 1 of 2 moves 1 to FG and 1 to rejected, confirm twice and cancel after Verified refused, credit above the returned quantity refused, credit note drafted with no number then approved as CN, second credit for the same line refused, cancelling an Open return empties quarantine, rate decrease gives a credit note with original and revised rate, rate increase gives a debit note numbered DN, mixed directions and a decrease beyond the line value refused, a cancelled draft keeps no number, additional charge uses the charge type with 18 percent split into CGST and SGST.
- [x] Migration 114 run twice on a throwaway copy: second run changes nothing, the two existing returns became Verified and stayed linked to their approved credit notes, 14 reason codes seeded.
- [x] Automatic credit note, second scenario on a throwaway copy: Confirm then `createCreditNoteForReturn` gave a linked CREDIT draft for 2 pieces (47.20) with no number, a second call returned nothing, and the return showed 1 credit note with 2 credited. This run also used the new `FG_QUARANTINE` and `FG_REJECTED` locations.
- [x] Read only check on the local database: an undelivered invoice is refused with `INVOICE_NOT_DELIVERED`, and the old Hold location is refused with `LOCATION_INVALID` on a delivered invoice.
- [ ] `npm run build`: not run, only the type check. The build step only copies the migration and seed folders on top of `tsc`.
- [ ] Reason code create, edit and deactivate endpoints: not called directly, only the list through the screen. Covered by the type check and the shared pattern copied from the charge master.
- [ ] Print PDFs of a return and of a credit note with the new fields: not opened.

**Manual checks (local):**
- [x] The screens were driven against a second copy of the app (separate ports) on a throwaway database, see the frontend PR for what was seen.
- [ ] Approval settings for credit and debit notes (multi level, amount rules): not set up, so only the default one step approval was exercised.
- [ ] A second tenant: not available locally, so the tenant seeds were checked by running them on the one tenant only.
