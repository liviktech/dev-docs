# 2026-12-28 - auth-and-configurations (backend)

**Companion PR**: `eyegen-tool-frontend` (`<frontend PR link>`). Merge this one first and deploy both close together. While only one side is live, creating an employee or a company fails, because the backend now requires a password.

**Companion change**: `notification-backend`, commit `4a04b3e` on `main` (returns the connection details for the Configurations tab). Deploy it first. If it is late, nothing breaks, but the tab shows "No services configured".

**Setup**: these changes have no migration.

| Where | What to do |
|---|---|
| Render, UAT backend | Set `PUBLIC_API_BASE_PATH` to `/uat-api/v1` |
| Render, dev backend | Set `PUBLIC_API_BASE_PATH` to `/dev-api/v1` |
| Render, every backend | Deploy, sign in once through the web app, read `forwardedHops` on that `/auth/login` log line, and set `AUTH_PROXY_HOPS` to that number |
| Database | Run `npm run root:seed`, then give `NOTIFICATION.CONNECTION.VIEW` to the roles that need the Configurations tab. Directors see it without this |

## Summary

| Change | Before | Now |
|---|---|---|
| Login and passwords | All new accounts got one shared password and could not change it. Signed out users kept API access until their token expired. A company role named Superadmin could open the platform routes. Correct logins used up the login limit | Password is sent when the account is created, users can change it, sessions end at once, platform routes refuse company users, and only failed logins count |
| Company Profile, Configurations | No way to read which account sends the emails and WhatsApp messages | New view only endpoint with the connection of each channel. Secrets are never sent to EyeGen |

The type check passes on exactly these changes. The login work was checked with scripts on an in-memory test database, and the new endpoint against a stand-in service. Nothing was tried on UAT.

**Left out on purpose:**
- **Division Profitability** - it is in the same working folder but is not part of this commit. It will be reviewed and committed separately.
- **Password reset** - it needs an email provider and a reset page first.
- **Forcing existing users to change their password** - it would interrupt everyone still on the old one.
- **Editing the connection details** - they are managed in the notification service.

**Also on this branch:** the quotation customer approval work by Lohit-LivikTech (`b16e33e`) was merged in today, so it shows in the PR diff. It is not described here. It has its own migration, `137_quotation_customer_approval.sql`.

## What changed

### Login and passwords (commit `d470591`)

| File | Change |
|---|---|
| `src/shared/utils/session-guard.util.ts` (new) | Checks that the account is active and the session is not ended. The result is kept for 30 seconds and dropped as soon as something changes |
| `src/middlewares/auth.middleware.ts` | Uses that check on every signed-in request. Role and company come from the database, not the token. Superadmin routes refuse any company user. A database failure is now a server error, so it does not sign the user out |
| `src/middlewares/rate-limit.middleware.ts` | New login limits that count failed logins only, and a separate limit for creating employees |
| `src/modules/auth/*` | New `POST /auth/change-password`. The password is checked before the "deactivated" message. Refresh is safe when two requests arrive together. Reset saves the password before ending the sessions |
| `src/modules/director/*` | `password` is required when creating an employee. New `GET /director/generate-password`. A role change or deactivation applies on the next request |
| `src/modules/root-user/*` | The same for creating a company, with `GET /root-user/generate-password`. Same login, refresh and reset fixes |
| `src/modules/roles/role.service.ts` | A company role can no longer get the code `SUPERADMIN` |
| `src/shared/utils/password.util.ts` | Random password generator, and a login check that takes the same time for unknown emails |
| `src/shared/utils/refresh-token/refresh-token.util.ts` | Swaps a refresh token in one step, and clears the session check when a session ends |
| `src/shared/utils/cookie.util.ts`, `src/config/env.ts`, `.env.example` | Refresh cookie path comes from `PUBLIC_API_BASE_PATH`. New `AUTH_PROXY_HOPS` |
| `src/config/http-logger.ts` | Logs `forwardedHops`, the number of proxies only, never the addresses |
| `src/integrations/email/email.service.ts` | Message text, which can hold a reset link, is not logged in production |
| `src/shared/constants/roles.ts` | The shared default passwords are removed |
| `src/shared/types/auth.types.ts` | `sid` (session id) in the access token |
| `src/docs/swagger/director.swagger.ts`, `root-user.swagger.ts`, `CLAUDE.md` | Documentation only |

