# 2026-12-11 - direct-po-and-order-status-pricing (backend)

## Summary

A purchase order could only be made from an approved indent, and the Order Status step saved only the supplier and the order placed date. This PR lets a purchase order be created directly with no indent (the supplier is asked for at creation), and lets Order Status save a rate, a rate unit (Per Sheet or Per SQM) and a discount for each product line. The existing indent to purchase order flow, the approval flow and the rights are unchanged. The new screens were checked in the browser, and the new backend code was also run against a scratch local database.

**Making the rate and discount mandatory is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/262_direct_purchase_order.sql` (new) | Lets `purchase_request.indent_id` and `purchase_request_item.indent_item_id` be empty, and adds a `required_date` to the purchase order. |
| `src/database/migrations/263_purchase_request_item_pricing.sql` (new) | Adds `unit_cost`, `cost_unit` and `discount_amount` to the purchase order lines, with a check that keeps them valid. |
| `src/modules/procurement/procurement.schema.ts` | New create and update schemas for a direct purchase order. The Order Status schema now takes an optional `items` list with the rate, unit and discount of each line. |
| `src/modules/procurement/procurement.service.ts` | New `createDirectPurchaseRequest` and `updateDirectPurchaseRequest`. Order Status saves the line pricing in the same transaction as the supplier. The normal edit of an indent based order now refuses a direct order with a clear message. |
| `src/modules/procurement/procurement.repository.ts` | The purchase order queries now join the indent and its lines with a LEFT JOIN, so an order with no indent still loads. New insert and update for a direct order and a save for line pricing. The order and its lines now return `isDirect`, `requiredDate`, `unitCost`, `costUnit` and `discountAmount`. |
| `src/modules/procurement/procurement.types.ts` | Types follow the above: indent fields can be empty, plus the new fields. |
| `src/modules/procurement/procurement.routes.ts`, `procurement.controller.ts` | Two new routes, `POST /procurement/purchase-requests/direct` (needs the PO Add right) and `PATCH /procurement/purchase-requests/:id/direct` (needs the PO Edit right). |
| `src/shared/constants/error-messages.ts` | Four new messages for the direct order and the discount check. |
| `tests/inventory-route-rights.test.ts` | Lists the two new routes and their rights. |

## Why

The team wanted to raise a purchase order for something that has no indent, and to have the agreed rate and discount recorded when the order is placed so the purchase screen does not start empty. The real work was the indent link: a lot of the purchase order code assumed every order has an indent, so those joins had to be loosened without changing what indent based orders return.

## How

**Direct purchase order**: it is a normal purchase order row with no indent. It keeps its own request date, required date and supplier. Its lines are checked with the same rules as indent lines (product, glass type, thickness and size). It gets a PO number from the same sequence, starts as Pending, and goes through the same approve, order status and convert to purchase steps. It can be edited only while Pending and before a purchase exists, the same lock as other orders.

**Same rights**: no new rights were added. The two new routes use the existing PO Add and PO Edit rights.

**Order Status pricing**: the rate, unit and discount are optional. The checks are: a rate needs a unit, a discount needs a rate, no negative numbers, the line must belong to this order, and the discount cannot be more than the line amount (quantity times rate, or area times rate for Per SQM). A line with no size skips the discount check because it has no area. Sending a line with no rate clears its pricing. Leaving `items` out leaves every line as it is.

**Same unit values as a purchase**: `cost_unit` uses `PER_PIECE` and `PER_SQM`, the same values a purchase line uses, so the values pass to the purchase screen without any conversion.

**Kept the same on purpose**: the indent to purchase order create and edit, the approve, cancel and reopen steps, the supplier and order placed date checks, and the rule that one indent makes one purchase order.

## Decisions made

**Empty indent link, not a hidden indent.** A direct order simply has no indent. The other option was to quietly create an approved indent for every direct order. We did not do that because it would fill the indent list with records nobody made.

**Supplier is required for a direct order only.** An order from an indent still gets its supplier later in Order Status, as before.

**Pricing is optional for now.** The rate and discount can be left blank so the supplier and date can still be saved. It can be made mandatory later with a small change in the schema check.

**Pricing is not carried when a pending order's lines are rewritten.** Editing a pending order rewrites its lines, which clears any pricing. This is fine because pricing is saved only after approval, and an approved order is locked.

## Notes

- Migrations 262 and 263 must be run on any database before this code is used. The new screens will fail without them.
- The new service functions were run against a scratch local database (not the shared one) with all 263 migrations applied.

## Next steps

- Make the rate and discount mandatory if the team decides to.

## Test plan

**Automated tests (all passing):**
- [x] `tests/inventory-route-rights.test.ts`: all 103 cases pass, including the two new routes with their rights.
- [x] Type check (`tsc --noEmit`): no errors.

**Manual checks (local):**
- [x] Scratch database, all 263 migrations applied: created a direct order, listed it, edited it (header and lines), approved it and saved the order status. It showed as direct with no indent, with the supplier and required date.
- [x] Scratch database: a bad supplier was refused, editing a direct order with the indent endpoint was refused, and editing after approval was refused (locked).
- [x] Scratch database: an indent based order still created and edited as before.
- [x] Scratch database, order status pricing: saved rates and discounts, cleared a line, left lines alone when `items` was not sent, and refused a rate without a unit, a discount without a rate, a negative rate, a discount above the line amount, and a line from another order.
- [x] Checked in the browser with the frontend PR: direct order, New PO screen and Order Status pricing all worked against this backend.
