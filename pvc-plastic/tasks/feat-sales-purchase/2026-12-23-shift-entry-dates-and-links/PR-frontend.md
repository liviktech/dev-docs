# 2026-12-23 - shift-entry-dates-and-links (frontend)

## Summary

Once a work order had its Day and Night shifts entered for today, the "Add shift entry" button was disabled, so the balance quantity could not be entered until the next day, and there was no clean way to pick another date. The Work Orders link on the Sales Orders page also just jumped to the Production page, and "Create Sales Invoice" from a sales order listed every customer's finished pieces. The dark theme toasts were also hard to read. This PR fixes all four on the frontend only.

`npx tsc -p tsconfig.app.json --noEmit` passes. None of the screens were opened in a browser yet.

**A backend check for duplicate shifts on the same date is not included on purpose** - see "Next steps" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/production/pages/WorkOrderDetailPage.tsx` | "Add shift entry" is no longer disabled when both shifts are done for today. Removed the now unused `todayIso` import. |
| `src/features/production/pages/ShiftEntryPage.tsx` | On a new entry the date defaults to the next day that still has a free shift. If you pick a date where Day and Night are both already entered, you get an error toast and the date is not changed. If only one shift is free on the picked date, the Shift dropdown switches to it. The entry being edited is not counted as taken. |
| `src/features/sales/pages/SalesOrdersPage.tsx` | Clicking a work order number now opens the work order view modal instead of going to `/production`. |
| `src/features/sales/components/BillablePiecesModal.tsx` | When opened from a sales order row, the list only shows work orders with billable pieces for that sales order, and each piece is billed to that order. Opening it from the Sales Invoices page still lists everything. |
| `src/config/toastConfig.ts` | Success and error toasts get their own dark theme colours (dark background, bright border, icon, title and progress bar, white message and close button). Light theme, warning and info toasts are the same as before. |

## Why

The business needs to enter the leftover quantity of a work order on the next day, and the screen blocked it. The other three were small usability gaps found while checking the same screens.

## How

**Next day entry**: the entry form already had a Date field, so only the disabled button and the default date needed to change. The default date walks forward one day at a time (up to a year) until it finds a date that does not have both shifts.

**Full dates are refused**: a browser date picker cannot grey out single dates, so the check runs when the date changes. A full date shows an error toast and keeps the old value.

**Work order modal**: reuses `ViewWorkOrderModal`, the same one the Sales Invoices page already uses. It loads by work order id, so it should open for both Draft and In Progress work orders.

**Invoice modal**: the billable list is filtered to the clicked sales order, and each work order's sources are cut down to that order so the pieces cannot be billed to a different order by mistake.

**Dark toasts**: the dark theme remaps the Tailwind emerald and rose colours in `theme.css`, so `emerald-50` turns into a see-through green and the message text was nearly invisible. The dark toast styles use fixed hex colours so the remap does not touch them.

## Decisions made

**Date check after picking, not blocking in the picker.** The browser date input cannot disable individual dates, so a full date can still be clicked but is refused straight away with a message.

**Invoice modal is locked to the clicked sales order.** Before, it was only pre-ticked. We did not keep the other work orders visible, because the request was to show the clicked order only. The Sales Invoices page flow is unchanged.

## Bugs found while testing (already there before, not fixed here)

**1. Suspicious numbers on WO260005.** The Day shift shows 1 pc using 2,65,000 kg of raw material and the Night shift shows 115 pcs using 2,62,20,000 kg, with 99.9% wastage on both. Expected kg is recipe kg per metre times good metres, so either the recipe rate or the entered length is far too big. It is data or master data, not this PR. It affects wastage and stock reports for that work order.

## Notes

- The working tree has other uncommitted frontend changes from earlier work (for example the stock check on used kg in `ShiftEntryPage.tsx`, `fullHeight` on loaders, and many other files). This document only covers the five files listed above.
- The backend was only read, not changed. It has no date or duplicate shift check on save that I found. I did not read the database schema.

## Next steps

- Add a backend rule so the same work order cannot get two entries for the same date and shift, even from a direct API call.
- Check the PE100 PN10 SDR17 DN110 recipe kg per metre in master data (a 110 mm SDR17 pipe is roughly 5 kg per metre).
- Show a clearer message in the invoice modal when a sales order has no QC passed pieces in stock.

## Test plan

**Automated tests (no new tests added):**
- [x] `npx tsc -p tsconfig.app.json --noEmit`: passes with no errors

**Manual checks (local):**
- [ ] Open WO260005, click "Add shift entry" with Day and Night already done today - not run in a browser yet, covered only by the type check
- [ ] New entry date opens on 24 Dec 2026 - not run yet
- [ ] Pick 23 Dec 2026 in the date field, expect the error toast and the date unchanged - not run yet
- [ ] Click WO260006 and WO260004 on the Sales Orders page, expect the work order modal - not run yet
- [ ] Click "Create Sales Invoice" on SO260007, expect only that order's work orders - not run yet
- [ ] Switch to the dark theme and trigger a success and an error toast, check the message and the X are readable - not run yet
