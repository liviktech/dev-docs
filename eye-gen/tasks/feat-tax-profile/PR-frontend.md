# 2026-12-01 - tax-profile-supply-type (frontend)

## Summary

Before this PR, the item and charge screens had a fixed list of GST slabs, additional charges never carried GST, sales documents always showed GST as CGST + SGST even for other states and exports, the supply type was only a loose field on quotations, and every purchase return waited in Pending Approval. This PR adds the Tax Profiles tab under Master Data > Charges and uses those profiles in every GST dropdown, adds a shared supply type to quotation, sales order and invoice, shows IGST when the delivery state differs from the company's state (or the supply is an export), and adds a Return Type (QC Rejected Stock or Accepted Stock) to purchase returns. `npm run build` passes and ESLint shows nothing new on the changed files; the screens were not clicked through in a running app in this session.

**Auto-creating a purchase return from an IQC "Return to Supplier" decision is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/master-data/tax-profiles/*` (new) | Tax Profiles list page, form, drawer, API, queries and types (`useActiveTaxProfiles`, `taxProfileLabel`). |
| `src/features/master-data/charges/charges-module-page.tsx` (new), `charges-tabs.ts` (new) | Master Data > Charges is now two tabs, Tax Profiles and Other Charges, kept in `?tab=`. |
| `src/routes/master-data/charges.tsx` | Uses the tabbed page and validates the `tab` search param. |
| `src/features/master-data/charges/charge-form.tsx`, `charge-drawer.tsx`, `charges-page.tsx`, `types.ts` | Charge has a Tax Profile dropdown ("No GST" allowed, a deactivated profile still shows). List shows a Tax Profile column. Page title is now "Other Charges". |
| `src/features/master-data/charges/document-charges.ts` | A charge row now starts with its tax profile's GST % and keeps whatever GST % the user sets, instead of always 0. |
| `src/features/master-data/items/quick-add.ts`, `quick-add-fields.tsx`, `item-details.ts`, `view-fields.ts`, `view-fields-grid.tsx`, `src/features/master-data/types.ts` | Item "GST Rate %" / fixed slabs replaced by a Tax Profile dropdown (new `taxProfile` field kind). Lookup type gains `taxProfileId` and `taxProfileName`. |
| `src/features/lookups/queries.ts` | Re-exports `useActiveTaxProfiles`. |
| `src/features/purchase/purchase-bills/purchase-bill-form-page.tsx`, `types.ts` | Line Tax column offers the active profiles' rates (plus 0 and the line's own rate) instead of the hard-coded `GST_RATES`, which is removed. |
| `src/features/purchase/purchase-bills/gst-states.ts` | New `gstStateCodeOf` (state name or "33 - Tamil Nadu" to a 2-digit code). |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx` | Picking an item, or a line prefilled from a reorder suggestion, fills HSN and Tax % from the item master. |
| `src/features/purchase/rfqs/components/quotation-entry-page.tsx` | A supplier quotation not entered yet proposes each line's Tax % from its item's tax profile. |
| `src/features/master-data/company-profile/company-profile.ts` | Company details gain `stateCode` (from GSTIN, else state). |
| `src/features/sales/components/supply-type.ts` (new) | Supply type options and helpers (`isExportSupply`, `isTaxFreeSupply`, `applySupplyTax`, `supplyTypeLabel`). |
| `src/features/sales/components/use-supply-type-tax.ts` (new) | When the type changes to Export Without Tax, lines and charges go to 0%; when it changes back, they take the item / charge master rate again. |
| `src/features/sales/components/use-inter-state-supply.ts` (new), `sales-tax.ts` | `isInterStateSupply`, `splitGst` and helpers that pick the delivery state (shipping address, else billing). |
| `src/features/sales/quotations/*` | Supply Type dropdown is a real field (default Regular) and re-taxes lines on change. Place of supply follows the chosen shipping address. Totals card, GST breakup, info cards and print show IGST when inter-state or export. |
| `src/features/sales/sales-orders/*` | Supply type on the order drawer and view. Each charge row has a GST select and the charges block shows "GST On Charges". Print and totals use IGST when needed. |
| `src/features/sales/invoices/*` | Invoice type uses the shared options and is taken from the chosen sales order. Place of supply uses the delivery state. View, totals and print show IGST when needed. GSTIN "Validated" badge removed from the invoice view. |
| `src/features/sales/components/sales-document-print.tsx` | Printed GST breakup and tax lines switch between CGST + SGST and IGST. |
| `src/features/sales/delivery-orders/delivery-order-form-page.tsx`, `delivery-info-cards.tsx`, `delivery-overview-sections.tsx` | Delivery challan totals show IGST for an inter-state delivery. |
| `src/features/gst-einvoice/gst-print.tsx`, `types.ts` | e-Invoice print handles the new `EXPWP` type ("Export with payment of tax"). |
| `src/features/purchase/returns/types.ts`, `status.ts`, `api.ts`, `queries.ts` | `returnSource`, `movedToStockQuantity`, `freeStockQuantity`, `RETURN_SOURCE_LABEL`. Eligible GRN / line calls and cache keys include the source. Create toast says "sent for approval" when the return is pending. |
| `src/features/purchase/returns/purchase-return-create-dialog.tsx` | Return Type toggle (QC Rejected Stock / Accepted Stock). Columns, empty states and the button ("Create" or "Submit For Approval") follow the type. |
| `src/features/purchase/returns/purchase-return-detail-page.tsx` | Shows Return Type. "QA" wording removed from the approval labels and modal. Lines show Moved To Stock or QC Rejected. Dispatch text names the right stock locations. |
| `src/features/purchase/returns/purchase-returns-page.tsx` | Return Type column. Tabs are Pending Approval, Approved, Cancelled, and the page opens on Pending Approval. |
| `src/features/purchase/goods-receipt-detail-page.tsx` | Return button shows when the GRN has rejected qty or accepted stock to return, and opens the dialog on the matching type. |

## Why

The TL asked for GST rates to come from named Tax Profiles managed in one place, and for documents to show the right tax split. A sale to another state or an export is IGST, not CGST + SGST, and the old screens always printed CGST + SGST. The supply type (Regular, Export With Tax, Export Without Tax) is decided on the quotation and has to flow to the order and the invoice. For purchase returns, the backend now approves QC-rejected returns on creation and adds a separate flow for sending back stock that passed QC, so the UI needed a way to pick which kind is being raised.

## How

**One source for rates**: every GST dropdown (item, charge, purchase bill, charge rows on sales documents) reads `useActiveTaxProfiles`. A value saved earlier that is no longer in the active list still shows, so opening an old record never blanks it.

**Inter-state check in one place**: `isInterStateSupply(companyStateCode, placeOfSupply, isExport)` decides CGST + SGST vs IGST. Unknown states count as intra-state, same as before. A quotation with its own company copy is judged against that copy.

**Form matches what the server saves**: totals cards run `applySupplyTax` on the rows, so an Export Without Tax document shows 0 GST before saving, the same as the server will store.

**Return type picked up front**: the create dialog loads eligible GRNs and lines for the chosen type only, so the quantities shown are the ones the backend will allow.

## Decisions made

**Tax Profiles live as a tab under Charges, not a new menu entry.** They share the Charges view permission, so no new menu or permission was needed.

**Supply type stays editable on each document.** It is copied from quotation to order to invoice, but a user can still change it; when they do, the line and charge rates are adjusted (0% for bond / LUT, master rate back for a taxed type).

**Pending Approval tab kept and moved first.** Only Accepted Stock returns land there now, but they still need a decision, so the tab is the work queue and opens by default.

**IQC auto-return left out.** Creating a return automatically from an IQC "Return to Supplier" decision was discussed and left out on request.

## Bugs found while testing (already there before, not fixed here)

**1. ESLint error in `purchase-bill-form-page.tsx` line 353.** `setDestState` is called inside a `useEffect` (react-hooks "setState synchronously within an effect"). That effect was there before this PR and is not touched by it. It does not break the build but fails a strict lint run.

## Notes

- Items and charges that have no tax profile yet propose no GST on new lines. Each tenant needs its profiles created and assigned after the backend migration runs.
- The two React Compiler warnings on `form.watch` in `purchase-order-create-page.tsx` and `quotation-entry-page.tsx` were there before this PR.

## Next steps

- Click through every screen listed in the test plan once the backend migrations are applied.
- Ticket for auto-creating a purchase return from an IQC "Return to Supplier" decision, if the team wants it later.

## Test plan

**Automated tests (none in this repo):**
- [ ] No unit tests exist in this repo (`package.json` has no `test` script).
- [x] `npm run build` (type check and Vite build): passes.
- [x] `eslint` on all changed and new files: 1 error and 2 warnings, all in code this PR did not touch (see "Bugs found while testing" and "Notes").

**Manual checks (local):**
- [ ] Master Data > Charges: add, edit and deactivate a tax profile, set it on a charge and an item - not checked in a running app in this session.
- [ ] Quotation to sales order to invoice with each supply type, checking GST goes to 0 for Export Without Tax and comes back when switched to Regular - not checked live.
- [ ] Delivery address in another state shows IGST on quotation, order, challan, invoice and the printed copies - not checked live.
- [ ] Purchase returns: QC Rejected return lands in Approved, Accepted Stock return lands in Pending Approval, the GRN page button opens the right type, and the list opens on Pending Approval - not checked live.
