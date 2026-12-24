# 2026-12-24 - dec-24-changes (backend and frontend)

**Merge order**: `eyegen-tool-backend` (`<backend PR link>`) first, then `eyegen-tool-frontend` (`<frontend PR link>`). Deploy both close together. Creating a purchase return fails while only one side is live, because the request field changed.

**Setup**: run migrations `135_reason_codes_module_wise.sql` and `136_hsn_price_based_gst.sql` before starting the new backend. Without 136 the item dropdowns fail. No new rights.

## Summary

This PR covers five changes on `feat/dec-improvements`, in both repos.

| Change | Before | Now |
|---|---|---|
| Approvals | Hard to read settings page. Approval could not be switched off with an unfinished rule, a creator could approve after someone else's edit, and cancelled documents left an open approval | New layout with rules ordered by dragging, and all three problems fixed |
| Lot number on goods receipts | Filled from our sequence on purchase order receipts, could not be changed | Typed on every receiving screen, or given by an Auto Sequence button. Auto numbering skips numbers already used |
| Reason codes | Fixed lists or typed text on four documents | Seven documents read from Master Data > Reason Codes, by module. An unused reason can be deleted. NCR dispositions the server refused are fixed |
| GST that depends on the price | One GST rate per HSN code, corrected by hand on each line | A price limit and a second rate on the HSN code, and Tax % follows the price. A tax profile rate in use cannot be edited |
| Item form and labels | Quantity Per Box mandatory for FG and OEM, with extra fields that did little | Quantity Per Box optional. Lot No tick, Specifications, Cess and RCM ticks removed, Attributes & Conversions tab hidden |

The type checks and the frontend build pass. The server rules were checked with scripts or through the API. Many of the full screens were not tried signed in. The test plan says which.

**Left out on purpose:**
- **Repeating a supplier lot number** - it needs a database change and a decision first. See "Next steps".
- **Editing the lot number in the GRN line dialog the new way** - that lot already has a number, so there is nothing to generate.
- **Some fixed reason lists** - e-invoice and e-Way Bill reasons are set by the GST service, and dispositions are system values checked by the database. Cancel, reject and override reasons stay as typed text.
- **Item level cess and reverse charge** - neither is calculated for items today. Reverse charge on purchase bill charges is unchanged.
- **Recalculating Tax % on the server** - the screen proposes the rate and the user can still type another one, as before.
- **Extra items from the Stitch design for Approvals** - only what the application already does was built.
- **Deleting the Attributes & Conversions tab** - it is commented out so it can be brought back, and saved values are kept.

## What changed

Some item files are listed under more than one change, because they hold parts of each.

### eyegen-tool-backend

#### Approvals

| File | Change |
|---|---|
| `src/shared/approval/approval.engine.ts` | The self-approval check now blocks both the creator and the person whose edit sent the document for approval. The error message says so |
| `src/modules/settings-approval/settings-approval.service.ts` | Missing approvers, and approvers who lost the approve right, are accepted while approval is off. They are checked when it is on |
| `src/modules/purchase/purchase-order/purchase-order.service.ts` | Cancelling an order closes its open approval |
| `src/modules/purchase/purchase-payment/purchase-payment.service.ts`, `purchase-payment.controller.ts` | Cancelling a payment closes its open approval. The user id is passed in for the audit entry |
| `src/modules/sales/sales-receipt/sales-receipt.service.ts`, `sales-receipt.controller.ts` | Same for cancelling a receipt |
| `src/modules/sales/sales-invoice/sales-invoice.service.ts` | Cancelling an invoice closes its open approval |
| `src/modules/expense/expense-entry/expense-entry.service.ts`, `expense-entry.controller.ts` | Same for deleting a draft expense |
| `src/modules/document-draft/document-draft.service.ts` | Deleting a waiting purchase order, purchase return or invoice draft closes its open approval |

#### Lot number on goods receipts

