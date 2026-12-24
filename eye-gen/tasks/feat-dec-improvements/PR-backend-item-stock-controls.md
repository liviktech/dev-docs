# 2026-12-22 - item-stock-controls (backend)

**Companion PR**: `eyegen-tool-frontend` - `<frontend PR link>` (screens for the changes below). Merge and deploy both together, backend first. The stock list can now return rows with no `updatedAt`, which the old frontend does not expect.

## Summary

A "QC Required" item could be approved with no QC template, a draft item could not change its type, the reorder level only showed up in one report, and purchase lines had no way to know the minimum order quantity. This PR blocks approval until the template is active, lets a draft change type, adds reorder status to the stock list and returns the minimum order quantity in the item lookup. It builds cleanly, and the type change, code reuse and reorder rules were checked against the dev database. A blocked approval was not tried end to end.

**A minimum order quantity block is not included on purpose** - the server does not reject a quantity below the minimum. A warning on screen was what was asked for.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/130_item_free_code.sql` (new) | Table `master.item_free_code` with tenant RLS. Holds item codes released by a draft type change |
| `src/modules/master-config/item/item.service.ts` | QC template check on approve, draft type change, code reuse, cost centre follows a new category, QA template save, `minOrderQty` in lookup |
| `src/modules/master-config/item/item.repository.ts` | Queries for released codes, "is this item used anywhere", code and type change, removing sections the new type does not have, `min_order_qty` in lookup |
| `src/modules/master-config/item/item.routes.ts` | New `PUT /master-config/items/:id/qc-templates`, guarded by `MASTER_DATA.ITEM.APPROVE_QA` |
| `src/modules/master-config/item/item.controller.ts` | Handler for the new route |
| `src/modules/master-config/item/item.schema.ts` | `skuType` accepted on update |
| `src/modules/master-config/item/item.types.ts` | `qcTemplateGap` on item detail, `minOrderQty` on lookup |
| `src/modules/master-config/item/item-workflow.ts` | `requiredQcType` (FQC for FG, IQC for others) and `usesGtin` |
| `src/modules/master-config/document-sequence/document-sequence.repository.ts`, `document-sequence.service.ts` | Check whether a released code still fits the current number format |
| `src/modules/quality/qc-template/qc-template.repository.ts`, `qc-template.service.ts` | Filter the criteria check by type and status, drop unfit draft templates on a type change, rename template codes to the new item code |
| `src/modules/inventory/inventory-balance/inventory-balance.repository.ts` | By-item list now includes items that have a reorder level and no stock, returns reorder status and takes `belowReorder` |
| `src/modules/inventory/inventory-balance/inventory-balance.schema.ts`, `inventory-balance.service.ts`, `inventory-balance.types.ts` | `belowReorder` query, `availableQuantity`, `reorderLevel`, `reorderStatus`, nullable `updatedAt` |
| `src/modules/reports/inventory/shared/inventory-report.sql.ts` | Shared SQL for available stock and reorder tracked items |
| `src/modules/reports/inventory/reorder-alert/reorder-alert.repository.ts` | Uses the shared SQL, so the report and the Stock page agree |

## Why

The QC warning on item save could be ignored all the way to approval, so an item could reach use with nothing to inspect it against. Draft items are meant to be correctable, but the type was fixed once saved. The stock screen gave no hint that an item was due for reorder. The real work was the type change, because the item code, sections, QC templates and number series all depend on the type.

## How

**Approval check**: `approveItem` refuses with `ITEM_QC_TEMPLATE_MISSING` or `ITEM_QC_TEMPLATE_NOT_ACTIVE` at every approval step while the required template has no active version with criteria. The item detail returns `qcTemplateGap` so the screen can explain it first.

**QA can add the template**: the new route saves only the QC templates, and only while the item is `AWAITING_QA`. The rest of the item stays frozen.

**Type change**: only on a `DRAFT` that is not a revision and is not used in another table. The usage check reads the foreign keys on `master.item` from the database catalog, so new tables are covered without code changes. Everything runs in one transaction.

**Released codes**: the series counter is never wound back. The old code is saved, and the next new item of that type takes it first, if it still fits the series format.

## Decisions made

**Keep released codes in a table.** Winding the series counter back was rejected because a later item may already hold a higher number, which would create duplicates.

**Block the type change instead of cleaning up.** When the item is used in a BOM, routing, supplier list or stock, or has an active template the new type cannot use, the change is refused. Removing those records silently was rejected.

**Active template, not just any template.** A draft template with criteria is not enough to approve.

## Bugs found while testing (already there before, not fixed here)

**1. Some routes have no permission guard or `// open:` marker.** `npm run check:permissions` lists 9 of them (supplier, payables reports, customer, invoice exception packing). None are routes this PR adds. They were not reviewed here.

## Notes

- Run migration 130 before the new code serves requests. It was applied on the dev database.
- The QA role needs both `MASTER_DATA.ITEM.APPROVE_QA` and `QUALITY.TEMPLATE.APPROVE`, or it can add a template but not activate it. No new permission codes are added.
- The branch commit message only mentions the `belowReorder` filter, but the commit holds all the changes in the table above.
- Draft items with a reorder level are also marked on the Stock page, the same as in the Reorder Alert report.

## Next steps

- Add a minimum order quantity warning to purchase orders raised from RFQ quotations, and to the RFQ and Generate PR screens (frontend work).

## Test plan

**Automated tests (no test suite in this repo):**
- [x] `npm run build`: passed
- [x] `npm run check:permissions`: all 254 codes in use are in the catalogue

**Manual checks (local):**
- [x] Type change and code reuse rules run in a script on the dev database and rolled back: passed
- [x] Draft editing tried in the app: worked
- [x] QC template lookup on approved items, read only, on the dev database: returned an active template
- [x] Stock reorder query compared with the Reorder Alert report using temporary reorder levels, rolled back: matched
- [x] Item lookup on the dev database returned `minOrderQty` for the one item that has it
- [ ] Approval refused for a missing or draft template - no QC Required item was waiting for approval, covered only by the build and the lookup check
