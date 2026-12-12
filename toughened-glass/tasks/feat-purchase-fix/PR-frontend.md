# 2026-12-09 - action-level-rbac-rights (frontend)

## Summary

Buttons in Enquiry, Final Invoice, Dispatch and Order Booking were shown or hidden using a general right such as Edit, Approve or Control. This PR makes each button follow its own new right (see the backend PR). A user without the right no longer sees the button. It also hides the Final Invoice Preview and Print buttons in Dispatch when the user has no preview right, and removes the Purchase Add to Stock right and Order Booking Change Cancel right from the screens.

## What changed

| File | Change |
|---|---|
| `src/features/auth/permissions.ts` | New right codes for Order Booking change, Enquiry actions, Final Invoice actions and Dispatch actions. Removed Add to Stock and Order Booking Change Cancel. |
| `src/features/enquiries/capabilities.ts` | New flags for Clone, Cancel, Reopen, Convert (needs Enquiry Convert and Order Booking Add), Change View, Change Request and Change Approve. |
| `src/features/enquiries/enquiries-page.tsx` | The row menu no longer goes read-only just because the user lacks Edit. Cancel, Reopen, Clone, Change Request and the Change Requests button each follow their own right. |
| `src/features/change-requests/change-request-dialogs.tsx` | Cancel on other people's requests follows the review right. |
| `src/features/order-booking/capabilities.ts` | Change View, Change Request and Change Approve flags. No Change Cancel. |
| `src/routes/orders.tsx` | The Change Requests button needs Change View. Review needs Change Approve. |
| `src/features/final-invoices/capabilities.ts` | Edit, Cancel and Reopen use their own rights. |
| `src/features/final-invoices/final-invoices-page.tsx` | Reopen is offered only with the Reopen right. |
| `src/features/dispatch/capabilities.ts` | New `getDispatchActionRights`, one flag per Dispatch action. |
| `src/features/dispatch/dispatch-page.tsx` | Removed the single Control flag and the read-only props. Each handler is passed only when the user has its right. Invoice Preview and Print are hidden without the Final Invoice preview right. |
| `src/features/dispatch/components/postpone-requests-modal.tsx` | New `canAccept` and `canReject` props that hide the Accept and Reject buttons. |
| `src/features/dispatch/components/delivery-order-modal.tsx` | New `canDownload` and `canPrint` props that hide the Packing Slip Download and Print buttons. |
| `src/features/dispatch/components/dispatch-detail-modal.tsx` | Generate e-Way Bill and Update Vehicle follow the new Dispatch rights. Viewing the e-Way Bill is unchanged. |
| `src/features/inventory/capabilities.ts` | Removed the Add to Stock flag. |
| `src/features/inventory/purchase-tab.tsx` | The old Add to Stock menu item no longer checks the removed right (it was already never shown). |
| `tests/dispatch-capabilities.test.ts` | Tests for `getDispatchActionRights`. |
| `tests/final-invoice-capabilities.test.ts` | Edit, Cancel and Reopen follow their own rights. |
| `tests/inventory-capabilities.test.ts` | Removed Add to Stock from the "View does not carry any other action" list and corrected one expectation. |

## Why

The backend now has a separate right for each action. The screens have to hide the buttons the same way, otherwise a user sees a button and gets a "not allowed" error when they click it. In Dispatch, the Final Invoice Preview and Print buttons were shown to everyone, even users who could not open the preview.

## How

**One flag per action**: each capability file turns a right into a plain true or false flag, and the page uses that flag. Dispatch has one helper, `getDispatchActionRights`, so the table, the detail window and the PI window all use the same answer.

**Pass the handler only with the right**: in Dispatch the Postpone, Cancel, Reopen, Generate e-Way Bill and Update Vehicle handlers are passed down only when the user has the right, so the button is hidden instead of greyed out.

**Defaults keep other screens working**: the new `canAccept`, `canReject`, `canDownload` and `canPrint` props default to true, so any other place that opens these windows is unchanged.

## Decisions made

**Buttons are hidden, not disabled.** This follows how the other rights work.

**Packing Slip opening still needs only Dispatch View.** Only Download and Print are separate.

## Bugs found while testing (already there before, not fixed here)

**1. "Generate e-Invoice shows only while there is no IRN" fails** in `tests/final-invoice-capabilities.test.ts`. It failed before this work.

**2. Five tests fail** in `tests/inventory-capabilities.test.ts`: direct edit on a pending purchase, a waiting edit request, add payment state, and the Purchase Return approve and reject flags. They still describe the old purchase flow (Pending Stock, direct edit) and no longer match the staged flow (Bill, Quality Check, Done). None of them are about Add to Stock.

## Notes

- Not changed: the mobile (PWA) dispatch detail, the Final Invoice GST panel (still uses the old e-Way Bill check), and the mobile enquiry detail (still uses the old check).
- `AddToStockDialog` is still in the code because other screens import the bank account card from the same file.

## Next steps

- Update or fix the failing capability tests listed above.
- Move the mobile screens to the new rights if they need the same separation.

## Test plan

**Automated tests:**
- [x] `tests/dispatch-capabilities.test.ts`: `getDispatchActionRights` gives each flag only with its own right. Passing.
- [x] `tests/final-invoice-capabilities.test.ts`: Edit, Cancel and Reopen follow their own rights. Passing, except the e-Invoice IRN case that already failed.
- [ ] `tests/inventory-capabilities.test.ts`: 18 passing, 5 failing (listed above, already failing, not about this change).
- [x] `npx tsc --noEmit -p tsconfig.app.json`: no errors.

**Manual checks (local):**
- [x] Tested in the browser by the developer.