| File | Change |
|---|---|
| `src/modules/inventory/inventory-lot/lot-number.ts` (new) | Gives the next lot number from the `RM_LOT` sequence and skips any already in use |
| `src/modules/inventory/inventory-lot/inventory-lot.service.ts` | Opening stock uses the shared function. Its own copy is removed |
| `src/modules/purchase/goods-receipt-line/goods-receipt-line.service.ts` | Uses the shared function, and refuses a typed lot number that is already used, naming the number and the item |

#### Reason codes

| File | Change |
|---|---|
| `src/database/migrations/135_reason_codes_module_wise.sql` (new) | Four new document types, `is_system` and `created_by` on `master.reason_code`, `return_reason_code` on purchase returns, the fixed complaint type check removed, and 28 starter reasons for every tenant |
| `src/database/seeds/tenant/012_reason_codes.sql` | The same 28 starter reasons for new tenants |
| `src/modules/master-config/reason-code/*` | Module filter, automatic display order, creator name, delete, and shared helpers to check a reason by its code and to show its name |
| `src/modules/production/stage-rejection/*` | Checks the reason and returns its name |
| `src/modules/quality/non-conformance/*` | Checks the reason when an NCR is raised, returns its name, and search also matches the name |
| `src/modules/sales/complaint/complaint.ts` | Complaint type is checked against Reason Codes and returned with its name |
| `src/modules/sales/complaint/complaint.types.ts` (deleted) | The fixed complaint type list |
| `src/modules/purchase/purchase-return/*` | Takes `returnReasonCode` instead of the typed `returnReason`, and saves both the code and its name |
| `src/modules/reports/quality/complaint-register/*` | Returns the complaint type name |
| `src/modules/reports/inventory/expired-quarantine/*` | Shows the reason name for NCRs and stage rejections |

#### GST that depends on the price

| File | Change |
|---|---|
| `src/database/migrations/136_hsn_price_based_gst.sql` (new) | `price_limit` and `above_tax_profile_id` on the HSN master, with a check that both or neither are set. `price_limit` and `above_gst_rate` on the rate history. Safe to run again |
| `src/modules/master-config/hsn-master/hsn-master.schema.ts`, `hsn-master.service.ts`, `hsn-master.types.ts` | Accept, check and return the price rule. HSN import refuses a rate change on a code that has one |
| `src/modules/master-config/hsn-master/hsn-master.repository.ts` | Saves the price rule. History is written from the saved code, so it includes the price rule |
| `src/modules/master-config/hsn-master/hsn-master.routes.ts`, `hsn-master.controller.ts` | New `GET /master-config/hsn-master/:id/history`, with the existing charge view right |
| `src/modules/master-config/item/item.repository.ts`, `item.service.ts`, `item.types.ts` | The item lookup returns `gstPriceLimit` and `aboveGstRate` |
| `src/modules/master-config/tax-profile/tax-profile.repository.ts`, `tax-profile.service.ts` | Refuses a rate change on a profile in use (`TAX_PROFILE_RATE_IN_USE`), and says how many codes, items and charges use it |

### eyegen-tool-frontend

#### Approvals

| File | Change |
|---|---|
| `src/features/settings/approvals/approvals-page.tsx` | The left list shows only when there is more than one document. Always Required note removed. Unfinished rules no longer block a save while approval is off |
| `src/features/settings/approvals/approval-module-panel.tsx` | New card layout, radio buttons for Approval Type, an Active Policy or Off badge, and tooltips instead of descriptions |
| `src/features/settings/approvals/approval-rules-list.tsx` (new) | The list of rules, reordered by dragging or with the arrow keys |
| `src/features/settings/approvals/approval-rule-form.tsx` | New rule card. The Priority field is removed |
| `src/features/settings/approvals/approval-levels-editor.tsx` | Levels shown as steps |
| `src/features/settings/approvals/approvers-overview.tsx` (new) | Simple Approval: the people who can approve, grouped by role |
| `src/features/settings/approvals/approver-avatar.tsx` (new) | Small avatar used for approvers |
| `src/features/settings/approvals/approver-picker.tsx` | Chosen approvers restyled |
| `src/features/settings/approvals/approval-draft.ts` | Priority comes from the order of the list. New `draftToSave` decides what is sent while approval is off |
| `src/features/purchase/controls/api.ts` | The message after approving says when the order still waits for the next level |
| `src/features/master-data/charges/charges-module-page.tsx` | Settings tab commented out |

