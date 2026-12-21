# 2026-12-12 - approval-settings (backend)

## Summary

Approval was hard-coded in each module. Invoices, purchase orders, expenses, returns, samples, receipts and payments each had their own approve step, only the purchase order had a setting (one amount limit on the company), and the rule about whether you can approve your own document was different in every place. This PR adds one set of approval settings that every one of those documents reads. A company can switch approval on or off per document, pick Simple, Multi-Level or Custom (rules by amount and discount percentage, with levels of users or roles), and decide whether re-approve after edit and approve your own are allowed.

A company that never saves the new settings keeps exactly the old behaviour. For purchase orders the default is built from the company's existing approval limit. I only checked that the code compiles and the permission list is clean. The migration was **not applied** to any database and nothing was run end to end, see "Test plan".

**Material Indent is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

**Documents that have no approval step today (quotation, sales order, credit and debit notes, purchase quote, purchase bill, goods receipt, delivery challan) are not included on purpose** - each needs a waiting status and an approve right first, see "Next steps". This was a choice, not a miss.

The same commit also carries your dispatch work (paid invoices without a dispatch shown on the Ready tab, and a new filter on the invoice list). That is not part of approvals, see "Notes".

## What changed

### Database (migration and seed)
| File | Change |
|---|---|
| `src/database/migrations/097_approval_policies.sql` (new) | Tables `approval_policy`, `approval_rule`, `approval_rule_level`, `approval_instance` (one approval run for one document, keeps the matched rule and levels as they were), `approval_event` (audit trail) and `approval_policy_history`. Row level security on all of them. Idempotent. |
| `src/database/seeds/admin/002_permissions.sql` | Two new rights: `SETTINGS.APPROVAL.VIEW` and `SETTINGS.APPROVAL.EDIT`. Needs `npm run root:seed`. |

### Approval engine (shared)
| File | Change |
|---|---|
| `src/shared/approval/approval-catalogue.ts` (new) | The list of documents whose approval can be configured, with the right that makes someone an approver, the default behaviour, and whether the document supports re-approve and reject. |
| `src/shared/approval/approval.engine.ts` (new) | Loads the policy (or the default), decides what happens when a document is saved (approved, waits, or rejected), handles one approver acting (self approval check, level check, moving up a level), reject, cancel and the re-approve check. |
| `src/shared/approval/approval.repository.ts` (new) | Reads and writes for the engine. |
| `src/shared/approval/approval.types.ts` (new) | Types for policies, rules, levels and results. |
| `src/shared/approval/approval-metrics.ts` (new) | Works out the document discount percentage from its lines. |

### Settings module
| File | Change |
|---|---|
| `src/modules/settings-approval/*` (new, 6 files) | `GET /settings/approvals` (every document with its policy and the roles and users who can approve), `PUT /settings/approvals/:documentType` (save one document), `GET /settings/approvals/:documentType/history`. Checks the rules and that every chosen approver really holds the approve right. |
| `src/api/route-mapper.ts` | Registers `/settings/approvals`. |

### Documents now using the settings
| File | Change |
|---|---|
| `src/modules/sales/sales-invoice/sales-invoice.service.ts`, `.controller.ts` | A saved draft goes through the settings. If they approve it at once, the invoice is issued in the same step (stock out, series number). The approve button goes through the engine. Updating a draft runs the settings again, so the update now takes the user id. |
| `src/modules/purchase/purchase-order/purchase-order.service.ts`, `.repository.ts`, `.controller.ts` | Replaces "hold if above the company limit" with the settings. An approved order whose total, supplier or delivery date changes can go back for approval. |
| `src/modules/expense/expense-entry/expense-entry.service.ts`, `.controller.ts` | A complete draft goes through the settings when saved. A draft saved before it was complete gets its approval run when someone approves it. |
| `src/modules/sales/sample-issue/sample-issue.ts` | Settings on create, engine on approve, approval closed on cancel. |
| `src/modules/purchase/purchase-return/purchase-return.service.ts`, `.controller.ts` | Settings apply to returns of accepted stock. Returns of QC rejected stock are still approved on creation. |
| `src/modules/sales/sales-receipt/sales-receipt.service.ts` | Verify goes through the engine. With approval off the receipt is verified when recorded. |
| `src/modules/purchase/purchase-payment/purchase-payment.service.ts` | Same for payments. |

