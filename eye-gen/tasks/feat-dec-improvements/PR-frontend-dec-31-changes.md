# 2026-12-31 - routing-approval-sterilization-qc-mo-delete (frontend)

**Companion PR**: `eyegen-tool-backend` (`<backend PR link>`). Run its migrations and admin seed and deploy it first, then deploy this close after. The routing, manufacturing order, sterilization and QC template pages all call new endpoints.

## Summary

| Change | Before | Now |
|---|---|---|
| Active routing | Locked, with Clone as the only way to change it | Edit opens a copy. Changes are reviewed on a Routing Change page and approved there |
| Sterilization cycles | Four fixed fields on the Initiate Sterilization Cycle form | A Sterilization Cycles card in Manufacturing Setup. The form shows the parameters of the chosen cycle |
| Sterilization QC | A results card on the batch page | Recorded on the QC inspection page. The batch page shows the results and the release |
| QC Templates | One row per template, edited in side drawers | One row per item, full pages to view, create and edit, and Clone |
| Manufacturing orders | Status filter, View in the row menu, no delete | Status tabs with counts, Delete for drafts, Print Label in the row menu, and a question about indents when cancelling |
| Machine run | Raw material lots waited for a click on Add | Lots are selected on their own and can be edited or deleted |
| Material indents | Cancelled indents were only under All | A Cancelled tab, and a warning when the MO was cancelled |
| Final inspection (FQC) | Showed an empty "Shipped QTY" and no MO number | Shows the MO number and the quantity under inspection |

The type check and the production build pass on the merged branch. Most new screens were opened in the browser on copies of the local database. **The machine run changes, the final inspection changes and the last wording changes of the delete dialog were not opened in the browser, and neither was the merged app.** See "Test plan".

**Not included on purpose:**
- **Cycle setup on the phone** - cycles are maintained on the desktop only. The phone shows them on the batch.
- **One list of all routing requests** - approvers find them by the "Awaiting Approval" badge in the Routings list.
- **"Inspection Trigger" from the Stitch design** - the system decides itself when an inspection is created.

## What changed

All of it is in commit `218aeb5c`, except the final inspection change, which is not committed yet. `1ffb99de` only sets the version to 0.0.3, and `ac09487e` merges `dev`.

### Routing changes

| File | Change |
|---|---|
| `src/features/master-data/routing-changes/*` (new), `src/routes/master-data/routing-changes_.$requestId.tsx` (new) | The Routing Change page (used to view, submit, return and approve), the Change Requests dialog, and the Existing or Modified choice per order |
| `src/features/master-data/routing/*` | Edit on an active routing, Rename on a draft, View Request, the "(Rev 1)" text and the request status. Activating asks for a reason and sends a request |
| `src/features/production/queries.ts`, `api.ts`, `manufacturing/bom-verify-page.tsx`, `manufacturing-detail-page.tsx`, `use-stage-boms.ts` | Read the order's own stages and BOMs with `useOrderStages` and `useOrderBoms` |
| `src/features/production/manufacturing/order-routing-changes.tsx` (new) | A Routing Changes card on the order, desktop and phone |

### Sterilization

| File | Change |
|---|---|
| `src/features/master-data/sterilization-cycles/*` (new) | The header card, the pop-up list, and the panels to add, view and edit a cycle |
| `src/features/master-data/routing/params/sterilization-cycle-tab.tsx` (new) | The routing stage picks a cycle and shows its parameters read-only |
| `src/features/sterilization/components/initiate-cycle-modal.tsx`, `cycle-parameter-fields.tsx` (new), `batch-parameters.ts` (new) | The fields follow the chosen cycle. A value outside the limits asks for a reason |
| `src/features/sterilization/sterilization-batch-detail-page.tsx`, `batch-qc-inspection-card.tsx` (new), `batch-release-panel.tsx` (new) | New page layout with the QC results and the release |
| `src/features/sterilization/components/assays-card.tsx` | Deleted, replaced by the QC inspection |
| `src/features/quality/inspections/components/sterilization-inspection-sheet.tsx` (new) | Save results as they arrive, submit to QA, release or reject |

### QC templates

| File | Change |
|---|---|
| `src/features/quality/templates/components/templates-page.tsx`, `item-templates-page.tsx` (new) | The list by item, and the page with all templates of one item |
| `template-form-page.tsx`, `criteria-editor.tsx` (both new), 4 new routes | Create, edit and new version as full pages, with drag and drop for the order of the criteria |
| `clone-templates-dialog.tsx` (new) | Clone with a preview of what is copied and what is skipped |
| `sterilization-template-card.tsx`, `sterilization-template-page.tsx` (new) | The common sterilization template and its versions |
| `criteria-designer-drawer.tsx` | Most of its code moved to `criteria-editor.tsx`. Still used on the phone |

### Final inspection (FQC)

| File | Change |
|---|---|
| `src/features/quality/inspections/components/inspection-sheet.tsx` | MO Number (a link to the order) and QTY Under Inspection in the header, new wording, and Sample Rejected starts at 0 |
| `inspections-page.tsx`, `src/features/pwa/quality/mobile-inspection-list.tsx` | Inspection QTY for every inspection, on desktop and phone |

### Manufacturing orders, machine run and indents