#### Lot number on goods receipts

| File | Change |
|---|---|
| `src/features/purchase/lot-number.ts` (new) | Shared rules: lot number required message, what is sent to the server, and the next number preview |
| `src/features/purchase/lot-number-input.tsx` (new) | The Lot Number box with the Auto Sequence / Enter Manually button |
| `src/features/purchase/goods-receipt-new-page.tsx` | Uses the new field on each line. The Lot Number column is wider |
| `src/features/purchase/goods-receipt-po-drawer.tsx` | Same for mobile receiving against a PO. Its own copy of the preview code, which had a typo, is gone |
| `src/features/purchase/goods-receipt-create-drawer.tsx`, `goods-receipt-lines-drawer.tsx` | Same for mobile receiving without a PO |
| `src/features/purchase/goods-receipt-line-form.tsx` | Same for Receive Material on the GRN page |
| `src/features/purchase/types.ts` | `lotAuto` on the entry being typed. It is not sent to the server |
| `src/features/purchase/queries.ts` | The next number preview refreshes after a single line is received |
| `src/features/master-data/items/tracking.ts`, `view-fields.ts`, `item-create-page.tsx` | Lot No tick removed |
| `src/features/master-data/items/quick-add.ts`, `item-details.ts` | Lot No and Specifications removed from the create and edit values |
| `src/features/master-data/items/quick-add-fields.tsx` | Specifications section removed from the Quality tab |
| `src/features/master-data/items/item-specifications.tsx`, `specifications.ts` (deleted) | The Specifications section and its rules |
| `src/features/master-data/items/item-qc-template-section.tsx` | Criteria that came from a specification are now normal rows that can be edited |
| `src/features/quality/templates/components/criteria-designer-drawer.tsx` | "Add From Item Specifications" button removed from the in-process QC template |

#### Reason codes

| File | Change |
|---|---|
| `src/features/master-data/reason-codes/reason-codes-page.tsx` | Module, Created By and Created At columns, module filter, Delete action. Display Order column removed |
| `src/features/master-data/reason-codes/reason-code-drawer.tsx` | Pick the Module, then Used On. Display Order field removed |
| `src/features/master-data/reason-codes/reason-code-delete-modal.tsx` (new) | Delete confirmation, which offers Make Inactive when the reason is in use |
| `src/features/master-data/reason-codes/api.ts`, `queries.ts`, `types.ts` | Delete request, module filter, and the list of modules and their documents |
| `src/components/ui/status-dropdown-cell.tsx` | Optional `readOnly`, used for system reasons. Other screens are not affected |
| `src/features/production/rejection-log-section.tsx` | Reasons come from the master. The table shows the reason name instead of the code |
| `src/features/quality/ncrs/components/create-ncr-dialog.tsx` | Reasons come from the master, and one must be picked. Hold is now Quarantine |
| `src/features/quality/ncrs/components/ncr-details-drawer.tsx` | Shows the reason name. Hold and Release are now Quarantine and Use As Is |
| `src/features/quality/ncrs/components/ncrs-page.tsx`, `src/features/pwa/quality/mobile-ncr-list.tsx` | Show the reason name |
| `src/features/sales/outward/register-pages.tsx` | Complaint types come from the master |
| `src/features/purchase/returns/purchase-return-create-dialog.tsx` | Return Reason is a dropdown instead of a text box. Extra details go in Remarks |
| `src/features/reports/complaint-register-columns.tsx` | Uses the type name from the server, on screen and in the export |
| `types.ts` in production, purchase returns, NCRs and reports | New name and code fields |

