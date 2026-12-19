# 2026-12-19 - size-rows-totals-and-rate-charges (frontend)

## Summary

In Add Product on a Sales Order, each size row had to be saved with a tick icon, and the Material, Charges and Product totals only appeared after a charge existed or the hole fields were filled. The size table also started empty, with no quick way to repeat a row. On the Product master, a new rate started with an empty Charges table even when the product's routing already named work centres that have charges.

This PR makes the size rows work like the purchase screens: every row is editable in place, with no tick. It shows the totals as soon as the sizes and rate are filled. It opens the size table with 5 blank rows once the product is chosen, and adds a Clone button to each row. It limits Qty to 1 per row when Fabrication, Grinding or Polishing charges apply. It also fills a new rate's Charges table with the charges of the routing's work centres.

The size fields, the charge calculation, the save payload and the existing rate screens keep working as before.

**The Qty limit is checked on the screen only, not on the server** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/order-booking/size-details-panel.tsx` | The single draft row and its tick are replaced by always-editable rows. Typed values wait in the row until the cursor leaves a field, then a complete, valid row goes to the product and the charges recalculate. New rows keep their place and their focus when they join the product. Add Row adds a row, Enter in the last field of the last row adds the next one, Delete removes one (a saved row asks first). Errors show under the row after Save. The panel reports the glass amount of the typed rows. A Clone action copies a row below itself. Choosing the product on a new product opens 5 blank rows. Untouched blank rows are ignored on Save. Qty is limited to 1 when Fabrication, Grinding or Polishing charges apply. |
| `src/features/order-booking/entry-table.tsx` | Rows can carry their own input cells and an error line, with Clone and Delete as the only actions. The old tick path is still in the file but is no longer used by the size table. |
| `src/features/order-booking/add-product-modal.tsx` | The Charges table and its Material, Charges and Product totals show as soon as there is a size row, even with no charges yet. Material Total comes from the typed sizes, Charge Per and rate. A charge calculation error shows above the table instead of replacing it. `handleAddSize` accepts the row's existing id. Passes the "open with blank rows" setting for a brand-new product. |
| `src/features/products/rate-form-dialog.tsx` | A new rate starts with the active charges linked to the routing's work centres, in routing order, with the rate left blank. An edited rate keeps its own charges. |
| `src/features/products/product-dialog.tsx` | Passes the routing's work centre codes to the rate popup. |
| `src/lib/messages/errors.ts` | New message for the one-piece-per-row rule. |

## Why

The tick icon was an extra step that the purchase screens do not have. The totals were hidden behind the charges and hole fields, so a user entering sizes and a rate could not see the material amount. Operators enter many similar rows, so blank rows and Clone save typing. Hole, cutout, grinding and polish counts are per piece, and a row with Qty above 1 multiplies them, so a row is kept to one piece when those apply. Rates for a product with routing needed their charges typed in one by one.

The row changes were the real work: the panel had to hold rows that are not yet complete without sending them to the charge calculation.

## How

**Editable rows**: a saved row is read from the product. What is typed into it waits until the cursor leaves a field, then it is sent to the product only if the row is valid. A new row is kept in the panel until it is complete. The product never holds a half-filled size.

**Charges on leaving a field**: the charge calculation runs when a field is left, not on every key press. Dropdowns (Unit, Charge Per) commit as soon as a value is picked.

**Totals**: the glass amount is worked out from the four sides, Qty, Charge Per and rate as typed. It does not wait for the hole fields. Charges Total starts at 0 and grows as charges are calculated or entered. Product Total is the two added together.

**Blank rows and Clone**: the 5 blank rows appear once, the first time the product is chosen on a new product. They do not appear for an edit, a clone, a saved draft or a photo. A row still holding only its starting values is treated as blank and skipped on Save. Clone copies the row's current values into a new row right below it. A complete copy joins the product at once.

**One piece per row**: with Fabrication ticked, or a Grinding or Polishing charge quantity in play, a Qty above 1 typed or pasted is brought back to 1. A saved row that already holds a higher Qty is flagged when the product is saved, so it can be split into single-piece rows.

**Rate charges**: charges are matched on the work centre code of each routing step. Only active charges are used. Each row starts with the usual quantity and unit for that charge, the same as picking it by hand.

## Decisions made

**Qty limit is on the screen only.** The server still accepts a larger Qty, for example from another client. Adding a server check was left out until it is asked for.

**General charges are not filled into a new rate.** Only charges linked to a work centre in the routing are. Packing, insurance and similar charges with no work centre are added by hand as before.

**The hole work centre is not part of the fill.** It is hidden from the routing on the product screen, so its charges are not filled in.

**Blank rows are ignored, not removed.** They stay on screen so the user can type into them, and are skipped on Save. If every row is blank, Save still asks for at least one size.

**Existing rows over Qty 1 are flagged, not changed.** Rows are never reduced behind the user's back.

## Notes

- No migrations and no backend changes.
- Rate charges depend on charges having a Work Centre set in the Charge master. A charge with none is not filled in.

## Test plan

**Automated:**
- [x] `npx tsc --noEmit -p tsconfig.app.json`: clean.

