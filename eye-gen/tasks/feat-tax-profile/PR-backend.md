# 2026-12-01 - tax-profile-supply-type (backend)

## Summary

Before this PR, GST rates were loose numbers typed on each item (`gst_rate`) and each charge (`default_tax_pct`), sales documents only knew "Regular" or "Export" (and only on the invoice), and every purchase return, even one for stock QA had already rejected at IQC, had to wait for a second approval. This PR adds GST Tax Profiles as the one place rates come from, adds a shared supply type (Regular, Export With Tax, Export Without Tax) to quotation, sales order and invoice, and splits purchase returns into two kinds: QC Rejected (approved on creation) and Accepted Stock (needs approval, ships from approved stock). It builds cleanly with `tsc`.


## What changed

| File | Change |
|---|---|
| `src/database/migrations/059_tax_profile.sql` (new) | New `master.tax_profile` table (code, name, total GST %, sort order, active flag) with RLS and case-insensitive unique code and name. Adds `tax_profile_id` to `master.item_finance_view` and `master.charge` with tenant-scoped foreign keys. The old `gst_rate` and `default_tax_pct` columns are kept but no longer used. |
| `src/database/migrations/060_sales_supply_type.sql` (new) | Adds `supply_type` to `sales.quotation` and `sales.sales_order` (default `REGULAR`). Replaces the invoice type check with `REGULAR / EXPORT_WITH_TAX / EXPORT_WITHOUT_TAX` and turns old `EXPORT` invoices into `EXPORT_WITHOUT_TAX`. |
| `src/database/migrations/061_purchase_return_source.sql` (new) | Adds `purchase_return.return_source` (`QC_REJECTED` default, or `ACCEPTED_STOCK`). Approves every QC-rejected return still in `PENDING_APPROVAL` (lines get approved qty = requested qty), turning `FORCE ROW LEVEL SECURITY` off only around that backfill. |
| `src/modules/master-config/tax-profile/*` (new) | CRUD module for tax profiles: list, `/lookup` (active only, in sort order, no permission needed, for dropdowns), get, create, update, activate, deactivate. Uses the `MASTER_DATA.CHARGE.*` rights since profiles live on the Charges screen. |
| `src/modules/master-config/master-config.routes.ts` | Mounts the router at `/tax-profiles`. |
| `src/modules/master-config/charge/charge.repository.ts` | Charges are read with their tax profile joined (name and current rate); writes go through a CTE so the response also has the profile. Column refs now use the `c.` alias. |
| `src/modules/master-config/charge/charge.schema.ts`, `charge.types.ts` | `defaultTaxPct` input replaced by `taxProfileId` (nullable). `defaultTaxPct` in the response is now the profile's current rate, 0 without one. |
| `src/modules/master-config/charge/charge.service.ts` | Unknown tax profile gives `TAX_PROFILE_NOT_FOUND`. `normalizeDocumentCharges` keeps the GST % sent for each charge instead of forcing 0. |
| `src/modules/master-config/item/item-view.config.ts`, `item.repository.ts`, `item.service.ts`, `item.types.ts` | Finance view field `gstRate` replaced by `taxProfileId`. Item lookup returns `taxProfileId`, `taxProfileName` and `gstRate` (now the profile's current rate). |
| `src/shared/constants/supply-types.ts` (new) | `SUPPLY_TYPES`, `isExportSupply`, `isTaxFreeSupply`, `applySupplyTax` (sets GST % to 0 for Export Without Tax). |
| `src/shared/charges/document-charges.ts` | New `zeroChargeTaxSql` to set every charge's GST % to 0 inside the JSONB `charges` column. |
| `src/modules/sales/quotation/*` | Saves and returns `supplyType`. Export Without Tax zeroes the GST on lines and charges (`zeroQuotationTax`) before totals are worked out. |
| `src/modules/sales/sales-order/*` | Same as quotation. A sales order made from a quotation copies its supply type. |
| `src/modules/sales/sales-invoice/*` | `invoiceType` now uses the shared supply type. When it is not sent, it is taken from the sales order. Export Without Tax lines and charges are saved at 0%. |
| `src/modules/e-invoice/e-invoice.snapshot.ts`, `e-invoice.types.ts` | e-Invoice supply type is now `EXPWP` for Export With Tax and `EXPWOP` for Export Without Tax (before, every export was `EXPWOP`). |
| `src/modules/tally/tally.sources.ts` | Both export types post as IGST (state code 96), same as the old `EXPORT`. |
| `src/docs/swagger/sales.swagger.ts` | `supplyType` added to the sales order schema. |
| `src/modules/purchase/purchase-return/purchase-return.repository.ts` | Eligibility query rebuilt around a source: QC Rejected uses the approved IQC's rejected qty; Accepted Stock uses the qty moved to stock by `QC_RELEASE`, capped by the lot's free `RM_APPROVED` stock (less `RESERVED` reservations). Already returned and held quantities are counted per source. New `return_source` column on insert and list filter. `lockReturnableBalancesForLot` takes from `RM_APPROVED` (less reservations) for Accepted Stock, and from Rejected / Quarantine for QC Rejected. |
| `src/modules/purchase/purchase-return/purchase-return.schema.ts`, `.types.ts` | `returnSource` on create (default `QC_REJECTED`) and list; `source` query on the eligible GRN and eligible lines endpoints. New `movedToStockQuantity` and `freeStockQuantity` fields. |
| `src/modules/purchase/purchase-return/purchase-return.service.ts` | QC Rejected: needs GRN `QC_COMPLETED` and an approved IQC, and is approved right after creation (remark "Auto-approved: QC-rejected quantity"). Accepted Stock: any GRN that is not cancelled, stays `PENDING_APPROVAL` for `PURCHASE.RETURN.APPROVE`, and fails with `NO_ACCEPTED_STOCK` if nothing was moved to stock. Dispatch error message names the right stock kind. |
| `src/modules/purchase/purchase-return/purchase-return.controller.ts`, `.routes.ts` | Eligible lines route validates and passes the `source` query. |

## Why

The TL asked for GST rates to be managed as named profiles (Master Data > Charges > Tax Profiles) rather than free numbers on each item and charge, so a rate change is made once. Exports needed the "with payment of tax" case (e-invoice `EXPWP`) and the type had to be decided on the quotation and carried to the order and invoice, not picked again on the invoice. For purchase returns, QA already approves the rejection at IQC, so a second approval for the same rejected qty was a duplicate step; the real need for an approval is when good stock that passed QC is being sent back, which had no flow at all.

## How

**Line keeps its own copy of the rate**: a tax profile only proposes a rate. Document lines and charges still store their own `tax_pct`, so editing a profile later never changes saved documents.

**Supply type follows the chain**: quotation to sales order (copied in `createSalesOrderFromQuotation`), sales order to invoice (used when the invoice does not send its own type). It stays editable on each document.

**Export Without Tax is zero-rated on the server**: whatever rate the client sends, lines and charges of a bond / LUT supply are saved at 0% and totals are recomputed, so a stale form cannot save GST on it.

**Return source drives everything**: eligibility, returnable qty, the approval step and which stock locations dispatch takes from all switch on `return_source`. Movement type stays `PURCHASE_RETURN`, and the debit note and Tally posting are unchanged.

## Decisions made

**Old rate columns kept, not dropped.** `item_finance_view.gst_rate` and `charge.default_tax_pct` stay in the table so no data is lost, but the app no longer reads or writes them.

**Tax profiles share the Charges permissions.** No new permission codes were added; `MASTER_DATA.CHARGE.VIEW / CREATE / EDIT` cover the Tax Profiles tab. The `/lookup` endpoint is open to any logged in user because every sales and purchase form needs it.

**Charges now carry GST.** Before, `normalizeDocumentCharges` forced every charge to 0%. Now the GST % is proposed from the charge's tax profile and kept as entered on the document.

**Old `EXPORT` invoices become `EXPORT_WITHOUT_TAX`.** That is how they were already reported to the GST portal (`EXPWOP`), so the meaning does not change.

**QC Rejected returns are approved on creation, Accepted Stock returns are not.** QA already signed off the rejection at IQC. Sending passed stock back is a new commercial decision, so it still needs `PURCHASE.RETURN.APPROVE`. Existing pending QC-rejected returns are approved by migration 061 so they do not get stuck.

**Accepted Stock return reason is free text.** It uses the existing required Return Reason field; no reason category list was added.

## Notes

- Migration 059 does not copy the old `gst_rate` values into tax profiles. Until each item and charge is given a tax profile, new document lines for it propose no GST.
- Migration 061 turns `FORCE ROW LEVEL SECURITY` off and on again around its backfill, so it must run as the table owner (as `npm run migrate` does).
- Purchase return returned and held totals are counted per source, so a QC Rejected return and an Accepted Stock return on the same GRN line do not eat into each other's qty.

## Next steps

- Apply migrations 059, 060 and 061 (`npm run migrate`) on each environment.
- Create the tax profiles each tenant uses and set them on items and charges (or add a one-off script that maps the old `gst_rate` values).
- Ticket for the two left-out items: IQC dispositions per the FRD, and auto-creating a return on IQC "Return to Supplier".

## Test plan

**Automated tests (none in this repo):**
- [ ] No test suite exists in this repo (`package.json` has no `test` script), so nothing automated covers these changes.
- [x] `npm run build` (`tsc`): passes with no errors.

**Manual checks (local):**
- [ ] Run migrations 059 to 061 on a local copy - not run in this session.
- [ ] Tax profile CRUD, and an item / charge picking a profile - not checked against a running server in this session.
- [ ] Quotation with Export Without Tax saves lines and charges at 0%, the sales order and invoice made from it keep the type, and the e-invoice shows `EXPWP` / `EXPWOP` - not checked live.
- [ ] Create a QC Rejected return (should be Approved straight away) and dispatch it from Rejected / Quarantine - not checked live.
- [ ] Create an Accepted Stock return (should be Pending Approval), approve it, and dispatch it from RM Approved, with reserved stock blocked - not checked live.