#### GST that depends on the price

| File | Change |
|---|---|
| `src/lib/price-tax.ts` (new) | Works out the GST % for a price |
| `src/features/master-data/items/use-price-tax.ts` (new) | Keeps Tax % right while the user types |
| `src/features/master-data/items/price-tax-note.tsx` (new) | Info icon under Tax %, for example "5% up to ₹2,500.00, 18% above" |
| `src/features/master-data/hsn-master/hsn-master-drawer.tsx` | GST Depends On The Price tick, Price Limit and GST Above The Price Limit |
| `src/features/master-data/hsn-master/hsn-rate-history.tsx` (new) | Rate History table: date, GST, changed by |
| `src/features/master-data/hsn-master/hsn-master-page.tsx`, `api.ts`, `queries.ts`, `types.ts` | Show the price rule in the list and load the history |
| `src/features/master-data/tax-profiles/tax-profile-form.tsx` | Tooltip says that a rate in use cannot be changed |
| `src/features/master-data/types.ts` | Price limit and higher rate on the item lookup |
| `src/features/master-data/items/quick-add-fields.tsx` | The HSN message on the item form shows the price rule |
| `src/features/master-data/items/view-fields.ts` | Cess Applicable and RCM Applicable removed |
| `src/features/sales/quotations/quotation-lines-grid.tsx` | Tax % follows the price. Sales orders and invoices share this grid |
| `src/features/sales/components/use-supply-type-tax.ts` | Going back from a tax free export uses the rate for the line's price |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx`, `purchase-bills/purchase-bill-form-page.tsx`, `rfqs/components/quotation-entry-page.tsx` | Tax % follows the price |

#### Item form and labels

| File | Change |
|---|---|
| `src/features/master-data/items/quick-add.ts` | Quantity Per Box is optional. An error on a hidden conversion now shows on the Unit field |
| `src/features/master-data/items/quick-add-fields.tsx` | Star removed from Quantity Per Box |
| `src/features/master-data/items/item-create-page.tsx`, `item-detail-page.tsx`, `item-details-tab.tsx` | Attributes & Conversions tab commented out |
| `src/features/master-data/company-profile/quick-view-card.tsx`, `quick-view-dialog.tsx` | "Choose Numbers" is now "Choose Documents", and "Add A Number" is now "Add a Document". Text only |
| `src/features/master-data/regulatory/document-type-page.tsx` | Clearer field names: Issuing Authority, Due Date Label, Has Number, Document Number Label, Document Print Name. Text only |

## Why

### Approvals

The settings screen needed a clearer layout. Every approval path was then checked again, which turned up the problems fixed here. They were already in the code, they did not come from the redesign.

### Lot number on goods receipts

Typed lot numbers were already accepted by the server, but few screens sent them. Now that typing is the normal way, a clash with the sequence is much more likely and would have stopped receiving.

The lot number on the goods is often the supplier's, so the team must be able to enter it. The Lot No tick on the item did not control lot tracking, since every lot always gets a number. It only forced typing on two screens. Specifications were a second place to type the same thing as QC Template criteria.

### Reason codes

The client needs to manage reasons without a code change, in one place for every module. With fixed lists, adding one reason meant changing the screen, and for complaints also the server and a database check.

### GST that depends on the price

Some goods change GST rate with their price, and a wrong pick by hand means a wrong invoice. Editing a shared tax profile also moved every item on it at once, with no history.

### Item form and labels

Quantity Per Box was made mandatory on 22 December and is optional again. The Attributes & Conversions tab is hidden for now.

## How

### Approvals

**Switching approval off**: the rules are not used while approval is off, so their approvers are not checked then. Switching it on again runs all the checks, so an incomplete rule can never be in use.

**Self-approval**: the check used the last person who sent the document for approval, and the creator only if that was empty. After another user's edit, that person replaced the creator. Now both are checked. The Director can still approve anything.

