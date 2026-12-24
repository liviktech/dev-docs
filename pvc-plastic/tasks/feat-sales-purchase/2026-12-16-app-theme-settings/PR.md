# 2026-12-16 - app-theme-settings, proforma work orders and wording

## Summary
The app only had one fixed look and no way to switch themes. This PR adds an App Theme page under Settings where any user can pick Light or Dark, and the whole app follows it. The colours are taken from makoro.co (deep green light theme, Monokai style dark theme). Settings is also split so each item (Company Profile, Number Formats, Payroll Settings, App Theme) is its own page instead of tabs on one page, and the Administration sidebar now keeps only one nested section open at a time. The same PR also carries three smaller changes:
- **Automatic work orders.** When admin approves a proforma invoice, a work order is now created in Draft status in Production. The Work Order page lists them and no longer has the Extruder / Pipe tabs.
- **"Party approval" renamed to "Customer approval"** on every proforma invoice screen and message.
- **Wider search box** on the Work Order page so its placeholder shows in full.

The theme work is frontend only. The work order change touches the backend and adds a database migration. Not yet checked in a browser, only typecheck and a production build were run. The work order migration has not been run and the approval flow has not been tried end to end.

**The theme feature has no backend part on purpose** - the theme choice is saved in the browser (localStorage) per device, so no API or database is needed. This was a choice, not a miss.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/theme.css` | Light tokens switched to the makoro palette. New `.dark` block that remaps the design tokens plus the slate and status colour scales. New `.theme-light` class that keeps documents white in both themes |
| `src/context/themeContextDef.ts` (new) | Theme type, storage key, browser chrome colours and the context object |
| `src/context/ThemeContext.tsx` (new) | `ThemeProvider`. Reads and saves the choice, toggles the `dark` class on the html element, updates the theme-color meta tag, syncs across browser tabs |
| `src/hooks/useTheme.ts` (new) | `useTheme()` hook |
| `src/features/settings/AppThemeTab.tsx` (new) | The Light / Dark picker with a small preview card for each |
| `src/features/settings/SettingsPage.tsx` | Replaced the tabbed page with four dedicated pages: Company Profile, Number Formats, Payroll Settings, App Theme |
| `src/features/settings/index.ts` | Exports the four new pages |
| `src/routes/AppRoutes.tsx` | One route per settings page with its own permission check. App Theme only needs a signed in user. Unknown `/settings/...` paths go to Company Profile |
| `src/config/appConfig.ts` | New App Theme entry in the sidebar Settings section and in the page list |
| `src/components/layout/Sidebar.tsx` | Nested sections now behave like an accordion, opening one closes the other in the same group |
| `src/App.tsx` | Wraps the app in `ThemeProvider` |
| `index.html` | Small inline script that applies the saved theme before first paint, so dark mode does not flash light. Default theme-color updated |
| `src/components/commercial/DocumentPrintModal.tsx` | Added `theme-light` so the printed document stays white |
| `src/components/commercial/QuotationPrintModal.tsx` | Same as above |
| `src/components/commercial/ProformaPrintModal.tsx` | Same as above |
| `src/components/commercial/DocumentPreviewModal.tsx` | Same as above, for the sheet preview and PDF capture |
| `src/features/pwa/pwa-runtime.tsx` | Added `theme-light` to the offline bar so it keeps its dark look in both themes |
| `src/features/accounts/pages/*.tsx` (9 files) | Removed old unused `dark:` classes (see Decisions). No visual change in light mode |
| `src/features/expenses/components/*.tsx` and `src/features/expenses/pages/ExpenseEntriesPage.tsx` (9 files) | Same cleanup of unused `dark:` classes |

### pvc-plastic-backend
| File | Change |
|---|---|
| `src/database/migrations/021_production_work_order.sql` (new) | Adds `production.work_order` and `production.work_order_line`, one work order per proforma invoice. Adds the `WORK_ORDER` number sequence (`WO{YY}{SEQ}`) |
| `src/modules/production/work-order.service.ts` (new) | `createDraftWorkOrderForProforma` builds the draft work order from the proforma lines. `listWorkOrders` gives a paged, searchable list |
| `src/modules/sales/proforma/proforma.service.ts` | `approveByAdmin` now creates the draft work order in the same transaction. Error messages say "customer" instead of "party" |
| `src/modules/production/production.routes.ts` | New `GET /production/work-orders` |
| `src/modules/sales/proforma/proforma.routes.ts` | Success message and comment reworded to "Customer approval" |
| `src/shared/constants/feature-registry.ts`, `src/shared/constants/permissions.ts` | Labels and descriptions reworded to "customer approval". Permission codes are unchanged |

### pvc-plastic-frontend (work order and wording)
| File | Change |
|---|---|
| `src/features/production/pages/ProductionPage.tsx` | Now shows only work orders. Tabs and the "New entry" button are removed |
| `src/features/production/components/WorkOrderTab.tsx` (new) | Work order table: number, proforma, customer, items, total quantity, due date, status, created |
| `src/features/production/api.ts`, `src/features/production/types.ts` | `listWorkOrders` call and `WorkOrder` type |
| `src/components/shared/FilterBar.tsx` | New optional `searchWidthClassName`. Default width is unchanged for all other pages |
| `src/components/commercial/StatusBadge.tsx` | "Pending Party Approval" is now "Pending Customer Approval" |
| `src/features/sales/pages/ProformasPage.tsx`, `ProformaFormPage.tsx`, `QuotationsPage.tsx`, `src/features/sales/components/ProformaModal.tsx` | "Party approval" wording changed to "Customer approval" (action, dialog, tab, toast, detail modal, form subtitle) |

## Why
Users asked for an App Theme module under Settings to switch between light and dark, with the colours following makoro.co across every module of the PVC app. Only the colours should follow the site, not the layout.

Production wanted a work order to appear on its own once a proforma invoice is fully approved, instead of being raised by hand. The Work Order page only ever held extruder and pipe entries, so it is now a plain work order list. The business calls the buyer a customer, so "party approval" is now "customer approval" on the proforma screens.

## How
**One central theme file**: All colours live in `src/theme.css`. The `.dark` block remaps the design tokens and also Tailwind's slate and status colour variables, so existing classes like `bg-slate-50` or `text-emerald-700` change automatically. No module needed restyling, and a future palette change only means editing this file.

**Saved per device**: The choice is stored in localStorage and applied by adding or removing the `dark` class on the html element. The inline script in `index.html` applies it before React loads.

**Documents stay white**: Anything printed or turned into a PDF is wrapped in `theme-light`, which resets the colours to the normal light values even when the app is dark.

**Dedicated settings pages**: Each settings item is its own route and page with a header, and no tab bar. The sidebar section toggle only keeps one section open per group.

**Work order creation**: Admin approval already sets the proforma to Confirmed. The same transaction now also inserts a Draft work order, so approval and work order succeed or fail together. The work order copies the customer and uses the expected delivery date as the due date. Its lines are the proforma's finished-good lines, with free quantity added to the ordered quantity. Items of other types are skipped, and if nothing is left, no work order is made. A proforma can only ever get one.

## Decisions made
**Removed the old `dark:` classes.** About 18 accounts and expenses files had `dark:` classes that never ran because nothing ever turned dark mode on. They assumed a different palette and would have clashed with the new one, so they were removed instead of kept. This is a one time cleanup, those files do not change when the theme changes.

**Two themes only, no "system" option.** The request was light or dark, so a follow system choice was left out to keep it simple.

**Remapped the palette instead of editing every component.** About 200 files use hard coded slate and status colours. Remapping the variables in one place was safer and smaller than touching all of them.

**Only nested sidebar sections close each other.** Top level groups (Sales, Purchase and so on) can still stay open together, since the request was about the nested level in Administration.

**Work orders reuse the extruder / pipe view permission.** No new permission was added. A separate `PRODUCTION.WORKORDER.*` set would also need feature-registry and role-seed changes.

**Wording only for customer approval.** Internal names such as `PENDING_PARTY`, `approve-party` and `SALES.PROFORMA.APPROVE_PARTY` are unchanged, since renaming them would break roles and saved data.

**Search width is opt-in.** The shared search box keeps its old width everywhere else.

## Bugs found while testing (already there before, not fixed here)
**1. Hard coded colours in Super Admin.** `SuperAdminTenantFeaturesPage.tsx` uses fixed colours like `#F8F9FB` and `#181C24`, so it will not follow the dark theme fully. Only super admins see this page.

**2. Some accent colours are not remapped.** A few purple, indigo and violet shades are only partly covered in dark mode and may look slightly off on a couple of screens.

## Notes
- Light colours come from makoro.co: background `#f8f7f4`, text `#080b0a`, brand `#084133`, accent `#90b0a8`. Dark colours: background `#1e1f1c`, cards `#272822`, text `#f8f8f2`, brand `#fd971f`.
- The folder is not a git repository, so there is no diff to compare against and the file list above comes from the edits made in this task.
- The old tabbed `/settings/:tab` page is gone. Old links to `/settings/company-profile`, `/settings/number-formats` and `/settings/payroll-settings` still work.
- Proformas confirmed before this change get no work order. There is no backfill.
- Work orders only have the Draft state so far. There is no release, edit or cancel step.
- The Extruder Production and Pipe Production screens are no longer reachable from any page. Their code and API are untouched, and Production QC still works.
- The permission description in the database may keep the old "party" wording until it is refreshed. It only shows on the role permission screen.

## Next steps
- Walk through each module in dark mode and fix any leftover hard coded colours.
- Fix the Super Admin page colours so it follows the theme.
- Optional: add a "Follow system" choice.
- Decide where Extruder and Pipe Production should live now that they are off the Work Order page.
- Add release, edit and cancel steps for work orders, and a backfill for older confirmed proformas if needed.
- Decide whether work orders need their own permission.

## Test plan
**Automated tests (no test suite in this repo):**
- [x] `npx tsc -b --noEmit`: passes with no errors
- [x] `npm run build`: builds successfully, and the built CSS contains the `.dark` and `.theme-light` rules
- [x] `npx oxlint`: only warnings that were already there, none from the new files
- [x] `npx tsc --noEmit` in the frontend and in the backend: both pass after the work order and wording changes

**Manual checks (local):**
- [ ] Open Settings > App Theme, switch to Dark and back to Light, confirm every module changes - not run yet, needs a browser
- [ ] Reload in dark mode and confirm there is no light flash - not run yet
- [ ] Click each Settings item in the sidebar and confirm only that page shows - not run yet
- [ ] In Administration, open Master Data, then System, then Settings and confirm only one stays open - not run yet
- [ ] Open the quotation, proforma and document print previews in dark mode and confirm the paper stays white - not run yet
- [ ] Log in as a user without payroll or role permissions and confirm only App Theme is reachable under Settings - not run yet
- [ ] Run migration 021 - not run yet
- [ ] Customer-approve then admin-approve a proforma with finished-good lines and confirm a Draft work order appears on the Work Order page - not run yet
- [ ] Approve a proforma that has only non-finished-good lines and confirm no work order is made and approval still works - not run yet
- [ ] Confirm the Work Order page shows no tabs and the search placeholder is fully visible - not run yet
- [ ] Check the proforma list, detail modal, form and decline prompt for any remaining "Party" wording - not run yet
