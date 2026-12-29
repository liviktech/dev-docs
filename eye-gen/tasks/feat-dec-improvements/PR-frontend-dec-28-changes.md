# 2026-12-28 - auth-configurations-add-item (frontend)

**Companion PR**: `eyegen-tool-backend` (`<backend PR link>`). Merge the backend first and deploy both close together. While only one side is live, creating an employee or a company fails, because the backend now requires a password. The Render settings and the new right are listed in the backend PR.

## Summary

| Change | Before | Now |
|---|---|---|
| Passwords | New accounts got one shared password, which was shown in the forms. Users could not change it | Password field on the create forms, filled with a random one, and Change Password in the profile |
| Company Profile, Configurations tab | No way to see which account sends the emails and WhatsApp messages | View only tab with a card for each channel. Secrets show as "Saved, Hidden" |
| Add Item button | Under the table on most forms, in different styles | At the right end of the Line Items heading on seven Sales and Purchase forms, in the application's teal |

The type check passes on exactly these changes. The password screens were tried in the browser on an in-memory test database. The Configurations tab was seen with sample data only, not signed in.

**Left out on purpose:**
- **Division Profitability** - it is in the same working folder but is not part of this commit. It will be reviewed and committed separately.
- **The Pricing dropdown width on purchase order and purchase bill** - the fix is in the working folder but is not in this commit. See "Notes".
- **Forgot password** - the link is hidden until there is an email provider and a reset page.
- **Editing the connection details** - the tab is view only. They are managed in the notification service.

**Also on this branch:** the quotation customer approval work by Lohit-LivikTech (`9e67143`) was merged in today, so it shows in the PR diff. It is not described here.

## What changed

### Passwords (commit `fd47cef`)

| File | Change |
|---|---|
| `src/features/auth/change-password-dialog.tsx` (new) | The Change Password popup |
| `src/features/auth/profile-dialog.tsx` | Change Password button is back and opens the popup. Old commented code removed |
| `src/features/auth/schema.ts`, `api.ts`, `queries.ts` | Password rules and the change password request |
| `src/features/auth/login-form.tsx` | "Forgot password?" is commented out |
| `src/features/master-data/employees/components/employee-form.tsx` | Password field with copy button, beside Assign Role. Roles show the name only |
| `src/features/master-data/employees/components/employee-drawer.tsx`, `src/features/master-data/employees/api.ts`, `types.ts` | Send the password, and get a suggested one |
| `src/features/company/company-form.tsx`, `schema.ts`, `api.ts` | Director Password field on New Company |
| `src/features/company/companies-page.tsx` | The note showing the shared password is removed |
| `src/features/root-auth/api.ts` | Superadmin logout calls `/root-user/logout`, so the session really ends |

### Configurations tab

| File | Change |
|---|---|
| `src/features/master-data/company-profile/configurations-tab.tsx` (new) | The Email and WhatsApp cards |
| `src/features/master-data/company-profile/company-profile-page.tsx` | Shows the tab to users with the right. The unsaved changes question now works for any tab |
| `src/routes/master-data/company-profile.tsx` | Accepts `?tab=configurations` |
| `src/features/notifications/settings/api.ts`, `queries.ts`, `types.ts` | Loads the connections |
| `src/features/auth/permissions.ts` | Adds `NOTIFICATION.CONNECTION.VIEW` |

### Add Item button

| File | Change |
|---|---|
| `src/components/document/document-ui.tsx` | New shared `AddItemButton` |
| `src/features/sales/quotations/quotation-lines-grid.tsx` | The shared sales line table lets the heading's button add a line. Its own button under the table is removed |
| `src/features/sales/quotations/quotation-form-fields.tsx`, `src/features/sales/sales-orders/sales-order-drawer.tsx`, `src/features/sales/invoices/invoice-form-fields.tsx` | Button in the heading |
| `src/features/purchase/material-indents/components/create-general-indent-page.tsx`, `src/features/purchase/rfqs/components/rfq-create-page.tsx` | Button in the heading |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx`, `src/features/purchase/purchase-bills/purchase-bill-form-page.tsx` | Button in the heading. Import moves after Pricing on the purchase order |
| `src/features/sales/outward/note-form-parts.tsx` | "Add Line" on credit / debit note charges has the same look and place |

## Why

**Passwords:** every new account started with the same password, it was visible in the web app's code, and users had no way to change it.

**Configurations tab:** the company wanted to see which email and WhatsApp accounts are in use without opening the notification service.

**Add Item button:** the button was in a different place and style from form to form.

## How

**First password**: the form asks the backend for a random password and fills it in. It can be copied or replaced. If it cannot be loaded, the field stays empty and one can be typed. It cannot be viewed after saving.

**Change password**: a wrong current password shows under its own field. After a change, the user stays signed in here and is signed out on other devices.

**Configurations**: a channel with no connection shows "No services configured" inside its card. If the service cannot be reached, a message with Try Again is shown.

**Add Item**: the rules for when the button shows did not change. It is still hidden on a purchase bill linked to a purchase order and on an invoice made from a verified pick and pack.

## Bugs found while testing (already there before, not fixed here)

**1. Lint errors in files this PR touches.** Two "unexpected any" errors in `companies-page.tsx` and `company-form.tsx`, and one "setState in effect" error in `purchase-bill-form-page.tsx`.

## Notes

- **Known layout problem in this commit:** on the purchase order and purchase bill the Pricing dropdown takes the full width and pushes Add Item to the next line. The fix is one class (`w-auto`) in each file and is in the working folder, not staged.
- The Configurations tab shows "No services configured" until the updated notification service is deployed, even if email is working.
- The employee list heading still says "Assigned Role". Only the form label changed.

## Next steps

- Commit the Pricing dropdown fix.
- Add the password reset page, then bring back "Forgot password?".

## Test plan

**Automated checks (on the staged files only, without the division work):**
- [x] Type check: passed
- [ ] Lint on the changed files: 3 errors, listed under "Bugs found while testing"
- [ ] Production build of the staged files alone: not run. It passed with the whole working folder

**Passwords (browser, in-memory test database):**
- [x] Create an employee and a company with an edited and a suggested password: both could sign in
- [x] Change Password popup: tried
- [ ] Login page after hiding "Forgot password?" - not checked on its own, covered by the type check

**Configurations tab:**
- [x] Tab with sample data, desktop and phone sizes: shown correctly
- [ ] Signed in, with a real API key - not tried, needs the updated notification service

**Add Item button:**
- [x] Line table shared by quotation, sales order and invoice: each click added a row
- [x] Purchase order and purchase bill: opened on a local test database, which is how the layout problem above was found
- [ ] Material indent, RFQ and credit / debit note forms - not opened