**Cancel and delete**: these use the existing `cancelApproval`, the same way credit and debit notes, sample issues and purchase returns already did. It does nothing when no approval is open.

**Priority by dragging**: a rule's place in the list is its priority, and P1 is checked first. It reuses the drag hook from the routing parameters. The server still receives a priority number, so nothing changed there.

**Saving while approval is off**: the rules are hidden then, so their errors could not be seen and Save looked broken. Now, if the rules are unfinished, the last saved rules are kept and a message says so. If they are complete, they are saved as usual.

**Message after approving**: an order that is still waiting after an approval shows "Your approval is recorded" instead of "Purchase order approved".

### Lot number on goods receipts

**Skip, do not fail**: the next number is taken from the sequence and checked. If a lot already has it, the next one is taken.

**Same request as before**: `lotNumber` is still optional. Left out, the server generates it. There is no migration and no new right.

**Duplicate check**: it ignores upper and lower case, like the existing opening stock check, and also catches the same number typed twice on one receipt. The error code is still `LOT_NUMBER_TAKEN`. The full receipt request used to return the general `GRN_BULK_CONFLICT` for this.

**Typed by default**: the field starts empty and is required on every line being received.

**Auto Sequence**: one click hands that line to our sequence, shows the number it should get and locks the box. Enter Manually switches back. One receipt can mix both.

**The real number is given on save**: for an auto line the app sends no lot number and the server generates it. The number on screen is a preview, so it can differ if someone else saves first. Leaving the screen without saving uses up no number.

**Old specification data is kept**: it stays saved on the item but is not shown. QC criteria made from it stay in the QC template.

### Reason codes

**Module and document type**: each reason belongs to one document type, and each type belongs to one module.

| Module | Used on |
|---|---|
| Sales | Sales Return, Rate Adjustment, Additional Charge, Customer Complaint |
| Production | Stage Rejection |
| Quality | Non-Conformance (NCR) |
| Purchase | Purchase Return |

**Documents keep the code**: stage rejections, NCRs and complaints already stored the reason's code, and still do. The name is looked up when reading, so old rows show a name too. A code that is not in the master shows as it is.

**Delete**: `DELETE /master-config/reason-codes/:id` counts the documents using the reason and refuses with `REASON_CODE_IN_USE` and the count. The reason is locked while this is checked, so a new document cannot pick it up halfway.

**System reasons**: Adverse Event, `IQC_FAIL`, `IPQC_FAIL` and `FQC_FAIL` can be renamed, but not deactivated or deleted (`REASON_CODE_SYSTEM`). The system raises NCRs with the last three, and the complaint report highlights Adverse Event.

**Display order**: a new reason goes after the others of its document type. The starter "Other" stays last. The API no longer takes `sortOrder`.

**One dropdown source**: each screen asks for the active reasons of its document type, in display order.

**Delete on the screen**: the dialog first asks to confirm. If the server says the reason is in use, the same dialog says how many documents use it and offers Make Inactive. If it is already inactive, it only explains why.

**System reasons on the screen**: Adverse Event and the three automatic inspection failure reasons (IQC, IPQC, FQC) have no Delete action, and their status is read only.

**Rejection description**: picking a reason still fills in the description, now with the reason's name. "Other" is left empty for the operator.

### GST that depends on the price

**Where the rate comes from**: the item's own tax profile is still what documents use. The HSN code fills it in when the item is created, and adds the price limit and the higher rate.

**Which price is compared**: one stock unit in INR, after discount and before GST. A price equal to the limit is within it. Boxes, foreign currency and prices that include GST are converted first.

**Which items follow the rule**: the longest matching active HSN code is used, and only while the item has that code's own tax profile. An item given another profile by hand keeps its one rate.

**A typed Tax % is kept**: the rate changes only when the price crosses the limit and the line still has the proposed rate. Opening a saved document changes nothing, and tax free exports stay at 0%.

