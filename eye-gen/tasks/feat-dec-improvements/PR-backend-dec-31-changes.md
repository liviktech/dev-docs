# 2026-12-31 - routing-approval-sterilization-qc-mo-delete (backend)

**Companion PR**: `eyegen-tool-frontend` (`<frontend PR link>`). Run the migrations and the admin seed, then deploy both close together. `PATCH /master-config/routing/:id/activate` is removed, so the old screens cannot activate a routing, and the new screens need the new endpoints.

## Summary

| Change | Before | Now |
|---|---|---|
| Active routing | Locked. A small fix needed a clone, and the clone could not go live while the old routing had open orders | Edited on a hidden copy and applied after approval, on the same version. The approver picks Existing or Modified for each open order |
| Stages of an order | Read live from its routing | Each manufacturing order (MO) has its own stage list |
| Routing activation | Anyone with the edit right could activate | Activation is a request that needs the new approve right |
| Sterilization cycles | Four fixed fields with no real limits | Named cycles with their own parameters and limits. The batch keeps its own copy |
| Sterilization QC | Four result fields on the batch | A QC inspection for each batch, from one common template that can be configured |
| QC templates | No list by item and no copy. A new version could not change its name or existing criteria | List by item, clone to another item, and new versions can be changed freely |
| Draft MO | Could not be deleted | Can be deleted when its sales order and indents allow it. Cancelling an MO can also cancel its indent |
| Final inspection (FQC) of an MO | No quantity was returned, so any sample size was accepted | Returns the quantity the last stage produced, and the sample cannot be more than that |

The type check and the permission check pass on the merged branch. The main flows were run on throwaway databases or copies of the local one. **They were not run again after `dev` was merged in**, except for the migrations and the indent queries. See "Test plan".

**Not included on purpose:**
- **Sterilizing a rejected batch again** - its lots stay on hold, and a run can belong to one batch only. The user will decide this later.
- **A rule that stops people approving their own routing request** - approval depends on the right only. This was the user's decision.

## What changed

All of it is in commit `bc9075b`, except the final inspection change, which is not committed yet. The merge commit `2060926` brings in `dev`.

### Routing changes and order stages

| File | Change |
|---|---|
| `src/database/migrations/142_routing_change_request.sql` (new) | The order stage list, the request with its history and choice per order, and `source_routing_id` and `revision_no` on routings. Gives every existing order its stage list |
| `src/modules/master-config/routing-change/*` (new) | Start, submit, withdraw, return, approve and discard a request, and request an activation. `order-plan.ts` decides what one order can take, `stage-diff.ts` lists the differences |
| `src/modules/master-config/routing/*` | The activate endpoint is removed. Working copies are hidden from lists, lookups and clone. A routing waiting for approval is locked. Clone now copies the sterilization settings of a stage |
| `src/modules/master-config/bom/*`, `bom-line/bom-line.service.ts` | BOMs can be changed only while their routing can. Before, only the screen blocked it |
| `src/modules/production/manufacturing-order/manufacturing-order-stage.*` (new), `manufacturing-order.*` | `GET /:id/stages`, `/:id/boms` and `/:id/routing-changes`. A new order needs an active routing and copies its active stages |
| `stage-execution/*`, `inventory-reservation.repository.ts`, `material-indent.repository.ts` | Read the stages from the order and not from its routing |

### Sterilization

| File | Change |
|---|---|
| `src/database/migrations/140_sterilization_cycle.sql` (new), `seeds/tenant/015_sterilization_cycle.sql` (new) | Cycles, parameters, version history and the batch's own copy. Every company gets a default "Standard EO Cycle" |
| `src/database/migrations/141_sterilization_qc_inspection.sql` (new), `seeds/tenant/016_sterilization_qc_template.sql` (new) | `STERILIZATION` as a fourth inspection type, the common template as a draft, and an NCR reason |
| `src/modules/master-config/sterilization-cycle/*` (new) | List, add, edit, activate, deactivate and make default |
| `src/modules/production/sterilization-batch/*`, `sterilization-batch-lot/*` | Values are checked against the cycle. Lots must need the same cycle. The first lot opens the QC inspection. Release and reject also close the inspection |
| `src/modules/quality/qc-inspection/*`, `sterilization-results.ts` (new) | Results are saved as they arrive, with who recorded each one. A fail raises an NCR |
| `dashboard.repository.ts`, `traceability/*`, `non-conformance.service.ts` | Include the new inspection type |

### QC templates

