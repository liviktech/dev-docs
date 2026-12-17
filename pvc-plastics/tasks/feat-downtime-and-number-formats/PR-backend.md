# 2026-12-16 - downtime-and-number-formats (backend)

## Summary

There was no way to record that production on a work order had stopped. Also, number formats and document numbers were not fully separated by company, the sequence lookup used only the document type code. This PR adds downtime records on work orders, makes every number lookup work per company, and adds APIs to add a missing number format.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/023_tenant_scoped_numbering.sql` (new) | Makes document codes and numbers unique per company, and changes `core.next_document_number` to take the company id |
| `src/database/migrations/024_work_order_downtime.sql` (new) | New table `production.work_order_downtime`, with at most one open downtime per work order |
| `src/modules/production/production.validation.ts` | Validation for a downtime (no future times, end after start, reason required) |
| `src/modules/production/work-order.service.ts` | Add and update downtime, overlap check, downtime data in list and details, finish is blocked while a downtime is open |
| `src/modules/production/production.routes.ts` | `POST /work-orders/:id/downtimes` and `PATCH /work-orders/:id/downtimes/:downtimeId` |
| `src/modules/settings/settings.routes.ts` | `GET /sequences/available` and `POST /sequences` to add a number format |
| `src/shared/utils/sequence.ts` | Generate and preview now take the company id |
| `src/shared/utils/party.helper.ts` | Passes the company id for customer and supplier codes |
| `src/database/seed.ts`, `src/database/seedProduction.ts` | Conflict target is now company and code |
| `src/modules/inventory/inventory-lot/inventory-lot.service.ts` and `.routes.ts` | Company id for lot numbers, and the existing lot check is limited to the company |
| `src/modules/items/item/item.service.ts` and `item.routes.ts` | Company id for item codes, and the existing lot check is limited to the company |
| `src/modules/accounts/*`, `expense/*`, `hr/*`, `purchase/*`, `sales/*` | Only pass the company id to the number functions |

## Why

Production stops for reasons like a machine breakdown or power cut, and this needs to show on the work order. For numbering, each company should have its own formats and its own running numbers. The real work is in the two migrations and the downtime rules, most other files are a one line change.

## How

**Downtime rules**: a downtime can only be added or changed while the work order is In progress. The work order row is locked first, so two users cannot create overlapping entries. An empty end time means production is still stopped.

**Closing a downtime**: only an open downtime can be updated. A closed one is history.

**Numbering**: every call to generate or preview a number now passes the company id. The migration replaces single column unique rules with unique indexes on company and column.

**Adding a format**: the API lists document types the company has no format for, with suggested values. Adding one that already exists returns a conflict.

## Decisions made

**Downtime belongs to the work order.** Work orders have no production stages, so downtime is not split by stage.

**Same permission as approve and finish.** No new permission was added for downtime.

**No edit or delete of closed downtimes.** This keeps the history as recorded.

## Next steps

- Downtime report across work orders, if needed.

## Test plan

**Automated tests (no tests run, build only):**
- [x] `npm run build` (`tsc`): passed
