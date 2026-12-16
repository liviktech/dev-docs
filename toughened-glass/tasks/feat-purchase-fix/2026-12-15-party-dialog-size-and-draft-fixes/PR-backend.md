# 2026-12-15 - party-dialog-size-and-draft-fixes (backend)

## Summary

When a Proforma Invoice (PI) had an item with no GST set up in Items, the calculate call and the save both failed with one message and the user could not go on. This PR lets the PI screen send a Tax Profile that the user picked for such an item, and the backend uses that GST percentage to work out the tax and total. When items are still missing GST, the error now also says which items they are, so the screen can ask for each one. Editing a PI keeps the GST it was saved with. The PI details read also did not return the saved tax figures, so the view modal worked the tax out again at a default 18%, and that is fixed. The rest of the day's work was frontend only.

The picked Tax Profile is **not saved back to the item master** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/shared/gst/line-tax-resolver.ts` | `resolveBookingItemsTax` takes an optional map of item id to Tax Profile code. An item that cannot be taxed on its own and has a picked profile is taxed with that profile's GST percentage. The error for items still missing GST is now a `BadRequestWithDetailsError` (same `PI_ITEM_TAX_MISSING` code) that lists them. |
| `src/shared/gst/line-tax-resolver.ts` (same file) | It also takes the GST already saved on the PI being edited, and keeps that for an item that still has no GST of its own. |
| `src/modules/proforma-invoice/pi-tax.service.ts` | `PiTaxRequest` has an optional `gstOverrides` list and an optional `piCode`. With a `piCode` the saved lines of that PI are read and passed to the resolver. |
| `src/modules/proforma-invoice/proforma-invoice.schema.ts` | The calculate body and the create PI body accept an optional `gstOverrides` list of item id and Tax Profile code. The calculate body also accepts `piCode`. |
| `src/modules/proforma-invoice/proforma-invoice.controller.ts` | The calculate endpoint passes `gstOverrides` and `piCode` on. |
| `src/modules/proforma-invoice/proforma-invoice.repository.ts` | Saving a PI passes `gstOverrides` and the PI code to the same tax calculation. An empty item code or HSN code is saved as blank (null) on the PI line. The PI details read now also returns the tax method, interstate flag, discount, CGST, SGST, IGST and round off saved on the PI. |

## Why

The PI screen used to stop at "an item has no Tax Profile" and tell the user to go to Items. The team wanted the user to be able to choose the GST percentage right there, from the master list, and see the tax and total update. The tax maths already existed, the real work was letting the rate come from the request for those items only.

## How

**Picked rate only where needed**: an item that already has a valid HSN, Tax Profile and percentage is taxed as before. The picked profile is looked at only for an item that fails that check, so a stale pick cannot change an item that is set up properly.

**Checks on the picked profile**: it must exist for the company, be active, and have a standard GST percentage. If not, the request is refused with a message naming the glass and the profile.

**HSN code**: if the item has an HSN code it is kept. If it has none, the line is saved with a blank HSN. The picked profile only supplies the percentage.

**Same rule on calculate and save**: both go through `calculatePiTax`, so the figures the screen shows and the figures saved come from the same code. The totals the form sends are still not trusted.

**Error details**: the missing-items error carries a list of `<order booking item id>|<glass description>` entries so the screen can show one dropdown per item. The message text is unchanged.

**Editing keeps the saved GST**: when a PI is edited, an item with no GST in Items keeps the rate and HSN saved on that PI's line, so the user is not asked again. An item that has GST in Items still uses the master rate, and a pick made on the form wins over both.

**Saved tax in the PI details**: the details read did not select the tax method, interstate flag and the saved tax columns. The screens treat a PI without them as an old single-rate PI and tax it again at 18% within the state. They are now selected, so the view modal, preview and PDF show the saved figures. For PI-20261215-116 the saved figures were 12% IGST of 633.01 and a total of 5908.00, while the modal showed 949.52 GST and 6225.00.

**No database change**: the PI line columns for HSN, item code and GST rate were already nullable, so no migration is needed.

## Decisions made

**The pick applies to this PI only.** It is not written to the item or its Tax Profile. Writing it would change tax for every later PI from a choice made in a quick form, and the Items screen is where that should be decided. The user is asked again on the next PI until Items is fixed.

**Existing error code kept.** The code `PI_ITEM_TAX_MISSING` and its message are unchanged, only a details list was added, so any caller that only reads the message works as before.

## Notes

- The details read is also used for the PI preview and PDF, so they now show the saved GST too.
- Only the backend type check was run. The new request and the save with a picked rate were not run against a database or the browser. The shared Neon database was not used.
- Final invoices and other places that read item tax were not changed.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit` in the backend: passes with no errors.
- [ ] No unit test was added for the picked-rate path. Not done, to be covered by the manual checks below.

**Manual checks (local):**
- [ ] Calculate a PI with an item that has no Tax Profile and no pick. Not run yet. Expect the missing-items error with the item listed.
- [ ] Calculate the same PI with a pick (for example 18%). Not run yet. Expect tax lines at 18% and matching totals.
- [ ] Edit a PI saved with a picked rate. Not run yet. Expect no GST prompt and the same tax and total.
- [ ] Open the PI details for PI-20261215-116. Not run yet. Expect 12% IGST of 633.01, round off -0.10 and a total of 5908.00.
- [ ] Save the PI with the pick and reopen it. Not run yet. Expect the line GST rate and amounts to match the screen.
- [ ] Send an inactive or unknown Tax Profile code. Not run yet. Expect a refusal naming the profile.
- [ ] A PI where every item has its own Tax Profile. Not run yet. Expect no change from before.