| File | Change |
|---|---|
| `src/modules/quality/qc-template/qc-template-clone.service.ts` (new) | `POST /quality/templates/clone`, with `dryRun` for a preview |
| `src/modules/quality/qc-template/*` | `GET /quality/templates/items`. The "same as previous version" rule is removed. An IPQC template that an open order still needs cannot be deactivated |

### Final inspection (FQC)

| File | Change |
|---|---|
| `src/modules/quality/qc-inspection/qc-inspection.repository.ts` | Reads the quantity the order produced, and the list can be searched by MO number |
| `qc-inspection.service.ts`, `qc-inspection.types.ts` | `referenceQuantity` of an FQC is the produced quantity, or the shipped quantity when it was raised on a delivery |

### Deleting and cancelling a manufacturing order

| File | Change |
|---|---|
| `src/modules/production/manufacturing-order/manufacturing-order-links.*` (new) | `GET /:id/links` gives the linked sales order, the indents and what blocks a delete. Also holds the delete and cancel rules |
| `src/modules/document-draft/*` | `MANUFACTURING_ORDER` as a draft type. No reason is needed for it, other drafts still need one |
| `src/modules/purchase/material-indent/*` | Returns `cancelledMoNumbers`. An indent whose order was cancelled can still go on |

`src/database/seeds/admin/002_permissions.sql` has the five new rights, and `CLAUDE.md` has the new rules.

## Why

**Routing:** changing one CNC parameter needed a new routing version, and running orders blocked it. Editing the live routing was not safe either, because running and finished orders read their stages, limits and BOMs from it.

**Sterilization:** the parameters were fixed on the screen and checked against no real limits, and new tests could not be added without a code change.

**QC templates:** a new item with the same checks meant typing all the criteria again.

**Draft orders:** an order made by mistake could only be cancelled.

**Final inspection:** the quantity was read only from a delivery, but an FQC is now raised when a manufacturing order finishes.

## How

**What an open order can take**: a stage that has started keeps its values. Only later stages can come from the modified routing. If the order is already past the changed stages, it is not affected. If a stage it still needs was moved before its position, or the stage numbers would overlap, the change is not possible and it stays as it is.

**Applying a change**: changed stages are matched by `stage_code` and swap places with the live ones. `revision_no` goes up and `version_no` stays. The replaced stages stay in the hidden copy for the orders that still use them. The active IPQC template is carried to the new stage as a new version.

**Orders that move while the approver decides**: the review sends back `ordersVersion`. If an order was added, closed or moved on, the approval is refused with `ROUTING_ORDERS_MOVED`.

**Stock**: an order that takes the modified stages gets the extra raw material reserved as far as stock allows. What could not be reserved is saved as a note on that order. Material no longer needed is released.

**Cycles**: a routing stage names a cycle, or uses the default one. A value outside its limits is saved, but needs a reason. A later change of the cycle does not alter older batches.

**Releasing a batch**: its inspection must be submitted as Pass, whatever criteria the template has. The cycle operator cannot record results. Whoever recorded a result cannot release the batch, except a Director. Batches tested before migration 141 still use their four saved results.

**Clone**: copies are saved as version 1 drafts. IPQC templates go to the stage with the same code in the target's active routing. What cannot be copied is returned with a reason. A routing parameter that the target stage does not have becomes a normal QC criterion.

**Deleting a draft order**: blocked by an open sales order, an approved indent, or an unapproved indent shared with other orders. Its own unapproved indent is cancelled with it. The indent history keeps what was removed.

**Quantity of a final inspection**: the good output of the last stage, taken from the order's `OUTPUT` stock movements. It is not the planned quantity, which includes pieces rejected on the way.

**Refused requests**: the screens rely on these codes. Routing: `ROUTING_CHANGE_BLOCKED`, `ROUTING_CHANGE_STATUS`, `ROUTING_AWAITING_APPROVAL`, `ROUTING_ORDERS_MOVED`. Runs: `STAGE_NOT_IN_ORDER`. Sterilization: `BATCH_LOT_CYCLE_MISMATCH`, `STERILIZATION_CYCLE_IN_USE`, `STERILIZATION_INSPECTION_NOT_PASSED`. Templates: `NOTHING_TO_CLONE`, `TEMPLATE_IN_USE_BY_OPEN_ORDERS`. Orders: `MO_DELETE_BLOCKED`.

## Decisions made

**No new version for a routing change.** The revision number shows that it changed, and the request keeps the reason, the differences and the choice for each order.

