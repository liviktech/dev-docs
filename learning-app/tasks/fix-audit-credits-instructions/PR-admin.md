# 2026-12-10 - audit-export-and-labels (admin)

## Summary

The Export CSV button on the audit screen opened the file address in a new tab without the admin's login, so it failed. It also had no way to filter the new credit and practice events, and showed raw action names for them. This PR makes the export download with the admin's login, adds the filters and readable names, and shows failed logins that have no user. It is covered by the page tests, the screens were not tried in a browser.

## What changed

| File | Change |
|---|---|
| `src/lib/api/client.ts` | Splits the call into `sendRaw`, `send` and a retry helper, and adds `apiFileText` to fetch a text file with the access token. `apiRequest` behaves as before. |
| `src/lib/download-text-file.ts` (new) | Starts a CSV download in the browser. |
| `src/features/content/lib/bulk-file.ts` | Removes its own copy of the download code, now in the shared file. |
| `src/features/content/pages/import-page.tsx` | Imports the download helper from its new place. No other change. |
| `src/features/audit/api/audit.api.ts` | Adds `fetchAuditCsv`. |
| `src/features/audit/pages/audit-page.tsx` | Export downloads with the login, shows a loading state and an error message, adds Credit and Practice filters and badge colours. |
| `src/features/audit/lib/audit-formatters.ts` | Names for the new actions, and "Not signed in" for events with no user. |
| `src/features/audit/pages/audit-page.test.tsx` | New test for the export. |

## Why

An export button that fails is not useful, and the new backend events need to be visible and filterable on the same screen.

## How

**Export**: the button asks the backend for the CSV with the access token, refreshes the token once if it expired, and saves the text as `audit-logs-<date>.csv`. If it fails, an error message is shown and the button stops loading.

**Shared client**: the token refresh logic moved into one helper used by both normal calls and file calls, so the file call does not repeat it.

**Labels**: the new actions are shown with names such as "Create Credit Rule" instead of the raw key. An event with the role `anonymous` shows "Not signed in".

## Notes

- The export is limited to the newest 5000 events by the backend.
- Needs the backend PR to be deployed first.

## Test plan

**Automated tests (150 passing):**
- [x] `src/features/audit/pages/audit-page.test.tsx`: exports the events with the access token (checks the token is sent and a download starts)
- [x] `npm test`: 150 tests pass
- [x] `tsc -b`: passes
- [x] Lint (`oxlint`): warnings only, none in the changed files
- [ ] Build and `prettier --check` - not run

**Manual checks (local):**
- [ ] Opening the audit screen and downloading the CSV in a browser - not done, the page test covers the click and the download
