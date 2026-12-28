# 2026-12-23 - regulatory-documents (frontend)

**Companion PR**: `eyegen-tool-backend` - `<backend PR link>` (tables, rights and API for regulatory documents). Merge and deploy the backend first, or the Regulatory tab shows errors.

## Summary

Company Profile showed licence numbers in one card, with nowhere to keep the certificates. It now has two tabs, General and Regulatory. Regulatory holds the company's documents, with their dates, files, renewals and history, and a page to define document types. The item Licence No. is now a dropdown, and an expired country registration shows a red box that says the invoice cannot be saved. The screens were checked in the browser on a throwaway local database.

**Reminders and notifications are not included on purpose** - they were ruled out for this task.

**Registration No. on an item is still typed on purpose** - it is given by a foreign country for that one item, so there is no list to choose from.

## What changed

| File | Change |
|---|---|
| `src/features/master-data/regulatory/` (new) | Document list, add and edit, document page with status, files, entries and history, document types list and form, and the warning for a different number |
| `src/routes/master-data/company-profile*.tsx` (6 new, 1 changed) | Pages for the above, and the open tab is kept in the address |
| `src/routeTree.gen.ts` | Generated, no need to review |
| `src/features/master-data/company-profile/company-profile-page.tsx` | Two tabs. Leaving General with unsaved changes asks first |
| `src/features/master-data/company-profile/licences-card.tsx`, `registration-rows.ts` (new), `use-moved-fields.ts` (new) | Statutory Registrations on General. Numbers kept as documents are left out. Additional Information is removed unless an old value is saved |
| `src/features/master-data/company-profile/quick-view*` (3 new) | Key Licences & Registrations: up to six numbers. GSTIN, PAN and CIN are always shown |
| `src/features/master-data/company-profile/company-profile.ts`, `profile-parts.tsx` | Small additions for the above |
| `src/features/master-data/items/quick-add-fields.tsx` | Licence No. is a dropdown of the licences in force |
| `src/features/sales/components/registration-warning.tsx` | Red box for expired, yellow box for not registered |
| `src/features/sales/invoices/*`, `proforma-invoices/proforma-invoice-form-page.tsx` | Say what is blocked on each page |
| `src/components/document/bank-notes-attachment-card.tsx`, `document-viewer.tsx` | The shared attachment box and viewer are reused, so other pages that use them get the simpler preview too |
| `src/components/ui/info-tip.tsx` (new), `src/components/layout/leave-dialog.tsx` (new) | Info icon, and the shared leave dialog |
| `src/components/layout/*`, `src/components/ui/truncated-text.tsx`, `src/features/auth/permissions.ts` | Small support changes: breadcrumbs, tooltip on cut text, the new rights |
| `src/features/master-data/items/items-page.tsx`, `src/features/master-data/types.ts`, `src/features/quality/templates/*`, `src/routes/quality/templates.tsx` | Separate small change in its own commit: QC column shows the template code, status filter removed |
| `src/features/sales/quotations/min-price-warning.tsx`, `quotation-lines-grid.tsx`, `src/features/reports/price-variance-columns.tsx` | Same separate commit: price warning no longer moves the line fields |

## Why

A licence number alone does not help in an audit. The team needs the certificate, its dates and its history in one place, set up by the company itself.

## How

**Forms follow the type**: the fields on Add Document come from the rules of the chosen document type.

**Numbers stay in one place**: once a number is moved into a document it is edited there. General no longer shows an input for it.

**Same Number As**: a type can be marked as the certificate of the GSTIN, PAN or CIN. A different number then shows a warning, and Print On Sales is turned off for that type.

**Rights**: view, edit and manage types are separate. The Director has them by default.

## Decisions made

**GSTIN, PAN and CIN stay on General.** Regulatory only shows them, because invoices and e-invoices use the profile numbers.

**An old licence number on an item is kept.** It shows as "No Active Document" until another one is chosen.

## Notes

- The leave dialog buttons on all forms now read Stay and Leave.
- Receipts and the on-screen quotation print still use the old drug licence number from the profile after it is moved into a document.
- `src/features/master-data/items/view-fields-grid.tsx` was already unused before this change. It is left as is.

## Next steps

- Read the drug licence from the register on receipts and the on-screen quotation print.

## Test plan

**Automated tests (no test files):**
- [x] `npx tsc -b --noEmit`: passed
- [x] `npx vite build`: passed
- [x] `npx eslint` on the changed files: passed

**Manual checks (local, throwaway database):**
- [x] General and Regulatory tabs. Stay keeps the typed values, Leave drops them, and no question is asked when nothing changed
- [x] Choose Numbers: GSTIN, PAN and CIN cannot be removed
- [x] GST Certificate with another number: the warning shows, and it goes away when the numbers match
- [x] Item Licence No.: lists only licences in force, and keeps an old typed number
- [x] Invoice edit, invoice view and new proforma invoice with an expired registration: the red box shows, and saving is refused with the reason
- [ ] Phone width for the last screens - not checked again after the latest changes