**Changing a GST rate**: add a new tax profile, then choose it on the HSN code. That writes history, and Items to Update lists the items still on the old rate. Renaming a profile still works.

### Item form and labels

**Quantity Per Box left empty**: the delivery order prints one label per unit, and stops above 1,000 labels. The packing list auto-fill puts those items in one last box. A value that is typed must still be a whole number above 0.

**Hidden tab**: custom fields and conversions already saved on an item are kept when it is edited, and those units can still be picked on documents. Old links to the tab open Details.

**Unit error**: changing an item's unit to one it already has a conversion for would have failed with no visible reason. The message now shows on the Unit field.

## Decisions made

### Approvals

**The person who edited is blocked too, not only the creator.** An edit that sends the order for approval again sets the values being approved, so approving your own edit is also self-approval.

**Orders already waiting stay waiting when approval is switched off.** This is unchanged. Someone with the approve right still has to approve them.

**The left list is hidden, not removed.** It comes back by itself when a second document is shown on this screen.

**The Charges Settings tab is commented out, not deleted.** Its freight GST setting is not applied to invoices yet, so changing it did nothing. The page file is kept for later.

### Lot number on goods receipts

**No silent auto numbering.** A blank lot number shows "Lot Number is required. Type it or click Auto Sequence". Filling it quietly would hide that the supplier's number was missed.

**Batch No stays a separate field.** It is still the supplier's batch number, and required only when Batch No is ticked on the item.

### Reason codes

**Delete uses the Reason Codes Edit right.** That right already covers deactivating, so no new right or role setup is needed.

**A deactivated reason stays on its documents.** Editing a stage rejection keeps its reason even if that reason was deactivated later. Only a changed reason is checked.

**Old purchase returns keep their typed reason.** Their `return_reason_code` is empty. They are not matched to a code, since that would be a guess.

**No reason is picked for the user on Raise NCR.** It used to start on the dimension reason, which is easy to save by mistake.

**Closing an NCR needs a final disposition.** If the NCR is in Quarantine, the field starts empty, since Quarantine is not a final outcome.

**Created At shows only the date.** With the time, the Actions column was pushed off the screen.

### GST that depends on the price

**Block the rate edit, do not cascade it.** A new profile keeps the old rate readable and lets the team move items on purpose.

**One limit and two rates per code, not a list of slabs.** This covers goods with one rate up to a price and another above it, and keeps the form short.

**A price that includes GST is tested at the lower rate first.** If it is within the limit once that GST is taken out, the lower rate applies.

**HSN import does not overwrite a price rule.** The file has only one rate per code, so that row is marked invalid.

## Bugs found while testing (already there before, not fixed here)

**1. Rejecting a purchase return does not check the approval level.** `rejectPurchaseReturn` lets anyone with the approve right reject at any level, and the audit records it as cancelled instead of rejected. Found by reading the code. It only matters if purchase returns use levels, and that document is not shown on the Approvals screen today.

**2. Two lint errors for setting state inside an effect.** They are in `goods-receipt-new-page.tsx` (expiry date filled from the quotation) and `criteria-designer-drawer.tsx`, on lines this PR does not change.

**3. Two lint errors in the NCR files.** `ncr-details-drawer.tsx` sets state inside an effect, and `ncrs-page.tsx` uses `any`. This PR does not add either.

**4. The shared select reports an empty value while its search box hides the current option.** This crashed the Reason Codes drawer, so the selects there now ignore an empty value. The shared component is not changed, so other screens that do not expect an empty value could have the same problem.

**5. One lint error in `purchase-bill-form-page.tsx`.** It sets the destination state inside an effect (line 424), on a line this PR does not change.

## Notes

### Approvals

- Approvals left open by documents cancelled before this change are not cleaned up. The local database had none for purchase orders. Other environments were not checked.
- On the local database both purchase order rules are set to approve automatically, so no order waits there until a rule is changed.

### Lot number on goods receipts

