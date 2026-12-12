# 2026-12-12 - rights-and-screen-fixes (backend)

## Summary

This PR fixes a set of rights and data problems found while using the app with limited roles. A user with only Rejected Stock View could not open the QC check, Return to Supplier had no right of its own, the two FIR status moves had no rights of their own, a Dispatch user could not open a FIR from the FIR number, decided postpone requests disappeared, and two report dropdowns showed no reps or the wrong reps. It also adds an Order Booking Create PI right, and makes three actions tick the rights of the screen they lead into. It also moves every Archive view right into the Archive module, with one right per kind of record. The changes were tested in the browser, except the Archive rights, which are not tried there yet.

**The New Return button on the Purchase Return tab is not changed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/264_rejected_stock_return_right.sql` (new) | Adds the right "Rejected Stock - Return to Supplier". Roles and users who already had Rejected Stock View and Purchase Return Raise are given it. |
| `src/database/migrations/265_fir_status_move_rights.sql` (new) | Adds "FIR - Move to In Progress" and "FIR - Move to Resolved". Roles and users who had FIR Edit are given both. Updates the FIR Edit description. |
| `src/database/migrations/266_linked_rights_and_create_pi.sql` (new) | Adds "Order Booking - Create PI" and the new dependencies of Enquiry Convert, Purchase Quality Check and Purchase Rejected Stock. Gives the linked rights to whoever already holds those actions, and Create PI to whoever had Order Booking View and PI Status Add. |
| `src/database/migrations/267_archive_view_rights.sql` (new) | Renames the five archive view rights and moves them into the Archive module, so roles keep them. Adds view rights for Enquiries, Check In / Out and Purchase Returns, given to those who could see those records. |
| `src/modules/archive/archive.service.ts` | Each kind of record is listed with its own Archive view right. No kind borrows its module's View any more. |
| `src/shared/rbac/permissions.ts` | Eight Archive view rights (five renamed, three new). The four new rights in the catalog (with the new `CREATE_PI` action), the three new dependency lists, and the new FIR Edit and Enquiry Convert wording. |
| `src/modules/inventory-qc/qc.routes.ts` | One QC check and its attachment file can also be read with Rejected Stock View. The QC list and all QC writes are unchanged. |
| `src/modules/inventory-purchase-return/purchase-return.routes.ts` | The returnable lines route and the raise route accept Purchase Return Raise or the new Rejected Stock right. |
| `src/modules/inventory-purchase-return/purchase-return.controller.ts` | Works out whether the request is limited to rejected sheets: asked for by the screen, or forced when the user does not have Purchase Return Raise. |
| `src/modules/inventory-purchase-return/purchase-return.service.ts`, `purchase-return.rules.ts` | A rejected only return is capped at the open QA rejected sheets of the line (new `rejectedReturnable` rule). |
| `src/modules/inventory-purchase-return/purchase-return.schema.ts` | New optional `rejectedOnly` field on the raise body. |
| `src/shared/constants/error-messages.ts` | New message for a line with no open rejected sheets. |
| `src/modules/fir/fir.routes.ts` | Each status move asks for its own right. One FIR (`GET /:id`) can also be read with Dispatch View. |
| `src/modules/dispatch/dispatch.repository.ts`, `dispatch.service.ts` | The postpone requests list returns decided requests too, with the decision, note, who decided and when. The older date requests route still returns waiting ones only. |
| `src/modules/report/sales-rep-history/sales-rep-history-report.repository.ts`, `sales-rep-history-report.service.ts` | The Sales Executive dropdown lists names from the Sales Rep master. The filter ignores case and outer spaces. |
| `src/modules/sales-visit/sales-visit.service.ts` | The report filter options now include the sales reps, so the Sales Visit Register and Sales Rep Achievement dropdowns are filled. |
| `tests/fir-route-rights.test.ts` | New rights in the route table, and a new case for the status route. |
| `tests/order-booking-route-rights.test.ts`, `tests/pi-status-route-rights.test.ts` | New archive right names, and PI Status now has one right fewer. |
| `tests/inventory-route-rights.test.ts`, `tests/purchase-return-route-rights.test.ts`, `tests/rbac-permission-catalog.test.ts` | Route tables and the catalog list updated for the changes above. The catalog test now allows a short list of dependencies across modules. |

## Why

Roles are now set up per action, so each screen action needs a right that can be ticked on its own, and a screen that shows a link must also be allowed to read what the link opens. The postpone requests list should keep history the same way Change Requests does. The Sales Rep History dropdown was built from free text names saved in the history, which held old, misspelt and test names. Some actions lead into another screen, so ticking them alone gave a button that stayed hidden or could not save. Archive rights were spread over several modules, and some kinds of record had none of their own.

## How

**Rejected only returns**: the Rejected Stock screen sends `rejectedOnly`. A user who only has the new right is always treated as rejected only, even if the flag is not sent, so the API cannot be used to return good stock with it. The cap is checked both when listing returnable lines and when saving.

**FIR status moves**: the route reads the wanted status from the body and asks for the matching right. Anything other than In Progress asks for the Resolved right and then fails validation.

**Postpone requests**: waiting requests come first (oldest first), then decided ones (newest first).

**Archive rights**: the Archive module now holds View Order Bookings, Proforma Invoices, Enquiries, Check In / Out, Purchases, Purchase Returns, Party Material and Expenses, next to Restore. Restore still needs the view right of that kind.

**Linked rights**: ticking a right now ticks these too, along with what they need.

| Right | Also ticks |
|---|---|
| Order Booking Create PI | Order Booking View, PI Status View and Add |
| Enquiry Convert | Order Booking Add and Product Add |
| Purchase Quality Check | Quality Check View and Enter |
| Purchase Rejected Stock | Rejected Stock View |

**Nobody loses an action**: migrations 264 and 265 give the new rights to whoever could already do the action, and 266 keeps Create PI for those who had the button. 267 keeps what each role can see in the Archive. All four are safe to run again.

## Decisions made

**Rejected Stock return is a separate right with a narrow reach.** We did not give Rejected Stock users the Purchase Return Raise right, because that also allows returning good stock. Raising from the Purchase Return tab works as before.

**Dispatch View can read one FIR only.** The FIR register, its lookups and all FIR writes still need FIR rights. Note that the route does not check that the FIR is linked to a dispatch, so a Dispatch user can read any FIR whose id they have.

**The Sales Rep dropdown uses the master, including inactive reps.** Inactive reps keep their past assignments, so they stay in the list. History entries under a name that is not in the master still show when no rep is picked, but cannot be picked from the dropdown.

**Create PI is a screen only right.** It decides whether the button shows. The API still checks PI Status Add when the invoice is saved, because it cannot tell where the request came from.

**One view right per kind, not a single Archive View.** A single right would let anyone who has it see every module's deleted records.

**Deleted stock lots have no right.** They stay for administrators only, as before.

**PI Status Add is not linked to Order Booking Add.** Only New PI in Direct mode needs it, and From Booking users would get more access than they need.

## Notes

- Migrations 264 to 267 are applied on the shared database. Run `npm run migrate` on any other database before using the frontend PR, or non admins lose the Archive screen.
- A role that had FIR Edit keeps both moves. A role made from now on needs the move rights ticked separately.

## Test plan

**Automated tests (full run before the Create PI and linked rights change: `tests/` 1408 of 1437 passing, 10 failing, `src/` 94 of 94 passing. After it, only the rights tests were run again):**
- [x] `tests/fir-route-rights.test.ts`: every FIR route has the right listed, and the status route allows only the right of the move.
- [x] `tests/purchase-return-route-rights.test.ts`: the returnable and raise routes accept either right.
- [x] `tests/inventory-route-rights.test.ts`: one QC check and its file accept QC View or Rejected Stock View.
- [x] `tests/rbac-permission-catalog.test.ts`: the catalog and migrations 264, 265 and 266 match (424 of 424 passing).
- [x] `tests/order-booking-route-rights.test.ts` and `tests/inventory-route-rights.test.ts`: passing after the change.
- [x] Type check (`tsc --noEmit`): passes.
- [x] Migrations 266 and 267 each run twice on a temporary local database, with no errors.
- [x] `tests/pi-status-route-rights.test.ts` and the three rights test files above, after the Archive change: passing, except two PI route tests that were failing before it.

**Manual checks (local):**
- [x] The Archive module in the Roles screen shows all the archive rights, and each one opens only its own records.
- [x] Ticking Create PI, Enquiry Convert, Purchase Quality Check or Purchase Rejected Stock in the Roles screen ticks the linked rights.
- [x] A role with Rejected Stock View opens the QC details from the Rejected Stock row.
- [x] Return to Supplier shows with the new right, and Return Now cannot go above the QA rejected sheets.
- [x] The FIR move options show only with their own right.
- [x] A Dispatch View user opens the FIR from the FIR number on the Dispatch screen.
- [x] Postpone Requests shows past requests under All.
- [x] The sales rep dropdowns on the Sales Visit Register, Sales Rep Achievement and Sales Rep History reports list the reps.
