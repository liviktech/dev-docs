# 2026-12-10 - supplier-approval-evaluation (backend)

## Summary

Before this PR a supplier was only active or inactive, so nothing stopped us buying a critical item from a supplier nobody had checked (ISO 13485 clause 7.4). This PR adds supplier class and MSME details, an approval status with history, supplier documents with expiry dates, a Certificate of Analysis per received lot, a purchase block for unfit suppliers, and scored supplier evaluations. It also adds a cross-site request check, updates vulnerable packages, and lets the Director act on their own entries. The case that had to keep working is buying with blocking switched off (the default), which only warns, and this was checked live on a copy of the dev database.

**Customer class, Udyam / MSME details and TDS on customers are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/078_supplier_msme_class.sql` (new) | Udyam number, MSME category and supplier class (Critical / Non-critical) on suppliers. Existing suppliers start as Non-critical. |
| `src/database/migrations/079_customer_class_msme_tds.sql`, `080_drop_customer_class_msme.sql`, `081_drop_customer_tds.sql` (new) | 079 adds customer fields, 080 and 081 drop them again. Net change on customers is nothing. |
| `src/database/migrations/082_supplier_approval.sql` (new) | Approval status (Pending, Approved, Conditional, Blocked), review-by date and approval history. All existing suppliers start as Pending. |
| `src/database/migrations/083_supplier_documents.sql` (new) | Tables for supplier documents and for certificate files on a goods receipt line. Files up to 5 MB. |
| `src/database/migrations/084_supplier_blocking_switch.sql` (new) | History of the blocking switch, newest row wins. Off by default. |
| `src/database/migrations/085_supplier_evaluation.sql` (new) | Supplier evaluation scores, suggested status, decision, reason and review date. |
| `src/database/migrations/086_director_may_verify_own.sql` (new) | Drops the two database checks that stopped a person verifying their own purchase payment or sales receipt. |
| `src/database/seeds/admin/002_permissions.sql` | New right `PURCHASE.SUPPLIER.APPROVE`. |
| `src/modules/purchase/supplier/*` | New fields, approval change and history endpoints, evaluations-due list, next evaluation date on the supplier list, filters by class and approval status. |
| `src/modules/purchase/supplier-document/*` (new) | Upload, list and remove supplier documents. ISO Certificate and Licence need an expiry date. A renewal is a new row, so old versions stay. |
| `src/modules/purchase/supplier-control/*` (new) | Pre-check for a supplier and item list, 30-day expiry alerts, and the blocking switch (Director only). |
| `src/modules/purchase/supplier-evaluation/*` (new) | Score preview, save evaluation (which sets the approval status) and score history. |
| `src/modules/purchase/purchase-order/*` | Runs the supplier check on both ways of creating a PO. Adds the on-time delivery figures used by evaluation. |
| `src/modules/purchase/goods-receipt-line/*` | Runs the supplier check on a receipt with no PO. Adds the certificate upload routes. |
| `src/modules/purchase/purchase.routes.ts` | Mounts the new routers. |
| `src/modules/quality/qc-inspection/*` | Adds the rejection figures per supplier used by evaluation. |
| `src/modules/quality/qc-template/qc-template.service.ts` | Bug fix: saving an item could create an unwanted draft QC template, because criteria were compared as text and the database returns keys in another order. |
| `src/modules/purchase/purchase-payment/*`, `src/modules/sales/sales-receipt/*`, `src/modules/production/sterilization-batch/*` | The Director may verify their own payment or receipt and release a batch they ran. Every other role still cannot. |
| `src/shared/attachments/document-attachment.ts` | Size limit can now be set per document type (default stays 1 MB). |
| `src/shared/party/*`, `src/shared/validators/india-ids.ts` | GSTIN is now checked by checksum, not just shape. Udyam format and "Udyam and category go together" rules. |
| `src/middlewares/origin-check.middleware.ts` (new) | Rejects writes sent from a website that is not in `CORS_ORIGIN`. |
| `src/app.ts` | Wires in the origin check and allows 8 MB request bodies on the two upload paths only. |
| `src/modules/sales/customer/customer.types.ts` | no real change |
| `package-lock.json` | Package updates to clear known vulnerabilities. |

## Why

The client requirement (RFQ: ERP Settings and Charges, supplier evaluation table) asks for an Approved Supplier List, documents with expiry dates, blocking of purchase orders for critical items, 30-day expiry alerts and periodic re-evaluation. The real work was the rules around blocking and scoring. The tables themselves are simple.

## How

**What gets checked**: only items marked as critical (`item.attributes.isCritical`). The supplier must be Approved or Conditional, and have a Questionnaire, ISO Certificate, Quality Agreement and Licence that are present and not expired.

**Blocking switch**: when it is on, a PO or a receipt with no PO fails with `409 SUPPLIER_NOT_ELIGIBLE` and lists every reason. When it is off, the same reasons come back as warnings from `POST /purchase/supplier-control/check`. Receiving against a PO that was already issued is never blocked.

**Approval**: changing status needs a reason. Conditional needs a future review date. Blocked can only go back to Pending. A person cannot approve a supplier they created, except the Director.

**Evaluation score**: quality 50% (from incoming inspection rejections), on-time delivery 30%, complaint response 20% (rated 1 to 5 by hand). A part with no data is left out and the weights are scaled up. 80 or more suggests Approved, 60 or more Conditional, below that Blocked. A different decision needs a reason. The next evaluation is due after 1 year for Critical and 2 years for Non-critical suppliers.

## Decisions made

**Blocking ships switched off.** All existing suppliers start as Pending, so blocking from day one would stop purchasing. The Director turns it on after reviewing suppliers.

**Customer class, MSME and TDS were removed from customers.** The 45-day MSME rule and TDS matter for what we pay suppliers. Nothing on the sales side used them. The add and drop migrations are both kept because 079 had already been applied locally.

**The Director is not restricted.** This was asked for. The database checks had to be dropped (086) because the database cannot tell who the Director is. It does remove a second-person check that an ISO 13485 auditor may ask about.

**The stage operator and QC inspector rule is unchanged.** It is about two different people being assigned to one production run, not about a Director right.

## Bugs found while testing (already there before, not fixed here)

**1. Invoice ignores the chosen date format.** The invoice query in `sales-invoice.repository.ts` never reads `date_format_snapshot`, so the invoice screen and PDF always show `Dec 10, 2026`. `pick-list.repository.ts` has the same omission (seen in code, not run). Affects anyone who picked another date format.

**2. Export invoice PDF has no INR value.** It shows the currency and exchange rate only, while the screen shows the INR value. Affects export customers and accounts.

**3. Product reference code is not printed.** The sales order and invoice PDFs show the SKU only. Affects anyone who relies on the reference code on paper.

## Notes

- Run `npm run migrate` and then `npm run root:seed` (for the new approve right). Other roles need the right granted in Roles and Access.
- Merge this before the frontend PR. The new screens call endpoints that only exist here.
- `dev` already has other migrations numbered 078 and 079 (`078_sales_order_free_quantity.sql`, `079_quotation_expected_delivery.sql`). Migrations are tracked by file name, and all applied cleanly on the local database.
- Supplier documents and certificates are stored as base64 in the database, so database size will grow with uploads.
- The local database user is a superuser, so row-level security on the new tables was not exercised.

## Next steps

- Fix the three bugs above (all small).
- Add a GST certificate and bank proof document type for non-critical suppliers.
- Send expiry and re-evaluation reminders by e-mail (today they show on screen only).

## Test plan

**Automated tests (the repo has no test suite, so build and checks only):**
- [x] `npm run build`: passes.
- [x] `npm run check:permissions`: OK, 207 codes in use, all in the catalogue.
- [x] `npm audit --omit=dev`: 0 vulnerabilities.

**Manual checks (local, throwaway scripts against a copy of the dev database, Director login):**
- [x] Supplier and customer: saved with no GSTIN, wrong GSTIN rejected, Udyam without category rejected, class defaults to Non-critical.
- [x] Blocking off: PO to a Pending supplier only warned. Blocking on: refused with every reason listed.
- [x] Approved with no documents: refused. All four documents in date: PO accepted. Expired ISO: refused. Renewed: accepted.
- [x] Conditional: needs a future review date, warns but allows. Blocked: refused, and cannot jump straight to Approved.
- [x] Non-critical item: never blocked.
- [x] Receipt with no PO from a blocked supplier: refused. Receipt against an issued PO: accepted.
- [x] Certificate of Analysis attached to a received lot.
- [x] Expiry alert shown for a document expiring in 20 days.
- [x] Evaluation: preview, reason required when the decision differs, history saved, next date 1 year (Critical) and 2 years (Non-critical).
- [x] Director approved a supplier they created, and verified their own sales receipt and purchase payment.
- [ ] Any login other than the Director - not set up. The restriction for other roles is only covered by reading the code.
- [ ] Director releasing a sterilisation batch they ran - needs a full production run, not done.
- [ ] Origin check rejecting a foreign website - not re-run in this final round.