- The next number shown on screen comes from the sequence and does not skip used numbers, so in that rare case the saved number is higher than the one shown.
- The item's `lot_tracked` column and field are left in place. The screens no longer use them.
- Editing a lot number on an existing GRN line still gives the older general message when the number is taken.
- An old item with a specification that was never ticked for QC no longer shows it anywhere. The local database had no items with specifications. UAT and live were not checked.
- New QC criteria start as not critical. Tick Critical where a failure must block the pass.
- Mobile PO receiving used to preview the same lot number on every line. That is fixed by the shared code.

### Reason codes

- Renaming a reason changes the name shown on stage rejections, NCRs and complaints. A purchase return keeps the name it was saved with.
- `created_by` is empty for starter reasons and for reasons added before this change. The screen shows "System" for them.
- Running `npm run seed` again adds back any starter reason that was deleted. This is from reading the seed, not tested. To hide one for good, make it inactive.
- Migrations are tracked by file name. Today's release notes list two other migrations numbered 135 and 136 (customer currency and type). Files with the same number both run, but check them for overlap when the branches are merged.
- The Reason Codes list now sorts by newest first.

### GST that depends on the price

- Saved documents keep their own rate.
- The purchase bill has no discount column, so its typed rate is used as it is.
- Descriptions on these forms are info icon tooltips. Errors, the CGST / SGST / IGST split and the HSN mismatch message stay as text.

### Item form and labels

- While the tab is hidden, a conversion for one item (for example 1 Box = 10 PCS) cannot be added or changed. The general rules in Settings > Units still can.
- Changing the unit of a draft item keeps its conversion numbers, so "1 Box = 10 PCS" becomes "1 Box = 10 KG". This was the case before, but it can no longer be seen on the item.
- One message still tells the user to add a conversion "under Units and Packing on the item", which is not on the page now.
- To bring the tab back, uncomment the marked lines in the three pages and undo the two marked places in `quick-add.ts`.

## Next steps

- Decide if the same lot number can be used more than once. Today it must be unique for the whole company, across items and suppliers, so a second delivery of the same supplier lot is refused. Until then, use Auto Sequence and enter the supplier's number in Batch No. Allowing repeats needs a database change and a check of the screens that find stock by lot number alone.

## Test plan

**Automated tests (no test files in either repo), run on all the changes together:**
- [x] Backend `npx tsc --noEmit`: passed
- [x] Frontend `npx tsc -b --noEmit`: passed
- [x] Frontend `npx vite build`: passed
- [ ] Frontend `npx eslint` on every changed file: 5 errors and 4 warnings. The errors are the ones listed under "Bugs found while testing"

**Scripts and manual checks**, by change. The scripts are not in the repos.

**Approvals:**
- [x] Backend: Approval off: a new order is approved at once, and an order already waiting stays waiting
- [x] Backend: Simple, Multi-Level and Custom: level order, role as approver, amount and discount limits, rule priority, inactive rules, and no matching rule
- [x] Backend: New order with two levels: the wrong level is refused, level 1 keeps it waiting, level 2 approves it and it gets its real number
- [x] Backend: Self-approval off: creator refused, creator refused after another user's edit, that editor refused, a third user and the Director can approve
- [x] Backend: Re-approve after edit: a notes change keeps the approval, a delivery date or charge change asks again
- [x] Backend: Switching off saves with a missing approver, or one without the approve right. Both are refused when switching on
- [x] Backend: Cancel a purchase order, payment, receipt and invoice, delete an expense and a purchase order draft: no approval left open
- [ ] Backend: Delete a waiting invoice or purchase return draft - not run, it uses the same code as the purchase order draft
- [ ] Backend: Through the API with real logins - not tried
- [x] Frontend: Simple, Multi-Level, Custom, approval off, errors, view only and phone width: layout looked right
- [x] Frontend: Rules reordered by mouse and by arrow keys, and the new priorities were in the data to be saved
- [x] Frontend: What the page sends when approval is switched off with an unfinished rule: accepted by the backend service in a rolled-back script
- [ ] Frontend: The signed-in page, including a real save - not tried, the test browser was not logged in
- [ ] Frontend: The new message after a level 1 approval - not seen on screen. The script confirmed the order is still waiting at that point
- [ ] Frontend: Dragging rules on a touch screen - not tried. The arrow keys also work

