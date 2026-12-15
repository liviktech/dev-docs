# 2026-12-14 - reports-rbac-customer-rename (frontend)

## Summary

Report rights were given per section, so a role could not be allowed one report and refused another. Every report now has its own View and Download right. Reports also opens on a new card page, Excel and PDF sit in one Download menu, and visible "Party" wording now says "Customer". Not checked in a browser.

**Database names, API fields, routes and permission codes that contain "party" are not renamed on purpose.** Only text people read changed.

## What changed

| File | Change |
|---|---|
| `src/features/reports/capabilities.ts` | Rights are looked up per report (`section:view`), with only View and Download |
| `src/features/reports/reports-home.tsx` (new) | Reports landing page, one card per business area |
| `src/features/reports/reports-page.tsx`, `report-menu.ts`, `src/routes/reports.tsx` | Show only the reports the user can view, with a short description for each |
| `src/features/reports/components/*` | One Download menu (Excel and PDF) in place of two buttons |
| `src/components/layout/app-sidebar.tsx` | Reports is a plain link, the three level sub-menu is gone |
| `src/features/roles/rights-picker.tsx`, `dependencies.ts`, `src/features/auth/permissions.ts` | Per report rights, and Reports opens into category tiles like Master Data |
| `src/features/pwa/reports/*`, `src/routes/m.reports_.$group.$view.tsx` | Mobile reports follow the same rights |
| `src/lib/messages/*`, `src/lib/pdf/*`, screens across `src/features` and `src/routes` | "Party" to "Customer" in visible text, "Supplier" or "Customer / Supplier" where that is what it means |
| `src/features/sales-visits/sales-visits-page.tsx` | Removed an unused `Plus` import that failed the type check |
| `tests/report-capabilities.test.ts`, `tests/roles-dependencies.test.ts` | Updated for per report rights |

## Why

Admins need to control each report on its own. "Customer" is the word users want to see.

## How

**Same RBAC pattern**: each report has a View and a Download right, and Download needs View.

**Purchase / ITC Register**: this report came in from `dev` and now has its own two rights like the others.

## Decisions made

**One Download right.** It covers both Excel and PDF, so the separate Export right is gone.

**Old error text still matched.** The sales visit form accepts both "out of customer" and "out of party", so it works with an older backend.

## Bugs found while testing (already there before, not fixed here)

**1. 13 frontend tests fail.** `dev` alone also has 13 failures, the same ones (dashboard filters, enquiry, final invoice, purchase and PI capabilities).

**2. Lint errors in the changed files.** 515 problems, the same count as `dev` for these files.

## Notes

- Merge the backend PR and run its migrations first. The new right codes come from there.

## Test plan

**Automated tests (116 passing, 13 failing as on `dev`):**
- [x] `tests/report-capabilities.test.ts`: each View shows only its own report
- [x] `tsc -p tsconfig.app.json --noEmit`: passes
- [x] `vite build`: passes
- [ ] Lint: fails, same as `dev`

**Manual checks (local):**
- [ ] Reports page, Download menu, Roles dialog tiles and mobile reports in a browser. Not done
- [ ] Sign in as a role with only one report and confirm the others are hidden. Not done, covered by the tests above
