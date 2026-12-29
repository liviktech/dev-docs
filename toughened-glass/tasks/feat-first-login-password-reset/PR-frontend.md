# 2026-12-28 - first-login-password-reset (frontend)

## Summary

Users who got an admin-generated password had no prompt to replace it, and nobody could change their own password from inside the app. This PR adds a Set New Password popup that cannot be dismissed on first login, and a Change Password option in My Profile.

The same PR also has some table clean-ups: the Add Product "Size and Other Configurations" table is split into tabs with a row and column highlight, the PI Status table gets a Customer column and hides empty columns per tab, and the Sales Order Draft tab hides the PI Number column.

All of it was checked in the browser by the author. The backend for the password parts is in the matching `PR-backend.md`, and migration 326 must be run first.

## What changed

| File | Change |
|---|---|
| `src/features/auth/set-new-password-dialog.tsx` (new) | `SetNewPasswordGate` and `SetNewPasswordDialog`. Shown over the blurred dashboard when the user is flagged with a temporary password. Fields: Temporary, New, Confirm. It cannot be closed by clicking outside. "Sign Out" is the only way out. After saving, the user is sent to the login page. Built on the shared `FormDialog` so it looks like the other modals. |
| `src/features/auth/change-password-dialog.tsx` (new) | `ChangePasswordDialog` with Current, New and Confirm fields, an eye toggle, and the password rule hint. Success message: "Password changed successfully. Other devices have been signed out." |
| `src/features/auth/schema.ts` | Shared strong-password rule, `setInitialPasswordSchema` and `changePasswordSchema` (mirror the backend). |
| `src/features/auth/api.ts` | `AuthUser.mustChangePassword`, `setInitialPassword(...)` and `changePassword(...)`. |
| `src/features/auth/auth-context.tsx`, `guards.ts` | Login caches the user as normal, including a flagged user, so the dashboard shows behind the popup. Guards behave as before. |
| `src/features/auth/login-form.tsx` | Shows a green "password changed" notice once after the user comes back from setting a new password. |
| `src/routes/__root.tsx` | Mounts `SetNewPasswordGate` next to the toaster, so it shows on any page. |
| `src/components/layout/user-profile-modal.tsx` | New "Change Password" button in the footer that opens the dialog. This modal is used by both the desktop sidebar and the mobile menu, so both get it. |
| `src/features/pi-status/components/pi-status-table.tsx` | Customer column moved between Work Order and PI Date. New `showWorkOrder` and `showPaymentStatus` options that drop those columns. |
| `src/features/pi-status/pi-status-page.tsx` | Work Order column shows only on the Approved, Closed and All tabs. Payment Status column is hidden on the Pending and Customer Approval tabs. |
| `src/features/order-booking/header-detail-tab.tsx` | PI Number column is left out of the Sales Order Draft tab. |
| `src/features/order-booking/size-details-panel.tsx` | Add Product table columns are grouped: the first 6 (Unit, Top Width, Bottom Width, Left Length, Right Length, Qty) under a "Dimensions" heading, and the rest split into two tabs, "Size Details" (A-SQM to C-SQFT) and "Other Configurations". |
| `src/features/order-booking/entry-table.tsx` | The shared table gets tab support (pinned first columns, tab bar above the A-SQM column, fixed Action column, slide animation on tab switch) and a row and column highlight for the field being edited. |

## Why

The temporary password only helps if the user is made to replace it, so the popup has to block the app. Change Password in My Profile gives users a normal way to rotate their own password. The table changes remove sideways scrolling in the Add Product modal and remove columns that are always empty on some tabs.

## How

**Set New Password popup**: the gate watches the signed-in user. If `mustChangePassword` is true it opens a popup that cannot be dismissed over the dashboard, which is blurred behind it. The backend also blocks every other API, so closing it by other means would not help. Saving signs the user out and sends them to the login page, where the old temporary password no longer works.

**Change Password**: opened from My Profile. The backend sends fresh cookies, so the current browser stays signed in and the frontend does nothing more than show a success message. Any other browser is signed out and sees the existing session-expired dialog on its next request.

**Add Product tabs**: the 6 pinned columns keep a fixed width so they do not move when the tab changes. The tab bar is the shared `FilterTabs` component, placed above the A-SQM column. Only the tab columns slide in when the tab changes.

**Highlight**: when a field in the table has focus, its row and column get a thin cyan line on each side, joined into one band, with a light tint. The focused cell gets a stronger outline. The highlight is cleared when focus leaves the table, but not when focus moves into a dropdown opened from a cell.

**Hidden columns**: the columns are still defined once. The table filters them by tab before drawing, so the CSV export and the mobile view are unchanged.

## Decisions made

**Popup over the blurred dashboard, not the login page.** The first version showed it on the login page. The dashboard behind it matches how users expect the app to feel after login.

**Shared `FormDialog` and `FilterTabs`.** The first versions had their own look. They were changed to use the existing components so they match the other modals and tabs.

**The highlight is a joined band, not a box on every cell.** A border on every highlighted cell looked like a grid of boxes, so only the outer lines of the row and column are drawn.

**The Sales Order Draft tab hides PI Number.** A Sales Order that goes back to Draft after an approved PI change request still has its PI, and its number is not shown on the Draft tab now.

## Notes

- `EntryTable` is shared with the FIR piece dialog. That dialog has no tabs, so only the highlight change applies there.
- `ESLint` reports 3 errors in `size-details-panel.tsx` (`no-explicit-any` and `set-state-in-effect`). They were there before these changes.

## Test plan

**Automated tests:**
- [x] Frontend `npx tsc -p tsconfig.app.json --noEmit`: clean.

**Manual checks (local, in the browser, by the author):**
- [x] Log in with a generated password: the Set New Password popup shows over the blurred dashboard, cannot be dismissed, and saving sends the user to login. The temporary password no longer works.
- [x] My Profile, Change Password: wrong current, weak, mismatched and same-as-current are rejected. A valid change keeps this browser signed in and signs out the other one.
- [x] Add Product, Size and Other Configurations: the Dimensions heading, the two tabs, the tab animation and the row and column highlight.
- [x] PI Status: Customer column position, Work Order column on Approved, Closed and All only, Payment Status hidden on Pending and Customer Approval.
- [x] Sales Order, Draft tab: PI Number column is hidden, and still shows on the other tabs.