### Configurations

| File | Change |
|---|---|
| `src/modules/notification/notification-connection.service.ts` (new) | Reads the connections from the notification service and picks the fields to show for SMTP, Microsoft Graph and WhatsApp |
| `src/integrations/notification-service/client.ts` | New `listConnections` call |
| `src/modules/notification/notification.routes.ts`, `notification-settings.controller.ts` | New `GET /notifications/settings/connections`, with `NOTIFICATION.CONNECTION.VIEW`. The reply is not cached |
| `src/modules/notification/notification.types.ts` | Types for the reply |
| `src/database/seeds/admin/002_permissions.sql` | Adds `NOTIFICATION.CONNECTION.VIEW` |

## Why

**Login and passwords:** a review of the login code found gaps that let the wrong people in or kept access open after logout, and the refresh cookie never reached the backend on UAT and dev.

**Configurations:** the company wanted to see which email and WhatsApp accounts are in use without opening the notification service.

## How

**Ending a session at once**: the access token now carries the id of its session. Each request checks that session and the account. Tokens issued before this change have no session id and are refused, so users who are signed in may have to sign in once more.

**Refresh cookie path**: on UAT and dev the browser uses `/uat-api/v1` and `/dev-api/v1`, but the cookie was set for `/api/v1`, so the browser never sent it back. The path is now a setting.

**First password**: the backend suggests a random password but does not store or log it. The account gets whatever the form sends, and only its hash is stored.

**Login limits**: in 15 minutes, 30 failed logins per address, 10 for one account from one address, and 50 for one account in total. Company and superadmin logins are counted separately.

**Connection details**: the backend calls the notification service with the company's API key. The service only says whether a secret is saved. There is a fixed list of fields per provider, so a new setting in the service never appears by itself.

## Decisions made

**Wrong current password returns 400, not 401.** A 401 would make the web app try to refresh the session and send the request again.

**A per-address limit on each account, with a higher total.** One limit per account would let a stranger lock the owner out with 10 wrong passwords. The total of 50 still stops guessing from many addresses.

**An unknown company returns an empty list, not an error.** The notification service gives the same reply when it does not know the company and when it is not updated yet. A warning is logged so it can be traced. A rejected API key or an unreachable service still returns its own message.

## Bugs found while testing (already there before, not fixed here)

**1. Reactivating a company reactivates all its users.** This includes employees who were deactivated one by one. Found by reading the code. Kept as is for now.

**2. Password reset does not work.** No email provider is connected and the frontend has no reset page. A user who is locked out cannot recover the account alone.

## Notes

- Existing accounts keep their password. Anyone still on the old shared one should change it from the profile.
- Check each company for a role with the code `SUPERADMIN`. It no longer gives platform access, but finding one could mean the gap was used.
- Changing a password is limited to 10 tries in 15 minutes per address, so a whole office doing it at once may be slowed down.
- `JWT_ACCESS_EXPIRES_IN` can go back to `15m` on UAT once refresh is confirmed there.

## Next steps

- After deployment, confirm on UAT that a user stays signed in after the access token expires.
- Connect an email provider and finish password reset.

## Test plan

**Automated checks (on the staged files only, without the division work):**
- [x] Type check: passed
- [x] `check:permissions`: passed

**Login and passwords (script, in-memory test database):**
- [x] 20 checks on login, refresh, logout, password change and access: passed. The old code failed 11 of them
- [x] 13 more checks on the limits and older tokens: passed
- [x] 40 correct logins from one address: all worked
- [x] One address trying many accounts: stopped after 30 failures
- [x] Stranger blocked after 10 failures on one account: the owner could still sign in
- [x] 25 employees created in a row: worked, and login from the same address still worked
- [x] Response time for a known, unknown and deactivated email: 117, 121 and 118 ms
- [ ] UAT, dev or production - not tried, not deployed yet

**Configurations:**
- [x] Notification service unit and integration tests: passed, including that a password is never returned
- [x] Endpoint against a stand-in service: success, error and "company not found" replies handled
- [ ] With a real API key - not tried, needs the updated notification service
