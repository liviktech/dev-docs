# 2026-12-10 - rbac-rights-cleanup (frontend)

## Summary

The Reports sidebar listed only the reports whose own section right the user held, so a heading like Sales or Accounts could show only some of its reports. The Purchase row menu showed Quality Check and Rejected Stock without a right of their own, the Party screen showed disabled Edit, Delete and New Party controls to a user with View only, and the Party view dialog showed Edit Profile to a user without the Edit right. This PR fixes those on the screen side, together with the backend changes in `PR-backend-rbac-rights-cleanup.md`.

Checked with `npx tsc --noEmit` (clean) and the capability tests (see the test plan). Nothing was checked in the running app.

**Showing every report in the sidebar as a locked item is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/reports/report-menu.ts` | Report items can list `alsoSections`. Sales items open for Enquiry, Order Status, Sales Income or Price List. Production items open for Production Plan, Work Order Progress or FIR. Sundry Debtors Outstanding also opens for Accounts. `viewableReportNav` uses this, and a new `canViewSectionOf` says which section's View applies. |
| `src/features/reports/reports-page.tsx` | Opens a report the user can reach through another section of its heading, and uses that section's Export and Download rights for the page buttons. |
| `src/features/auth/permissions.ts` | Removed Purchase Clone. Added Purchase Quality Check and Purchase Rejected Stock. |
| `src/features/inventory/capabilities.ts` | New `purchase.qualityCheck` and `purchase.rejectedStock` flags. The row menu items (`enterQc`, `openRejected`) now need those flags. Removed the `clone` flags. |
| `src/features/inventory/purchase-tab.tsx` | The Quality Check and Rejected Stock menu items follow the new row flags. The Actions column check uses the new flags and no longer uses Clone. |
| `src/routes/party.tsx` | New Party, the Edit and Delete menu items and the Actions column are hidden without their rights, not disabled. The view dialog gets its edit action only for a user who may edit. |
| `tests/inventory-capabilities.test.ts` | Updated the Clone cases, added a case for the Rejected Stock item, and checked that the Quality Check item needs the Purchase right. |
| `src/features/roles/dependencies.ts` | no real change from this task |
| `src/components/layout/app-sidebar.tsx` | no real change (the menu reads `viewableReportNav`, which now returns more items) |

## Why

Users with a right for part of a heading, or with only View on a screen, saw disabled controls or missing reports. The rule in the rest of the app is that a control without its right is hidden, and only a control blocked by the record's state is disabled. The Purchase row menu needed the same row-level rights that Reopen Bill and Approve Bill already have.

## How

**Reports by heading**: each report item lists the other sections that may open it. The sidebar, the default report and the page all read the same list, and the API accepts the same sections.

**Rights for the buttons**: when a report opens through another section, the page passes that section to the Export and Download checks, so the buttons match the right the user holds.

**Row menu items**: Quality Check needs the new Purchase right plus Quality Check View and Enter. Rejected Stock needs the new Purchase right plus Rejected Stock View. Both items open those tabs, so they never lead to a tab the user cannot see.

**Hide, not disable (Party)**: the Party list builds its menu from the rights the user holds, and leaves the Actions column out when there are none. The Active toggle stays visible but disabled without Edit, because it shows each party's status.

## Decisions made

**Locked items in the sidebar were tried and are not part of this PR.** A version that listed every report and greyed out the ones without a right was built, then replaced by the shared-heading rule above. It is not in the code.

**Only Party was changed for hide versus disable.** About 20 other screens use the same disable pattern (for example enquiries, dispatch, company, items, glass thickness, the accounts pages and inventory locations). They were not touched.

## Bugs found while testing (already there before, not fixed here)

**1. Five cases in `tests/inventory-capabilities.test.ts` fail.** They are the purchase edit, delete and payment rule cases and two Purchase Return cases. They do not use the rights changed here. There was no earlier test run to compare with, so this is not confirmed as old.

## Notes

- This branch holds other staged work that is not part of this PR. It is not described here.
- On mobile, the Reports home uses the same menu list, so Sundry Debtors Outstanding shows there for an Accounts user. The report opens, but its Export and Download buttons stay hidden because the mobile screen uses only the section in the URL.

## Next steps

- Decide whether to move the other ~20 screens from disabled to hidden controls.
- Pass the right section to the mobile report screen so Export and Download show there too.

## Test plan

**Automated tests:**
- [x] `tests/inventory-capabilities.test.ts`: 25 pass, 5 fail. The Clone cases, the Rejected Stock case and the Quality Check case pass. The 5 failures are bug 1 above.
- [x] `tests/report-capabilities.test.ts`: 8 pass, 0 fail.
- [x] `npx tsc --noEmit -p tsconfig.app.json`: clean.

**Manual checks (local):**
- [ ] A role with only Accounts rights sees Sundry Debtors Outstanding under Accounts, and a Sales Income only role sees all six Sales reports - not checked in the running app, the backend tests cover the API side.
- [ ] A View only user on Party sees no New Party button, no Actions column and no Edit Profile in the view dialog - not checked in the running app.
- [ ] Purchase row menu with and without the new Quality Check and Rejected Stock rights - not checked in the running app, `tests/inventory-capabilities.test.ts` covers it. Needs the migrations from the backend PR first.
