# 2026-12-29 - validation-errors (frontend)

## Summary

Two screens failed without telling the user what happened. When a user typed a date that is not valid, the date field went blank and showed no message, because the effect that refreshes the text also cleared the error. When a user opened a record that does not exist (a quotation, sales order, purchase order, manufacturing order and so on), the router showed its bare "Something went wrong!" page, with no menu and no way back. This PR keeps the typed date and its error until the text is edited, and adds one shared error and not-found page that keeps the menu and links back to the list.

The type check passes. The browser checks listed below pass against the local test backend. Nothing was tried on UAT.

## What changed

| File | Change |
|---|---|
| `src/components/ui/date-input.tsx` | Remembers when the user left the field with invalid text, and skips the refresh that reset the text and the error until the text is edited or the form value changes |
| `src/components/layout/route-error.tsx` (new) | `RouteError` and `RouteNotFound`. They render inside the normal page layout, so the menu stays, with "Back to the list" and "Go to dashboard" links. A 404 shows "Record not found", a 403 shows "No access", anything else shows "Something went wrong" with the error message |
| `src/router.tsx` | Sets `defaultErrorComponent` and `defaultNotFoundComponent` to the new components |

## Why

Ticket 03 (bugs PRD-18 and GEN-01). The date field is shared, so the fix helps every form with a date. The router had no default error component, so every detail route fell back to the library's plain page.

## How

**Date field**: when the field loses focus with text that is not a date (or is outside the allowed range), the form's current value is stored. While the form value is still that value, the refresh is skipped, so the text and the error stay. Typing again clears the stored value, and so does a different form value from outside (for example a form reset).

**Back link**: the list path is the first two parts of the address, for example `/sales/quotations/<id>` goes back to `/sales/quotations`. An address with fewer parts goes to the dashboard.

## Decisions made

**One shared component in the router, not one per route.** There are many detail routes, and they all load their record in the route loader, so a loader that fails (such as a 404) reaches the router default.

**The page shows the title once.** The page header already shows the title, so the body shows only the message. The first version showed it twice.

**The page for an address that matches no route is unchanged.** That "Page Not Found" screen in `src/routes/__root.tsx` stays as it was.

## Test plan

**Automated tests (all passing, Playwright project `eyegen-e2e-tests`, local test backend and frontend):**
- [x] `tests/ui/date-field-and-error-page.ui.spec.ts` (new), date field: typing `99/99/9999` in Expected Delivery on the New Sales Order form and tabbing away keeps the text, shows the "Use ..." error, still shows it after a moment, and the error clears when the text is edited
- [x] `tests/ui/date-field-and-error-page.ui.spec.ts` (new), missing record: for a quotation, a sales order, a purchase order and a manufacturing order that do not exist, the bare error page is gone, "Record not found" shows, the menu is visible, and "Back to the list" returns to that list
- [x] Type check (`tsc --noEmit -p tsconfig.app.json`): no errors

