# 2026-12-01 - optional-pick-list (frontend)

## Summary

Before this PR there was no screen for a warehouse picking sheet between a confirmed sales order and its invoice. This PR adds Sales > Pick Lists (list, new, detail with Mark as Picked and Cancel) and an optional Pick List select on the invoice form that fills line quantities from what was picked. An invoice with no pick list has to look and work exactly as before: the select hides itself when the order has no picked pick list, and an empty value is not sent. It also has a small, separate layout fix for the manufacturing run cards. Both builds pass. The pick list pages were used live up to Mark as Picked; the invoice side was not yet clicked through end to end.

## What changed

| File | Change |
|---|---|
| `src/features/sales/pick-lists/*` (new) | `api.ts`, `queries.ts`, `types.ts` and three pages. List page with status filter. New page: pick a confirmed or partly delivered order, see its allocated lots (lot, expiry, location, allocated qty) and enter qty to pick (defaults to the full allocation, blank skips the lot). Detail page: edit picked qty while Picking, Mark as Picked, Cancel, and Create Invoice once Picked. |
| `src/routes/sales/pick-lists.tsx`, `pick-lists_.new.tsx`, `pick-lists_.$pickListId.tsx` (new) | Routes for the three pages. `new` accepts `?salesOrderId`. |
| `src/routeTree.gen.ts` | Regenerated for the new routes. |
| `src/components/layout/nav-items.ts` | "Pick Lists" menu item between Sales Orders and Invoices. |
| `src/features/auth/permissions.ts`, `route-permissions.ts` | `SALES.PICK.*` rights and the route guard on `/sales/pick-lists`. |
| `src/features/sales/status.ts` | Pick list badge variants and labels (Draft shows as "Picking"). |
| `src/features/sales/invoices/invoice-pick-list-field.tsx` (new) | Optional Pick List select under the Sales Order. Lists the order's picked, unbilled pick lists. Choosing one sets each matching line's qty to the picked qty for that item. Drops the value if it is no longer valid for the order. |
| `src/features/sales/invoices/invoice-form-fields.tsx`, `invoice-form.ts`, `types.ts` | `pickListId` in form values and the create input (empty is sent as undefined). Renders the new field. |
| `src/features/sales/invoices/invoice-new-page.tsx`, `src/routes/sales/invoices_.new.tsx` | Accepts `?pickListId` (only together with `salesOrderId`) so Create Invoice on a pick list opens with it pre-selected. |
| `src/features/sales/invoices/invoice-edit-page.tsx` | Passes `invoiceId` so the invoice's own pick list stays selectable while editing. |
| `src/features/sales/invoices/invoice-order-field.tsx` | Changing or clearing the sales order also clears the pick list. |
| `src/features/sales/invoices/invoice-view-details.tsx` | Shows the linked pick list as a link. |
| `src/features/sales/invoices/queries.ts` | Creating, editing or cancelling an invoice refreshes pick list queries (a pick list shows its invoice). |
| `src/features/production/manufacturing/run-input-material-card.tsx`, `run-sub-bom-card.tsx`, `run-parameter-fields.tsx` | Layout only, not related to pick lists: fixed two-row card headers and single-line labels so side-by-side cards and inputs line up; the spec hint moved under the parameter input using a subgrid. No logic change. |

## Why

The warehouse needed a sheet of which lots and locations to pull for an order and a place to record a short pick, and billing should be able to follow what was actually picked. It had to be optional so teams that invoice straight from the sales order see nothing new.

## How

**Defaults to the full allocation**: on the new page each lot's qty starts at its allocated qty, so the common case is pick order, Create. The form blocks qty above the allocation before calling the server.

**Pre-selected from the pick list**: Create Invoice on a Picked list opens `/sales/invoices/new?salesOrderId=..&pickListId=..`. The order's lines arrive later, so the field waits for them and applies the picked quantities once.

**Hidden when there is nothing to pick**: the field returns nothing when no order is chosen or the order has no picked, unbilled pick list, so the normal invoice form is unchanged.

## Decisions made

**Pick list quantities fill the invoice lines on the client.** The server only validates the link. This keeps the invoice save path the same as today and lets the user still change quantities after choosing a pick list.

**Field hidden rather than shown empty.** Fewer controls for the common case. The downside is a user may wonder where the field is when the order has no picked list yet (this came up while testing). Showing it disabled with a hint is an easy change if preferred.

## Notes

- Needs the backend migration 062 and `npm run root:seed` on the backend, otherwise the Pick Lists menu item is hidden for every role.
- Line endings: `queries.ts`, `routeTree.gen.ts` and the three manufacturing files show Git's "LF will be replaced by CRLF" warning. Worth a look so the diff does not grow on commit.

## Next steps

- Decide whether the invoice Pick List field should always show, with a hint when nothing is picked yet.

## Test plan

**Automated tests (no test suite in this repo):**
- [x] `npm run build` (`tsc -b && vite build`): passes.
- [x] `eslint` on `src/features/sales/pick-lists`, `src/features/sales/invoices`, `src/features/production/manufacturing`: 0 errors, 5 warnings, all in manufacturing files this PR does not touch.

**Manual checks (local):**
- [x] Opened Pick Lists, created PL260001 for SO260030 from its allocated lots: saved and opened the detail page with status Picking.
- [x] Opened a new invoice for SO260030 before anything was picked: the Pick List field did not show, as designed.
- [x] Clicked Mark as Picked on PL260001: got "Internal server error" (a backend query bug, fixed in the backend PR).
- [ ] Mark as Picked again after the fix, then Create Invoice with the pick list pre-selected and quantities filled - not yet clicked through.
- [ ] Edit an invoice billed from a pick list, cancel it and see the pick list offered again - not yet run.
- [ ] Manufacturing run cards at narrow and wide widths - layout change only, not checked in the browser here.