| File | Change |
|---|---|
| `src/features/production/manufacturing/manufacturing-page.tsx` | Tabs, row menu, Delete and Print Label |
| `src/features/drafts/*` | The shared delete dialog handles manufacturing orders: no reason, and it lists what blocks the delete. Other drafts work as before |
| `src/features/production/manufacturing/mo-cancel-dialog.tsx` (new), `manufacturing-form.tsx` | Confirm a cancel, and choose whether the indent is cancelled too |
| `manufacturing-detail-form.tsx`, `use-run-materials.ts`, `run-lot-picker.tsx`, `excess-lot-picker.tsx` | The machine run form, see "How" |
| `src/features/purchase/material-indents/*` | The Cancelled tab, the "Manufacturing Order Cancelled" warning, and Cancel on an approved indent that has no purchase request |

`src/routeTree.gen.ts` is generated. `src/components/ui/entry-card.tsx` (new) is the shared header card.

## Why

A small routing fix needed a new version, sterilization parameters and tests were fixed in the code, QC criteria had to be typed again for each new item, and a draft MO could not be removed. The final inspection page was built for deliveries, but an FQC is now raised when an order finishes. The backend PR has the full reasons.

## How

**Editing an active routing**: Edit opens a copy in the Parameter Builder, and production keeps the current stages. Review & Submit shows each change as existing against modified and asks for a reason. The copy is locked while it waits. If an order moves on during the review, the approval is refused, the list refreshes and the approver chooses again for that order.

**Finding requests**: the Parameter Builder has a Change Requests button that opens the history of that routing. Clicking a request opens its page.

**Header cards**: Sterilization Cycles (Manufacturing Setup) and Sterilization QC Template (QC Templates) sit at the right of the page header. Each opens a pop-up list, and clicking a row opens it.

**Batch page**: the lots and the cycle parameters are side by side at the same height and scroll inside. QC Inspection and QA Release Authorization are below, half each. If no template exists or none is active, the QC card says so and links to it.

**Manufacturing order list**: opens on Draft. The tabs are Draft, Confirmed, In Progress, Done, Cancelled and All. A search with no match in the open tab moves to the first tab that has one.

**Machine run lots**: raw material lots go straight to Selected Lots, earliest reserved first, the same as Sub-BOM. Changing the machine or Input Quantity adjusts them. Edit moves a lot back to the entry row with its quantity.

**Machine run form**: Machine Code is now Select Machine and shows the name and capacity. The capacity is below Input Quantity, and the available and remaining quantities are in an info card at the bottom of Run Details.

**Final inspection**: the release option now says "Release to Stock", because an FQC is the last step before stock. An empty Sample Rejected counts as 0. If Sample Passed is empty too, no sample is saved, as it is optional. An FQC raised on a delivery still shows the delivery and customer.

## Decisions made

**One page for viewing, submitting and approving a request.** The user asked for the same layout everywhere, based on the Stitch design.

**No reason when deleting an MO.** It was saved, but no screen showed it. The log still keeps who deleted it and when.

**Only the item list shows several templates.** An item has one IQC and one FQC template, and one IPQC template per stage, so the create page does not offer a second IQC or FQC.

**The phone keeps the drawers for QC templates.** The new full pages are for the desktop.

## Bugs found while testing (already there before, not fixed here)

**1. One lint error in `criteria-designer-drawer.tsx`.** "setState in effect". The same code was there before.

**2. The Draft tab on Material Indents lists indents that are pending approval.** Real drafts show only under All.

**3. Verify BOM does not pick lots by expiry.** See the backend PR.

## Notes

- **The approve right for routings is not enough to find the requests.** An approver also needs `MASTER_DATA.ROUTING.VIEW` to open the Routings list.
- Two machines with the same name and capacity look the same in Select Machine, because the code is hidden there.
- The merge with `dev` had one conflict, in `material-indents/types.ts`. Both fields were kept.
- Old links to a template or to the create form still work.

## Next steps

- Decide whether the delete dialog of the other drafts should also drop the reason.
- Rename or correct the Draft tab on Material Indents.

## Test plan

**Automated checks (merged branch, 31 December):**
- [x] Type check (`npx tsc -b --noEmit`): passed
- [x] Production build (`npx vite build`): passed
- [ ] Lint on the files of `218aeb5c`: 1 error, there before (see above), and 10 warnings
- [x] Lint on the final inspection files: no errors, 1 warning

**Browser checks on copies of the local database, before the merge:**
- [x] Routing change: edit, review, approve with a missing choice and then with a different choice per order, the MO page, the Change Requests dialog, desktop and phone
- [x] Sterilization: cycle list, add, view, edit and status, the routing stage, a batch with a value outside its limits, QC results, release and reject, the missing template warning
- [x] QC templates: list, item page, create, edit, new version, clone, drag and drop, the sterilization versions dialog
- [x] Manufacturing orders: tabs, row menu, a blocked and an allowed delete, cancel with the indent kept, the warning on the indent, Print Label. The dialog wording and the Cancelled tab on indents were changed after this

**Manual checks:**
- [ ] The merged app, signed in
- [ ] Final inspection on desktop and phone: MO number, quantity, saving with Sample Rejected left at 0, and search by MO number
- [ ] Machine run: lots selected on their own, change the quantity, edit and delete a lot, extra Sub-BOM lots
- [ ] Delete dialog with its final wording, and the Cancelled tab on Material Indents
- [ ] Return, withdraw and an activation request on screen (checked on the server only)
- [ ] Activate a new template version whose existing criteria were edited
- [ ] Link a lot to a batch and use Maintain Cycles on the routing stage
- [ ] Record sterilization results on a phone, and the batch page on a tablet
