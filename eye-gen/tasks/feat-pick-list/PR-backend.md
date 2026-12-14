# 2026-12-01 - optional-pick-list (backend)

## Summary

Before this PR there was no way to hand the warehouse a picking sheet for a confirmed sales order: stock was allocated to the order and then invoiced straight away. This PR adds an optional Pick List, built from the lots already allocated to a confirmed or partly delivered sales order, with a simple life cycle (Picking, then Picked, or Cancelled). An invoice can optionally point to a Picked pick list of the same order. The case that had to keep working is an invoice with no pick list, which goes through exactly the old path (the new check only runs when `pickListId` is sent). Create, mark picked and the read endpoints were checked live against the dev database; the full invoice-from-pick-list save was not yet clicked through end to end.

**Stock movement from a pick list is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/062_pick_list.sql` (new) | New `sales.pick_list` and `sales.pick_list_line` tables with forced RLS and the `tenant_isolation` policy. Lines keep a planned and a picked quantity per lot (`picked <= planned`). Adds nullable `sales.sales_invoice.pick_list_id` with a tenant-scoped foreign key and a partial index. Backfills the `PICK_LIST` document sequence (`PL{YY}{SEQ}`) for existing tenants. Idempotent. |
| `src/database/seeds/admin/002_permissions.sql` | New rights `SALES.PICK.VIEW`, `CREATE`, `EDIT`, `CANCEL`. Needs `npm run root:seed`. |
| `src/database/seeds/tenant/002_document_sequences.sql` | `PICK_LIST` sequence for new tenants. |
| `src/modules/sales/pick-list/*` (new) | Six-file module: list, next number preview, options (allocated lots per order line), list for invoice (picked and not billed on another live invoice, with picked qty per item), get, edit draft (date, remarks, picked quantities), mark picked, cancel. Also exports `assertPickListForInvoice` for the invoice service. |
| `src/modules/sales/sales.routes.ts` | Mounts the router at `/sales/pick-lists`. |
| `src/modules/sales/sales-invoice/sales-invoice.schema.ts`, `.types.ts` | Optional `pickListId` on create and update. `pickListId` and `pickNumber` on the response. |
| `src/modules/sales/sales-invoice/sales-invoice.repository.ts` | Joins the pick list for `pick_number`, writes `pick_list_id` on insert and update. |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | `prepareInvoice` checks the pick list only when one is named: same sales order, status Picked, not billed on another live invoice (the invoice being edited is excluded). |
| `src/docs/swagger/sales.swagger.ts` | The new pick list endpoints. |

## Why

The warehouse needed a list of exactly which lots and locations to pull for an order, and a way to record a short pick before billing. It had to stay optional, so teams that invoice straight from the sales order see no change. The real work was keeping it from becoming a second stock-holding document next to the allocation.

## How

**Built from the allocation**: options come from `sales.sales_order_allocation` rows with status `ALLOCATED`. Create rejects any lot not allocated to that order line (`PICK_LOT_NOT_ALLOCATED`) or more than is allocated.

**Holds no stock**: no reservation, no allocation change, no inventory movement. Delivery orders and invoices keep reading the allocation as before.

**Short picks allowed**: picked qty can be anything from 0 up to planned per line. Mark picked needs at least one line above 0 (`NOTHING_PICKED`).

**Invoice link is a check, not a calculation**: the server only validates the link. The picked quantities are copied into the invoice lines on the frontend, and the server still computes totals from the lines it receives as before.

**Cancel guard**: a pick list that a live invoice is billed from cannot be cancelled.

## Decisions made

**No stock movement or reservation on the pick list.** The allocation already reserves the lots. Moving stock again on pick would double count, and adding a new reservation layer would touch delivery orders and invoices. Picked is a record of what the warehouse did, nothing more.

**One live invoice per pick list.** A Picked pick list drops out of the invoice dropdown once a live invoice uses it, and comes back if that invoice is cancelled.

**Explicit `::varchar` casts in `setPickListStatus`.** The same parameter was used as the new status and in `CASE WHEN $3 = 'PICKED'` comparisons, so Postgres failed with "inconsistent types deduced for parameter $3" (500 on Mark as Picked and Cancel). Found live, reproduced in a rolled back transaction, fixed with casts.

## Notes

- After pulling, run the migration and `npm run root:seed`, otherwise the `SALES.PICK.*` rights do not exist and the menu stays hidden.
- Checked live on the dev Neon database: migration 062 applied, both tables have forced RLS and the policy, `pick_list_id` and its foreign key exist, the `PL` sequence exists for tenant EG, and the four rights are active. PL260001 was created for SO260030.

## Next steps

- Click through the full flow once more: Mark as Picked on PL260001, Create Invoice from it, then cancel that invoice and check the pick list is offered again.
- Maybe later: let Mark as Picked suggest the delivery order quantities too, if the warehouse asks for it.

## Test plan

**Automated tests (none in this repo):**
- [ ] No test suite exists in the backend repo, so nothing was added.
- [x] `npm run build` (`tsc`): passes.

**Manual checks (local, against the dev database):**
- [x] Read checks through the service: next number preview, list, options for SO260030, list for invoice, invoice list with the new columns. All returned as expected.
- [x] Create pick list PL260001 for SO260030 from the app: saved with status Picking.
- [x] Mark as Picked first returned a 500. Reproduced the `setPickListStatus` update in a rolled back transaction: without the cast it fails with the parameter type error, with `::varchar` it runs. Build passes after the fix.
- [ ] Mark as Picked and Cancel retried in the app after the fix - not yet clicked again by the user.
- [ ] Invoice saved with a pick list, wrong order, already billed and not picked cases - not yet run live. The checks are in `assertPickListForInvoice`.
- [ ] Invoice with no pick list - not run again live. The new code only runs when `pickListId` is sent, so the old path is unchanged.
