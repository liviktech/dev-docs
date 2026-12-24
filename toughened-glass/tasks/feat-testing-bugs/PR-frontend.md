# 2026-12-15 - booking-pi-ui-fixes (frontend)

## Summary

A batch of small UI fixes on Order Booking, Booking Details, PI Status and the Create PI form. The pinned Actions column was far too wide in several tables (and clipped its buttons in Order Booking). The order and PI previews had no logo, and the Order Booking preview left the hole totals empty. The Charges totals in the product popup sat inside the table. The PI Additional Charges name was a plain text box, and the Grand Total on the PI form lagged behind the charge amounts while the server worked out the GST. Some delete dialogs still said "Remove". The frontend build was also failing on unused declarations.

None of this was checked in a browser. The only live check is `npm run build`, which passes.

**The Download PDF buttons are not changed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

Only the changes made for this task are listed. The staged changes on this branch also include other work (FIR, work order, customer material dialog, party dialog project rows and more) that is not covered here.

| File | Change |
|---|---|
| `src/components/ui/data-table.tsx` | A pinned (sticky last) Actions column now shrinks to its content: width 1%, no text wrap, and its `size` is only the minimum width. Applies to every table that pins its Actions column. |
| `src/features/order-booking/products-tab.tsx` | Products table in Booking Details now pins its Actions column (`stickyLastColumn`). Actions `size` 110 to 75. |
| `src/features/order-booking/header-detail-tab.tsx` | Order Booking list: Actions `size` 170 to 75, and `tableClassName` changed from `table-fixed` to `w-full` (same as PI Status). |
| `src/features/enquiries/enquiries-page.tsx` | Actions `size` 130 to 75. |
| `src/features/pi-status/components/pi-status-table.tsx` | Actions `size` 140 to 75. |
| `src/features/order-booking/booking-preview-modal.tsx` | Small company logo at the top left of the title block. The TOTAL row now shows the six Hole Configuration totals (Hole, Centre Hole, Big Hole, Big Centre Hole, Cutout, Big Cutout). |
| `src/features/pi-status/components/proforma-invoice-sheet.tsx` | Same small logo at the top left of the PI sheet. |
| `src/features/order-booking/charges-table.tsx` | Charges Total, Material Total and Product Total are now a shaded footer band at the bottom of the card, bold, with label and amount in one cell ending at the Amount column. |
| `src/features/parties/party-dialog.tsx` | Project delete dialog wording changed from Remove to Delete (title, prompt, warning, button). Only this one dialog line group was touched for this task. |
| `src/features/invoices/create-proforma-invoice.tsx` | Delete Charge dialog wording (Remove to Delete). PI Additional Charges "Charge Name" is now a searchable dropdown with "+ Add New Order Charge". A charge already used on another row is hidden from the list. The Grand Total and GST show a quick estimate while the server answer is loading. Unused imports and setter removed for the build. |
| `src/features/order-charges/order-charge-dialog.tsx` | New optional `onSaved(created)` prop, called after a successful create (not on edit). |
| `src/features/order-booking/add-product-modal.tsx` | Removed the unused `handleRemoveDraftCharge` function (build fix, no behaviour change). |
| `src/features/order-booking/stock-warning-dialog.tsx` | Removed the unused `PackageOpen` import (build fix, no behaviour change). |
| `src/features/order-booking/work-order-stock-section.tsx` | Removed the unused `PackageOpen` import (build fix, no behaviour change). |

## Why

These came from review of the screens. The Actions column in Order Booking overlapped the PRODUCT header because a fixed table layout cannot grow a 75px column to fit two buttons. Sales Visits, which only has a kebab menu, was the look people wanted, and PI Status was the reference for the two-button layout. The rest were direct requests: logo on the previews, hole totals like the PI, totals under the charges like the Additional Charges table, quick add on the PI charge name, and Delete wording.

The easy part was the wording and size changes. The real work was the Actions width (it needed the shared table change plus the layout change in Order Booking) and the PI totals lag, which comes from the server round trip.

## How

**Pinned Actions width**: `DataTable` now gives the pinned last Actions column `width: 1%` and no wrapping, and keeps `size` as the minimum. Unpinned tables are untouched. Order Booking also needed `w-full` instead of `table-fixed`, because in a fixed layout the column never grows past its set width.

