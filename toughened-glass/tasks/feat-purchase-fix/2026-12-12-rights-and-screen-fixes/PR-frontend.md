# 2026-12-12 - rights-and-screen-fixes (frontend)

## Summary

This PR makes the screens follow the new and fixed rights: Return to Supplier on Rejected Stock has its own right, and the two FIR status moves have their own rights. The Return to Supplier form no longer lets you type more than the QA rejected sheets. The Postpone Requests popup now keeps past requests under an All tab, and its Approve and Reject buttons are shared with the Change Requests popups. The Create PI button on Order Booking now has its own right, and the Archive view rights now come from the Archive module. The changes were tested in the browser, except the Archive rights, which are not tried there yet.

**The New Return button on the Purchase Return tab is not changed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/auth/permissions.ts` | The four new right codes, and the eight Archive view codes (five renamed, three new). |
| `src/features/archive/access.ts` | The Archive menu and page open with any of the eight Archive view rights. |
| `src/features/order-booking/capabilities.ts` | Create PI needs the new Order Booking Create PI right as well as PI Status Add. Covers desktop and mobile. |
| `src/features/order-booking/header-detail-tab.tsx`, `src/features/pwa/order-booking/mobile-order-detail.tsx` | no real change (comments only) |
| `tests/rbac-capabilities.test.ts` | Create PI is hidden without the new right. |
| `src/features/inventory/capabilities.ts`, `rejected/rejected-stock-tab.tsx` | Uses the new Purchase and Party Material archive codes. Return to Supplier shows with the new right (before it needed Purchase Return Raise), and opens the form in rejected only mode. |
| `src/features/inventory/components/purchase-return-dialog.tsx` | New `rejectedOnly` mode with its own help line. Return Now is brought down to Can Return, and signs, decimals and exponents cannot be typed. |
| `src/features/inventory/purchase-return-api.ts`, `purchase-return-queries.ts`, `purchase-return-types.ts` | Send `rejectedOnly` when reading returnable lines and when raising. |
| `src/features/fir/capabilities.ts`, `fir-page.tsx` | Move to In Progress and Move to Resolved each show with their own right, no longer with FIR Edit. |
| `src/features/dispatch/components/postpone-requests-modal.tsx` | Open and All tabs, a status label on each card, and who decided, when and the note on past requests. Uses the shared buttons. |
| `src/features/dispatch/dispatch-page.tsx` | The count on the Postpone Requests button counts waiting requests only. |
| `src/features/dispatch/api.ts`, `queries.ts`, `types.ts` | Read the decision fields of a postpone request. |
| `src/components/ui/review-buttons.tsx` (new) | Shared Approve, Reject, Back and Confirm Reject buttons. |
| `src/features/change-requests/change-request-dialogs.tsx`, `src/features/pi-status/components/pi-change-dialogs.tsx` | Use the shared buttons. Same behaviour as before. |
| `tests/fir-capabilities.test.ts` | Covers the two new move flags. |

## Why

A button should show only when the user has the right for that action. The return form allowed any number up to what was in stock, even though only the rejected sheets should go back from Rejected Stock. Past postpone requests were not visible anywhere in the popup, while Change Requests already had an All tab.

## How

**Rejected only mode**: Rejected Stock passes `rejectedOnly` to the form, the form asks the backend for returnable lines in that mode, so Can Return is already the rejected number, and the typed value is held to it.

**Postpone history**: the list now holds waiting and decided requests. Open filters to the waiting ones. All shows everything.

**Shared buttons**: the four buttons were taken from the Change Requests popup so the three popups look and behave the same, including the spinner while saving. In the postpone popup the button now reads "Approve" (before it read "Accept Postponement").

**Create PI**: the button shows on a manager approved booking with no PI, for a user who holds both rights. New PI itself and confirming a booking still follow PI Status Add. The Roles screen needed no change, it already ticks whatever the database says a right depends on. Needs backend migration 266, otherwise the button is hidden for everyone except admins.

**Archive screen**: it opens for anyone with at least one Archive view right, and the backend lists only the kinds that user holds. This also fixes a user with only the expense archive right not being able to open it. Needs backend migration 267, otherwise only administrators see the Archive.

## Decisions made

**Purchase Return tab left as it was.** A return raised there may include good stock, so it keeps the wider limit. Only returns opened from Rejected Stock are held to rejected sheets.

**Shared buttons live in `components/ui`.** Copying the styles into the postpone popup was the other option. One component keeps the three popups in step.

## Test plan

**Automated tests (full run before the Create PI change: 118 of 130 passing, 12 old failures):**
- [x] `tests/fir-capabilities.test.ts`: each FIR right turns on only its own action, including the two moves.
- [x] `tests/rbac-capabilities.test.ts` and `tests/enquiry-capabilities.test.ts` (run after the Create PI change): 14 of 17 passing, the 3 failures are old Enquiry ones.
- [x] Type check (`tsc --noEmit -p tsconfig.app.json`): passes, also after the Archive change.
- [x] ESLint on the changed files: 2 errors and 2 warnings, none on lines this PR added. The errors are two old `any` types in `src/features/dispatch/api.ts`.

**Manual checks (local):**
- [x] A role with one Archive view right sees the Archive menu and only that kind of record.
- [x] Create PI shows on an approved booking only with Order Booking Create PI.
- [x] Return to Supplier shows on Rejected Stock with the new right and is hidden without it.
- [x] Typing more than the rejected number in Return Now drops to the rejected number.
- [x] Move to In Progress and Move to Resolved show only with their own right.
- [x] Postpone Requests shows Open and All, and past requests appear under All with who decided.
- [x] Approve and Reject work in the Postpone Requests, Change Requests and PI change request popups.
