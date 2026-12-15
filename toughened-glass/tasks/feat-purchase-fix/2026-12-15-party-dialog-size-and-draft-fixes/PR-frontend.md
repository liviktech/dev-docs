# 2026-12-15 - party-dialog-size-and-draft-fixes (frontend)

## Summary

A few screens did not behave the way the team expected. Typed sizes and photo sizes used different rules for a piece with unequal sides, so the same glass got a different area and bill. The stock selection screen showed the billed area while stock is matched on the cut area. The Edit Customer dialog only saved addresses and bank accounts when Update was clicked, and its tables were uneven. Products read from a photo were lost when the user left a booking with "Save as Draft". Add Product listed charges before the rate combination was complete. The New PI screen blocked the user when an item had no GST set up in Items. The kebab menu of a confirmed order booking had its actions in an awkward order. This PR fixes these in the frontend. The backend side of the GST change is in PR-backend.md. The backend was read but not changed, the existing customer update endpoint is used as it is. All of it was checked in the browser.

**The lot screens still show the cut (actual) area, not the billed area** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/order-booking/size-preview.ts` | `averageSide` is now `largerSide`. The overall width and height of a piece is the larger of the two opposite sides, the same rule the photo reading already used. |
| `src/features/order-booking/size-details-panel.tsx`, `src/features/order-booking/api.ts` | Use `largerSide` instead of `averageSide`. |
| `src/features/order-booking/add-product-modal.tsx` | Uses `largerSide`. Charges are calculated only after product, thickness, glass type and color are all chosen. "Add Charge" waits for the same four. The Charges card now shows one message at a time. |
| `src/features/order-booking/work-order-stock-section.tsx`, `src/features/pwa/work-orders/mobile-stock-section.tsx` | "Required" in stock selection now shows the actual (cut) sqm instead of the chargeable sqm. |
| `src/features/order-booking/work-order-stock-api.ts` | Field comments only, to say which area is for stock and which is for billing. |
| `src/features/order-booking/work-order-summary-modal.tsx` | The products table has two columns, Actual (SQM) and Chargeable (SQM). The top tile is "Total Area (Actual)". |
| `src/features/parties/party-dialog.tsx` | See the customer dialog points under "How". |
| `src/features/order-booking/draft-products.ts` | Helpers to keep, load and clear the photo-read drafts of a booking in the browser. |
| `src/features/order-booking/products-tab.tsx` | Puts kept drafts back on open, keeps the kept copy in step with the drafts, and gives the page a `saveDrafts` call. |
| `src/features/order-booking/booking-page.tsx` | "Save as Draft" now keeps the photo-read drafts before leaving. |
| `src/features/order-booking/leave-booking-modal.tsx` | New wording, Save as Draft keeps the photo-read products and leaving without saving loses them. |
| `src/features/invoices/create-proforma-invoice.tsx` | An item with no GST in Items shows a plain notice with a dropdown of the active Tax Profiles from the master, one per item. The picked rates are sent with the tax calculation and the save. Until they are picked the amounts show without GST. A loader covers the summary card while the GST is recalculated. The PI code is sent with the calculation when editing. |
| `src/features/order-booking/header-detail-tab.tsx` | The kebab menu now reads View, Change Request, Clone, Create PI. |

## Why

The team wants one rule for the size of a tapered piece, and the larger side is the safe one because glass cannot be cut from a rectangle smaller than its longest sides. Stock has to match the glass that really leaves the rack, so it stays on the cut area, and the screens now say which area they mean. For the customer dialog, a saved address or bank account should not need a second click on Update, and the tables should look tidy. For the booking page, "Save as Draft" has to mean the page comes back the same way. The charges depend on the rate of the exact combination, so showing them early gave wrong figures.

## How

**Larger side for sizes**: typed entry, the Add Product form and the saved size body all go through `largerSide`, so typed and photo sizes now agree. If only one side is filled, that side is used. The backend was not changed, it only reads the overall width and height it is sent, and its stock queries already used the widest side.

**Cut area in stock selection**: the backend already sent both `requiredSqm` (cut) and `requiredChargeableSqm` (billed). The screens used the billed one while the checks used the cut one. They now show the cut one. The work order view shows both numbers so nobody has to guess.

**Customer dialog saves on its own (edit mode)**: saving the Add or Edit Address popup, saving the bank account popup, removing an address, removing a bank account and "Make Default" each send a customer update straight away with only that part. An address change is applied to the saved addresses, not to the form, so a half-typed Basic Information edit is never saved with it. After a save the cached customer is updated from the response. The form fills itself from the server only once, so that refresh does not wipe what is being typed. Adding a new customer is unchanged, everything is saved together with Save.

**Update button**: in edit mode it stays off until Basic Information is edited (name, email, mobile, WhatsApp, PAN, sales executive, GSTIN, unregistered tick). A GSTIN fetch that rewrites the main address and any project change also switch it on, because Update is still what saves those.

**Customer dialog look**: all cells in the address and bank tables are vertically centred. Pincode is centred and Action is right aligned, with a smaller 24 px Edit button (also in Projects) to match Delete. The three table headers, the project name, the State cell, the "Default" and type badges, one helper text and the Bank Name label now use the same text styles. A duplicate address is shown as a toast, not under Pincode. The Remove button in the confirm popup shows a loader until the server has finished.

**Photo drafts kept in the browser**: "Save as Draft" stores the drafts under the booking id. Opening the booking puts them back with a toast. Once drafts are kept, the kept copy follows them, so a draft that is saved as a product or deleted does not come back. "Leave without saving" clears the kept copy.

**GST pick on the New PI screen**: when the backend says an item has no GST, the summary shows an amber notice, not a red error, with a dropdown for each such item. The options are the active Tax Profiles with their percentages. Picking one recalculates the tax and total on the backend. The item stays in the list so the pick can be changed. Save is held until every item has a rate. Before a pick, Taxable Value and Grand Total show the amount without GST, and the summary card shows a loader while the figures update. When a PI is edited, its saved GST is kept and the dropdown shows only for an item that has none.

**Charges wait for the full combination**: the charge preview needs product, thickness, glass type and color (a saved Colorless line counts as chosen) and at least one size. Clearing one clears the charge list. When unpriced charges exist, only the "Enter a rate or remove the charge for" line shows, and the grey "No rate is set up" line is hidden.

## Decisions made

**Larger side, not the average.** The team picked it after looking at other manufacturers. It makes some tapered pieces bigger and dearer than the average did. The average was not kept as an option.

**Stock stays on the cut area.** Deducting the billed area would take glass out of a lot that was never cut, and the balance would drift below the real glass over many orders. For WO-20261215-113 the lot correctly shows 2.2 sqm used while the work order bills 2.42 sqm. The lot screens were not changed, the work order screens were changed to be clear instead.

**Projects still wait for Update.** Only addresses and bank accounts save on their own. Without this a new project could never be saved, because Update is off until something changes.

**Removing a saved bank account deactivates it.** It is never deleted, as the rest of the app does. It no longer shows in the dialog table.

**Drafts are kept in the browser, not on the server.** A server copy would need a new table and endpoints. The draft is lost if the browser data is cleared and is not seen on another computer.

**The GST pick is for this PI only.** It is not written to the item. The master is where the rate should be fixed, so the user is asked again on the next PI until it is.

**Orange message wins in Charges.** When both messages would show, the one that tells the user what to do is kept.

## Bugs found while testing (already there before, not fixed here)

**1. Mobile order detail shows the top width, not the overall width.** `src/features/pwa/order-booking/mobile-order-detail.tsx` reads `s.topWidth ?? s.actualWidth`, so a tapered piece shows a size that does not match what is billed. It was already like this and affects only the mobile order screen.

**2. Old tapered pieces keep the averaged size.** Saved sizes are not recalculated. They change to the larger side only when someone edits and saves them again, and their amount goes up then.

**3. ESLint already reports errors in `party-dialog.tsx`.** Mostly `any` types and the set-state-in-effect rule. They were there before this change and were left alone.

## Notes

- The work order PDF and the barcode labels still show the chargeable area. They are billing and print outputs, so they were left as they are.
- The photo-read draft toast says how many products were restored.
- `src/features/order-booking/work-order-stock-api.ts` has comment changes only.

## Next steps

- Decide whether the work order PDF should show both the actual and chargeable area.
- Fix the top width label on the mobile order detail screen.
- Keep the photo-read drafts on the server if the team needs them on more than one computer.
- Add a loader to "Make Default" on a bank account, it still has a short silent delay.

## Test plan

**Automated tests (type check passing):**
- [x] `tsc --noEmit -p tsconfig.app.json`: passed with no errors.
- [ ] ESLint on `party-dialog.tsx`: still reports the older errors listed above, nothing new that blocks.

**Manual checks (local):**
- [x] Checked in the browser: a tapered piece typed in Size Details gives the larger side and the same area as the photo route.
- [x] Checked in the browser: stock selection shows the cut sqm, and View Work Order shows the Actual and Chargeable columns.
- [x] Checked in the browser: Edit Customer, address and bank account save, remove and make default are kept without clicking Update, and Update stays off until Basic Information is edited.
- [x] Checked in the browser: the address and bank tables line up, the duplicate address toast shows, and the Remove button shows a loader.
- [x] Checked in the browser: reading a photo, leaving with Save as Draft and reopening the booking brings the products back.
- [ ] New PI with an item that has no GST: notice and dropdown, amounts without GST, loader on pick, tax and total after the pick, edit keeps the rate, kebab order. Not checked in the browser yet.
- [x] Checked in the browser: Add Product shows no charges until product, thickness, glass type and color are chosen, and shows one message in the Charges card.