**The sterilization template has no fixed tests.** BI, LAL, Sterility and Control can be edited or removed. A template without BI means batches are released without a BI test, so the quality team should agree on the content.

**A sterilization inspection is signed off only with its batch.** This keeps the batch and the inspection in step.

**An indent of a cancelled order can still go to purchase.** The same material may be needed anyway, so there is a warning and no block.

**Replacing the active routing with another one is still blocked by open orders.** Only changes to the same routing go through with orders open.

## Small fixes included

- Cloning a routing lost its "sterilization stage" mark, so lots of the new routing could not be loaded into a batch.
- A batch with the same person as Cycle Operator and QC Inspector was accepted, and linking a lot then gave a server error. It is now refused with a clear message.
- The batch did not return the sterilizer's capacity.
- The "previous stage must be done" check was skipped when stage numbers had gaps, such as 1, 4, 10.
- A stage that was switched off still opened a run.

## Bugs found while testing (already there before, not fixed here)

**1. Verify BOM does not pick lots by expiry.** The screen expects the stock list in expiry order, but it comes with the least recently updated lot first. Expired lots are not left out.

**2. A purchase bill can be made before goods are received if the purchase order is not selected.** The server checks received quantities only on bill lines linked to an order. Found by reading the code.

**3. `check:permissions` lists 9 routes without a clear permission guard.** They are in supplier, customer, payables and invoice exception. None of them is changed here.

## Notes

- **Setup, in this order:** `npm run migrate`, then `npm run root:seed`, then start the new backend. Without the migrations, the routing, MO, batch and QC pages fail.
- **Migration numbers 140, 141 and 142 are each used by more than one file.** Migrations are tracked by file name, so all of them run.
- **Give the new rights to roles:** `MASTER_DATA.ROUTING.APPROVE`, `MASTER_DATA.STERILIZATION_CYCLE.VIEW`, `.CREATE` and `.EDIT`, `PRODUCTION.MO.DELETE_DRAFT`. Until someone holds the approve right, only a Director can put a routing live.
- **Recording sterilization results now needs `QUALITY.INSPECTION.PERFORM` or `.SUBMIT`**, not `PRODUCTION.STERILIZATION.RECORD_TESTS`.
- **After the deploy, review and activate the sterilization QC template.** It starts as a draft. A batch without an inspection or earlier results cannot be released. Activating it opens the inspections of open batches that have lots.
- **Set the real cycle limits.** The default cycle only has the loose limits of the old form, such as humidity 0 to 100%.
- The merge had conflicts in the three material indent files. Both fields were kept: all MO numbers from `dev` and the cancelled ones from this branch. `material-indent.repository.ts` also shows formatting changes.
- The description of `PRODUCTION.MO.DELETE_DRAFT` still says "with a reason", but no reason is asked any more.

## Next steps

- Decide whether Verify BOM should pick the lots that expire first and skip expired ones.
- Decide how lots of a rejected batch are sterilized again.
- Correct the description of the delete right.

## Test plan

**Automated checks (merged branch, 31 December):**
- [x] Type check (`npx tsc --noEmit`): passed
- [x] `npm run check:permissions`: passed, all 265 codes in use are in the catalogue. The 9 routes it lists are noted above
- [ ] Unit or integration tests - none were added, the repo has no test suite

**Checks on a copy of the local database or a throwaway one (scripts are not in the repo):**
- [x] All migrations, after the merge: on an empty database and on a copy of the local one
- [x] Indent list, detail and search by MO number, after the merge: both MO fields come back
- [x] Routing change: edit, submit, return, withdraw, approve with a different choice per order, and an activation request
- [x] Sterilization QC: pass and release, fail and reject, and release with a template without BI and Sterility
- [x] Sterilization cycles: limits with a reason, lots of another cycle refused, the default cycle cannot be deactivated
- [x] Delete and cancel rules of an MO, and an indent of a cancelled MO through submit and approval
- [x] QC template list, create, edit, new version and clone, with every change rolled back
- [x] Final inspection quantity, read only on the local database: both FQC records match what their last stage passed

**Manual checks:**
- [ ] The merged backend with the merged frontend, signed in
- [ ] Save an FQC with a sample above the produced quantity, which must be refused
- [ ] A purchase request from an indent whose MO was cancelled
- [ ] A routing change that needs more material than is in stock, on real data
- [ ] Runs on a routing with gaps in its stage numbers, and with a stage switched off