## Why

Different companies want different approval rules (a small company wants none, a bigger one wants levels by amount), and today that needs a code change. The reference ERP screens that were shared (Require approval, Simple, Multi-Level and Custom type, approvers by role right, re-approve after edit, allow creators to approve their own, rules by amount and discount) set the shape. Our own architecture set the rest: approvers come from the existing approve rights, not a second list.

## How

**Approvers come from rights.** Anyone whose role holds the document's approve right (for example `SALES.INVOICE.APPROVE`) can approve. Levels and rules can only pick roles and users that hold that right, checked when saving.

**Policy default.** If a company never saved a document type, the engine builds the policy from the catalogue, which equals the old behaviour. For purchase orders it is a Custom policy with one rule that sends orders above the company approval limit for approval and approves the rest.

**Rules.** Custom rules are checked by priority and the first active match wins. All enabled conditions must match. If none match, any approver can approve. The matched rule and its levels are copied onto the approval run when the document is submitted, so editing rules later does not change documents already waiting.

**Levels.** Any one approver at a level clears it. If the same person also belongs to the next level they are not asked again. The Director can always approve.

**Self approval.** When the setting is off, the person who created the document cannot approve it, except the Director. Receipts and payments default to off (as before), the others default to on (as before, since nothing checked it).

**Staying compatible.** Documents that were already waiting before this change have no approval run. Approving them works as a plain single approval.

## Decisions made

**Quality and regulatory approvals are not configurable.** Item master, supplier approval, QC inspection and template, goods receipt release and sterilisation release stay always on. They are ISO 13485 controls, so the new page shows them as locked and the catalogue does not list them.

**Material Indent is left out.** Its approval records approved quantities per line, so auto approve and multi-level (an early level should not write quantities) need their own design.

**Purchase order stays DRAFT while waiting.** I kept the existing meaning of DRAFT as "waiting for approval" instead of adding a new status, because lists, filters and the receive picker all depend on it. A proper pending status is a separate change.

**Approval policy is replaced as a whole on save.** The rules of a document are deleted and written again in one transaction, so priorities can be reordered without clashes. Documents in flight are not affected because they keep their own copy.

**Switching approval off does not touch documents already waiting.** They stay waiting and can still be approved by hand.

## Notes

- The migration number 097 is now used by three files (`097_approval_policies.sql`, `097_hsn_master.sql`, `097_sales_note_reason_code.sql`). The names differ and the runner tracks file names, so they all apply, but a later migration should take the next free number.
- This commit also contains work that is not approvals: `src/modules/sales/dispatch/dispatch.ts` (the Ready tab also lists paid invoices that have no dispatch yet), plus `dispatchable` in `sales-invoice.schema.ts` and its filter in `sales-invoice.repository.ts`. I did not write or test these, so review them as their own change.
- Behaviour changes to know: self approval of a receipt or payment now fails with code `SELF_APPROVAL_NOT_ALLOWED` instead of `SEGREGATION_OF_DUTIES_VIOLATION`. An approved purchase order whose total goes down but stays above the limit now goes back for approval, before only an increase did.
- A role that is used in an approval rule cannot be deleted until the rule is changed (foreign key).
- The approval events are written for every action, but nothing shows them on the document screens yet.

## Next steps

- Apply `097_approval_policies.sql`, run `npm run root:seed`, then test each document on a copy of the data.
- Material Indent approval (quantity decisions with levels).
- Add a waiting status and an approve right, then the engine calls, for quotation, sales order, credit and debit notes, purchase quote, purchase bill, goods receipt and delivery challan.
- A pending approvals list and notifications to approvers.
- A proper pending status for purchase orders.

## Test plan

**Automated tests (none exist in this repo):**
- [x] `npx tsc --noEmit`: passes with no errors after all changes.
- [x] `npm run check:permissions`: 236 codes in use, all in the catalogue.
- [ ] Unit tests for the engine (rule matching, levels, self approval): not written, the repo has no test setup.

**Manual checks (local):**
- [ ] Apply the migration and walk each wired document through off, Simple, Multi-Level and Custom - not done, the configured database is a shared hosted one and I did not change it without asking.
- [ ] Re-approve after edit on a purchase order - not done, same reason.
- [ ] Existing waiting documents still approve with no approval run - not done, covered only by reading the code path.