**Lot number on goods receipts:**
- [x] Backend: Typed lot number: saved as typed
- [x] Backend: Typed the number the sequence would give next, then received an auto line: it skipped to the one after
- [x] Backend: Typed a number already used, in different case: refused with "Lot number ... is already used"
- [ ] Backend: Opening stock with an auto lot number - not run, it uses the same function
- [ ] Backend: Receipt saved through the API and the screens - not tried, needs a sign-in
- [x] Frontend: The new field on its own in the browser: typing works, Auto Sequence clears the typed value, shows the next number and locks the box, Enter Manually opens an empty box again
- [ ] Frontend: New Goods Receipt with one typed and one auto line - not tried, needs a sign-in
- [ ] Frontend: Receive Material on a GRN, and both mobile receiving screens - not tried, needs a sign-in
- [ ] Frontend: Create and edit item, Details and Quality tabs - not tried, needs a sign-in

**Reason codes:**
- [x] Backend: Delete an unused reason (purchase return, complaint, stage rejection, sales return): deleted
- [x] Backend: Delete a used reason (stage rejection, NCR, sales return, complaint): refused with the number of documents
- [x] Backend: Delete `IQC_FAIL`: refused as a system reason
- [x] Backend: Delete an id that does not exist: not found
- [x] Backend: Save a complaint with a reason from the master: saved
- [x] Backend: Migration run on the local database: applied, 84 reasons in total
- [ ] Backend: Delete and a new document saved at the same moment - not tried, covered by the lock in the code
- [ ] Backend: Migration on UAT or live data - not run
- [x] Frontend: Delete an unused reason (Wrong Supply): confirmation shown, then deleted
- [x] Frontend: Delete a used reason (Contamination, NCR): "Reason Code In Use" shown, Make Inactive removed it from the Active list
- [x] Frontend: Adverse Event: no Delete action
- [x] Frontend: A reason added on the screen shows the user's name in Created By
- [x] Frontend: Raise and close an NCR with the new dispositions: both saved
- [ ] Frontend: Delete a used reason that is already inactive - not tried
- [ ] Frontend: Mobile screens - not opened

**GST that depends on the price:**
- [x] `gstRateAtPrice`, 13 cases: at the limit, just above, discount, box of 10, foreign currency, GST included, blank price, and items with one rate or no profile
- [x] Server rules through the real services, 20 checks: saving and removing a price rule, incomplete rules refused, item lookup, rate history, import refused for a code with a price rule, and rate edit refused only while in use
- [x] All migrations on an empty database, then migration 136 again twice: no errors
- [x] Quotation: 2500 gives 5%, 2501 gives 18%, 2501 with 10% discount gives 5%, and a typed 12% is kept
- [x] Quotation: box of 10, prices including GST, and tax free export and back to Regular gave the right rate
- [x] Purchase order and purchase bill: the rate follows the price
- [x] Saved quotation at 3000 with 5% opened for editing: still 5%
- [x] HSN form: required messages shown, and a changed limit was saved
- [x] Tax profile in use: changing 18 to 20 was refused with the message
- [x] Info icons on the HSN form, viewed on its own: two tooltips opened
- [x] Local database: read only check that the migration 136 columns are there
- [ ] Supplier quotation, sales order and invoice screens - not opened. They use the same rate code
- [ ] The info icon under Tax % on a real document - not checked, needs a sign-in

**Item form and labels:**
- [x] Script on the item form's validation and save rules: passed
- [ ] Create, view and edit item, and the regulatory screens - not tried, needs a sign-in
