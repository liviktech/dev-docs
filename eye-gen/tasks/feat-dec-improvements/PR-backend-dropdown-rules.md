# 2026-12-18 - dropdown-rules (backend)

## Summary

Several dropdown rules from the client sheet were not enforced. Unsellable and unpurchasable items could be saved, export documents could go out without an HSN code, and a customer with overdue invoices could still have orders confirmed. This PR adds those checks and returns what the screens need to show warnings. They were checked with rolled-back calls against the local database, not through the screens.

**Payment term master, customer price list, private label, country registration and sample budget are not included on purpose** - see "Next steps" below. They need new masters, new fields or client answers.

## What changed

| File | Change |
|---|---|
| `src/modules/master-config/item/item.repository.ts` | Item lookup also returns In Sales, In Purchase and the minimum sale price. |
| `src/modules/master-config/item/item.service.ts` | Maps the three new lookup fields. |
| `src/modules/master-config/item/item.types.ts` | Types for the three new fields. |
| `src/modules/master-config/item/item-usable.ts` | Two new checks: items can be purchased, items have an HSN code. |
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | A new PO (direct or from a quotation) rejects items not marked In Purchase. |
| `src/modules/sales/quotation/quotation.repository.ts` | The sellable count now leaves out items not marked In Sales. Used by quotations and sales orders. |
| `src/modules/sales/quotation/quotation.service.ts` | Error message only. |
| `src/modules/sales/proforma/proforma.ts` | An export proforma needs HSN codes on all items. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | An export invoice needs HSN codes, checked on save and again on issue. |
| `src/modules/sales/sales-order/sales-order.repository.ts` | New query for a customer's overdue invoices. |
| `src/modules/sales/sales-order/sales-order.service.ts` | Confirm is blocked for overdue invoices, with the Director override. Draft detail returns the overdue figures. |
| `src/modules/sales/sales-order/sales-order.types.ts` | Type for the overdue figures. |

## Why

These are rules from the client's "Dropdown Rules" sheet (task T20) that could be built on data we already store.

## How

**Server is the guard**: the screens hide items, but the save and confirm checks are what stop them, so imports and API calls are covered too.

**Missing section means allowed**: an item with no sales or purchase section counts as marked, so older items do not disappear.

**One override for two blocks**: credit limit and overdue use the same Director reason, saved in `credit_override_reason`. No migration.

**Overdue**: an issued invoice past its due date with money unpaid, after receipts, adjusted advance and approved credit or debit notes.

## Decisions made

**Advance orders skip the overdue block.** The sheet exempts advance terms, and there is no payment term master yet. So a new-flow order with any advance % above 0 is exempt. Old-flow orders are not, because they do not wait for the advance.

**Existing override is kept.** The sheet says block. The client chose to keep the override with a reason.

## Notes

- No migration and no new permission.
- A draft quotation or order with an item later unticked from In Sales cannot be saved or confirmed until it is ticked again or removed.
- Customers who already have overdue invoices will be blocked at confirm from the day this is deployed.
- `GET /sales/sales-orders/stock-availability` already existed. The frontend now uses it, with no backend change.

## Next steps

- Payment term master (T18), then the payment term rules.
- Customer price list, private label items, sample budget.
- Country registration block, after a fixed country list is added.

## Test plan

**Automated tests (no test suite in this repo):**
- [x] `npx tsc --noEmit`: passes

**Manual checks (local):**
- [x] Item with In Sales off is not counted as sellable, and saving a real draft quotation with it returns `ITEM_NOT_SELLABLE` (rolled back)
- [x] In Purchase off returns `ITEM_NOT_PURCHASABLE`, on is allowed (rolled back)
- [x] Cleared HSN returns `ITEM_HSN_REQUIRED` from the check function (rolled back)
- [x] Draft order of a customer with overdue invoices: confirm without reason returns `CUSTOMER_OVERDUE`, non-Director is refused, Director with reason confirms, customer with 50% advance confirms (rolled back)
- [ ] Export proforma and export invoice blocked for a missing HSN - not run end to end, only the check function was
- [ ] PO creation blocked through the API - not run, only the check function was
