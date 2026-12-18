# 2026-12-17 - credit-note-for-return (frontend)

## Summary

After the first sales return PR, the credit note page still let the user type a credit quantity, reason and remarks by hand, and a return could be raised again from the credit note page. The list pages had no tabs, counts or row actions, and the Sales Return button on an invoice showed even before the goods were delivered. This PR makes the credit note for a verified sales return a settlement-only screen (everything else is read only and comes from the return), adds Open, Approved and All tabs with counts and a kebab Actions column to the credit and debit note list, renames and counts the Sales Return tabs with a kebab Actions column, adds a header menu to switch between New Credit Note and New Debit Note, and fixes the Invoice # field showing a raw id.

The type check and the lint on the sales folder pass. None of this was opened in a browser, see the test plan.

**Cancel Invoice stays on every invoice on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/sales/outward/note-pages.tsx` | Credit note page with Document = Sales Return now shows a Sales Return # picker (verified returns that still have something to credit, locked when opened from a return). Invoice, Reference #, Reason Code and Remarks are read only and come from the return. Notes, attachments and Terms & Conditions are read only. A new QC Inspection card sits under Credit Note Details. Settlement stays the only thing the user enters. The old "raise a new return from the credit note page" path is removed (the return has its own page). The invoice dropdown adds the opened invoice when it is not in the first 100, so its number shows instead of the id. The page heading is the new switch menu and the form restarts when the type is switched. The credit and debit note list gets the tabs and the kebab (View, Print, Confirm, Cancel Note with a confirm window). A note that is not approved yet shows as Open instead of Draft in the list and on the detail page. The file was also reformatted by Prettier, see "Notes". |
| `src/features/sales/outward/note-form-parts.tsx` | `ReturnCreditLinesCard` is now read only: it credits what is left on every line, no quantity boxes. New `ReturnQcCard` (QC Inspected By, QC Inspected On, and a table with Item, Lot, QC Result, Moved To, Qty and Reason). |
| `src/features/sales/outward/note-switch-title.tsx` (new) | Heading with a chevron menu to switch between New Credit Note and New Debit Note, built like the Add Customer / Add Supplier heading. |
| `src/features/sales/outward/shared.tsx` | `DocumentListPage` takes optional status tabs (with counts from the list), and an Actions column. New `RowActionsMenu` (the kebab) and `RowAction` type. `Page` takes an optional `customHeader`. |
| `src/features/sales/outward/helpers.tsx` | New `actionsColumn` helper that builds the Actions column. |
| `src/features/sales/outward/api.ts` | The list hook accepts `creditable` and returns the optional `statusCounts` (new `DocumentPage` type). |
| `src/features/sales/returns/returns-page.tsx` | Tabs are now Open, QC Verified and All, each with a count. New Actions kebab: View, Print, Create Credit Note (verified returns), Confirm QC and Cancel (open returns). Confirm QC loads the return and opens the same QC window as the detail page. Cancel asks first. |
| `src/features/sales/components/print-button.tsx` | New `PrintPreview` (the PDF preview on its own), used by the print button and by the list kebabs. The print button behaves the same. |
| `src/features/sales/invoices/invoice-view-page.tsx` | The Sales Return button shows only when the invoice is issued and its dispatch status is Delivered. |

## Why

The credit note for a verified return should only be about how the credit is settled. QC already decided what passed and failed, so the reason, remarks, lines and the QC result are shown from the return and not typed again. That also stops a second credit note being made for a return that was already credited. The tabs, counts and kebabs make the two lists work like the other document lists. The invoice rules follow the flow: goods can only come back after they were delivered.

## How

**Credit note for a return**: Choosing Sales Return in Document shows the Sales Return # picker. The values sent to the server (reason code, remarks, reference, notes) are taken from the return, and the lines are every line with something left to credit. The return picker asks the list for `creditable=true`, so returns that are fully credited do not show.

**List tabs and counts**: `DocumentListPage` shows the tabs when it is given them and reads the count of each from `statusCounts` in the list response. The credit and debit note tabs are Open (not approved yet), Approved and All. The tab is local state, the sales return tab stays in the URL as before.

**Kebab actions**: Each list builds its own action list from the row and the user's rights, so an action only shows when the row and the user allow it. Confirm on a note is the same approve call the detail page uses.

**Heading switch**: The credit note page is keyed by its type, so switching between credit and debit remounts the form and starts it clean.

## Decisions made

**Cancel Invoice is kept on every invoice.** It was hidden for anything but a draft invoice for a short while, then put back because the user wanted it. Only the Sales Return button is limited (delivered invoices only).

**This brings back a Sales Return # picker on the credit note page.** The first sales return PR removed one so both pages used the same fields. Now that the credit note for a return is a settlement-only screen, the picker is needed again. The Sales Return page itself is unchanged.

**Confirm in a note kebab means approve.** There is no separate confirm step for a credit note, so Confirm moves an Open note to Approved. If the approval settings need more than one approver, the note stays Open until the last one approves.

**Open is only a label for DRAFT.** The server status is still DRAFT. The list shows Open so it matches the tab name.

**The kebabs are only on the credit and debit note list and the sales return list.** Other list pages were not touched.

## Notes

- `note-pages.tsx` was run through Prettier by mistake. The repo has no Prettier config, so the whole file was reformatted with the default width. The behaviour is the same, but the diff for this file is much bigger than the real change. Review it with whitespace ignored, or look at the pieces listed in "What changed".
- `src/routeTree.gen.ts` was not touched, no route was added.

## Next steps

- The reports still do not show the new flow well (the returns register has no credit status or move locations, credit notes by reason counts approved notes only, nothing reads the settlement so a refunded credit note still looks like a credit on the account, and sales analysis does not deduct returns). The returns register is the best one to do first.
- Add the same kebab Actions column to the other sales list pages if wanted.

## Test plan

**Automated tests (none added):**
- [x] `npx tsc -p tsconfig.app.json --noEmit`: passes
- [x] `npx eslint src/features/sales`: passes
- [ ] No unit or component tests exist for these screens, so none were added or run.

**Manual checks (local):**
- [ ] Credit note for a verified return, tabs, counts, kebab actions, the heading switch and the Invoice # fix were not opened in a browser. Only the type check and the lint cover them.