**Charges totals footer**: the three totals are footer rows of the same table, shaded, with a line above the first. Label and amount share one cell so they sit close together, and the cell ends at the Amount column.

**Preview logo**: an `<img>` of `/logo-mark.svg` (36px) placed top left in the title block of both sheets. Print uses the same sheet markup, so the logo prints too.

**Hole totals**: the Order Booking preview adds up each hole column across the product's size rows (plain sum, same as the PI) and shows a dash when a column is zero.

**PI charge name dropdown**: options are the active charges from the Order Charges master, plus the row's current name if it is not in the master. Picking one sets the row's name. "+ Add New Order Charge" opens the Order Charge dialog and puts the new charge's name on the row that asked for it. A name used on another row is left out of that row's list.

**Faster Grand Total**: the GST and Grand Total come from `/proforma-invoices/calculate`, which runs on every change. While the new answer loads, the form shows the last server answer plus the change in charges, taxed at the one GST rate and rounded to the nearest rupee. The server's numbers replace it as soon as they arrive. The request itself is unchanged.

## Decisions made

**The estimate only runs when every item has the same GST rate.** With mixed rates the form still waits for the server, because a single rate would give a wrong number. The estimate also only reacts to a change in charges. Other changes (like the address) wait for the server as before.

**The charge dropdown on the PI sets the name only.** It does not fill Value or Type from the chosen charge, and typing a free custom name is no longer possible (a custom name has to be created through "+ Add New Order Charge"). In Order Booking, picking a charge also fills the rate. This was not done here because it was not asked for.

**The logo is the existing `public/logo-mark.svg`.** The company record has no logo field, so every company shows the same logo for now.

**The Download PDF buttons were not updated.** Both previews build their PDF in separate code (`order-booking-pdf.ts`, and the PI PDF code), so the downloaded PDF has no logo, and the Order Booking PDF TOTAL row still has empty hole totals. The on-screen preview and Print are updated.

**The charges totals layout changed a few times while building.** The final choice is the shaded footer band inside the same card. A separate block under the table and a fixed right padding were tried and dropped because the Amount column is wider than its set size, so the padding did not line up.

## Notes

- The tooltip "Remove Project" on the row trash icon in the party dialog and the "Remove Charge" tooltip in `src/features/products/rate-form-dialog.tsx` were left as they are.
- `src/features/order-booking/header-detail-tab.tsx` and `src/features/enquiries/enquiries-page.tsx` Actions sizes were set to 120 for a while and then put back to 75 on the branch, so 75 is the final value in this PR.
- `npm run build` wrote a new `dist` folder, which is not part of the PR.

## Next steps

- Add the logo and the hole totals to the downloaded PDFs.
- Add a logo field to the company record so each company can show its own.
- Decide whether picking a charge in the PI Additional Charges should also fill Value and Type.

## Test plan

**Automated tests (no test files for these screens, build passing):**
- [x] `npm run build`: passes after removing the unused declarations (`create-proforma-invoice.tsx`, `add-product-modal.tsx`, `stock-warning-dialog.tsx`, `work-order-stock-section.tsx`). Only Vite's large chunk warning remains.

**Manual checks (local):**
- [ ] Order Booking list: Actions column holds the preview button and kebab without overlapping the PRODUCT header - not run in a browser, to be checked.
- [ ] Enquiries, PI Status, Sales Visits: Actions column is as narrow as its buttons - not run in a browser, to be checked.
- [ ] Booking Details products table: Actions stays pinned when scrolling sideways - not run in a browser, to be checked.
- [ ] Add Product popup, Charges: the three totals show as a shaded footer and end under the Amount column - not run in a browser, to be checked.
- [ ] Order Booking preview and PI preview: logo at the top left, and Print shows it - not run in a browser, to be checked.
- [ ] Order Booking preview: hole totals in the TOTAL row match the sum of the size rows - not run in a browser, to be checked.
- [ ] Create PI, Additional Charges: dropdown hides charges used on other rows, "+ Add New Order Charge" creates a charge and selects it on the row - not run in a browser, to be checked.
- [ ] Create PI: editing a charge amount updates Grand Total straight away, then settles on the server's number (check that it does not jump by more than a paisa) - not run in a browser, to be checked.
- [ ] Party dialog and Create PI: delete dialogs say Delete - not run in a browser, to be checked.
