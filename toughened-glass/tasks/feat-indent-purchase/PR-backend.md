# 2026-12-18 - indent-po-approval-remarks-and-line-edits (backend)

## Summary

Approvers could not leave a note when approving an Indent, a Purchase Order or a Purchase Bill. A Purchase Order made from indents also had to keep exactly the product, glass and size of its indent lines, and its discount could only be typed in rupees. A manual "Fixed" charge on a Sales Order product was saved as a "per unit" charge, so it came back as "1 NOS" when reopened.

This PR adds approval remarks to the Indent, Purchase Order and Purchase Bill approvals. It lets a Purchase Order line change its product, glass, colour, thickness and sheet size (the indent is never touched). It adds a Percentage or Amount type for the order line discount. It also keeps a manual Fixed charge as Fixed.

The creator's own remarks, the indent lines, and the discount amount that other screens read did not change. The flows were tested in the browser. The three new migrations were applied by the author.

**Adding or removing part of an indent on a Purchase Order is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/294_procurement_approval_remarks.sql` (new) | Adds a nullable `approval_remarks` column to `inventory.indent_request` and `inventory.purchase_request`. |
| `src/database/migrations/295_purchase_request_item_discount_type.sql` (new) | Adds `discount_type` (AMOUNT by default) and `discount_percent` to `inventory.purchase_request_item`, with a check that keeps the two consistent. |
| `src/database/migrations/296_purchase_bill_approval_remarks.sql` (new) | Adds a nullable `bill_approval_remarks` column to `inventory.inventory_purchase`. |
| `src/modules/procurement/procurement.schema.ts` | New `approveSchema` (optional approval remarks, trimmed, up to 500 characters, empty becomes none). Order lines can carry their own product, glass, colour, thickness, sheet size and a discount type with its value. |
| `src/modules/procurement/procurement.routes.ts`, `procurement.controller.ts` | The approve routes for Indent and Purchase Order validate the new body and pass the remarks on. |
| `src/modules/procurement/procurement.service.ts` | Approvals store the remarks. Creating or editing a Purchase Order from indents now saves each line with its own product and size, checks a changed line like an indent line, and refuses two changed lines that land on the same product and size. The discount in rupees is worked out from the percentage. |
| `src/modules/procurement/procurement.repository.ts` | Order lines are saved and read with their own spec columns, discount type and percent. Approvals write the remarks. A "changed from indent" flag is returned with each order. |
| `src/modules/procurement/procurement.types.ts` | Types for the new fields (`approvalRemarks`, line spec, discount type and percent, `changedFromIndent`). |
| `src/modules/inventory-purchase/inventory-purchase.schema.ts` | New `approveBillSchema` (optional approval remarks, same rules). |
| `src/modules/inventory-purchase/inventory-purchase.routes.ts`, `inventory-purchase.controller.ts` | The approve-bill route validates and passes the remarks. |
| `src/modules/inventory-purchase/inventory-purchase.service.ts` | Approving a bill stores the remarks. Reopening a bill clears them. Purchase items now return the ordered and billed quantity of their order line, and the purchase returns the approval remarks. |
| `src/modules/inventory-purchase/inventory-purchase.repository.ts` | The item query joins the order line and adds the ordered quantity and the quantity billed so far on that line. |
| `src/modules/inventory-purchase/inventory-purchase.types.ts` | Types for `orderQuantity`, `orderBilledQuantity` and `billApprovalRemarks`. |
| `src/modules/order-booking/order-booking.repository.ts` | A manual charge set to Fixed is saved as Fixed (quantity 1, amount = rate) instead of per unit. |
| `src/shared/constants/error-messages.ts` | Messages for the new Purchase Order line checks. |
| `tests/purchase-request-line-spec.test.ts` (new) | Checks for the new schemas. |

## Why

Approvers asked to leave a reason or note with an approval, and to see it later on the details screen. Buyers also need to fix a product, glass or size on the order itself when the supplier cannot give what the indent asked for, without editing the indent. The discount type came from the same screens, where a flat rupee value was awkward for percentage deals. The Fixed charge bug showed up while checking the Charges section of Add Product.

The approval remarks were the easy part. The real work was letting an order line differ from its indent line while still linking back to it, and checking a changed line the same way an indent line is checked.

## How

**Approval remarks**: each of the three approvals takes an optional `approvalRemarks`. It is saved in its own column, so the creator's remarks are never overwritten. The last approval wins. Reopening a bill clears its remarks.

**Order lines have their own spec**: an order line starts with its indent line's product, glass, colour, thickness and sheet size. The request can change any of them. Fields left out keep the old value. The indent line stays the link only and is never changed. The unit always stays the indent's.

**Checking changed lines**: only a line whose spec really changed is checked (active purchase product, thickness, glass type and colour from the masters, and the matching item is found). Lines nobody touched are left as they are, so an old order is never refused for something the user did not change. A changed line cannot land on the product and size of another line, because the two could not be told apart when buying.

**Changed from indent**: the order list returns a flag when any line differs from its indent line, for the history icon on the screen.

**Discount type**: for PERCENT the percentage is stored and the rupee discount is worked out on the server (rounded to the paisa). `discount_amount` is still the rupee value, so everything that reads it works as before. Existing lines are AMOUNT.

**Ordered and billed per line**: a saved purchase item now returns the order line's ordered quantity and what has been billed on that line, so the screen can show Ordered, Billed and Balance.

**Fixed charge**: only the stored type changed. The amount is still quantity (1) times the rate.

## Decisions made

**Whole indents only.** A Purchase Order still takes an indent as a whole. Sending only some lines of an indent is refused with a clear message, as are lines that are not from the chosen indents. Partial indents were not asked for.

**No cap on the order quantity.** A Purchase Order line can be above its indent quantity. It only has to be a whole number of sheets above zero.

**Remarks column per approval, not one shared column.** Indent, Purchase Order and Purchase Bill each keep their own approval remarks, so one never overwrites another.

**Old manual Fixed charges are not rewritten.** Charges saved before this change stay stored as per unit. No data migration, because the amount is the same and only the label differs.

## Bugs found while testing (already there before, not fixed here)

**1. Failing tests in modules this PR does not touch.** The full backend run has 7 failing tests: the dashboard routes rights test, the expense routes test (DELETE needs `EXPENSE_DELETE`), several `pi-reminders` tests, and `list-paging-schemas` (it cannot load the missing `dispatch-plan` module). They are not in any file changed here. They were not re-run on a clean branch.

**2. Saved purchase balance ignores Close Balance.** On a saved purchase, Balance is ordered minus billed on that line. It does not look at a closed balance. This matches how the older order screens count billing.

## Notes

- Migrations 294, 295 and 296 were applied by the author. Nothing in this repo applies them.
- Purchases with no link to an order line (older ones) return no ordered or billed quantity, so the screen shows a dash there.

## Test plan

**Automated tests (new file 11 passing, full suite 1488 passing and 7 failing in untouched modules):**
- [x] `tests/purchase-request-line-spec.test.ts`: lines with no spec still work, a line's own quantity, remark, product, glass and size are taken, quantity above the indent is allowed but must be whole sheets above zero, a bad size and a repeated indent line are refused, approval remarks are trimmed and limited to 500 characters, a discount in rupees or a percentage with its type is accepted, a percentage stays between 0 and 100 with at most 2 decimals, and a discount needs a rate.
- [x] `npx tsc --noEmit`: clean.
- [ ] Full backend suite: 7 failing tests in untouched modules (see bug 1 above).

**Manual checks (local):**
- [x] Approve an Indent, a Purchase Order and a Purchase Bill with remarks and see them on the details screens.
- [x] Create and edit a Purchase Order from indents with changed product, glass and size, and see the changed-from-indent icon.
- [x] Update Order Status with an Amount and a Percentage discount.
- [x] Part purchase from an order shows Ordered, Billed and Balance, and a quantity above the balance is blocked.
- [x] Save a manual Fixed charge on a product and reopen it as Fixed.
