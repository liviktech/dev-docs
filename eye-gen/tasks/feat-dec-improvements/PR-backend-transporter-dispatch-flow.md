# 2026-12-17 - transporter-dispatch-flow (backend)

## Summary

The backend still called the shipping company a "courier" everywhere, dispatch only stored a date for when goods left, and a transporter bill was a free list of typed AWB numbers with no link to the real dispatches. This PR renames courier to transporter across the database, API and code, stores the time goods left, and makes a transporter bill a list of dispatches (with remarks and a bill copy attachment, and an update endpoint).

`npx tsc --noEmit` passes and all three migrations ran on the local database after a backup. The new bill endpoints were **not called end to end** (no API run, no browser), only the SQL was checked, see the test plan.

**The supplier "COURIER" shipping mode, the Courier-Bold PDF font and the text of old migrations are not renamed on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### Database

| File | Change |
|---|---|
| `src/database/migrations/118_courier_to_transporter.sql` (new) | Renames `sales.courier` to `sales.transporter` (`courier_name`, `courier_code` become `transporter_name`, `transporter_code`), `courier_bill` and `courier_bill_line` to `transporter_bill` and `transporter_bill_line`, `courier_id` to `transporter_id` on packing list, dispatch and bill, `courier_name_snapshot` to `transporter_name_snapshot`, and the two unique indexes. Each step is skipped if already done. |
| `src/database/migrations/119_dispatch_time.sql` (new) | Adds `dispatch_time` (time) to `sales.dispatch`. |
| `src/database/migrations/120_transporter_bill_dispatch_lines.sql` (new) | Bill lines get `dispatch_id` (a dispatch can be on one bill only). Bills get `remarks`. New `sales.transporter_bill_attachment` table with tenant row security, same shape as the other attachment tables. |
| `src/database/seeds/admin/002_permissions.sql` | Description text of the packing masters right now says transporters. The permission code is unchanged. |

### Transporter bill

| File | Change |
|---|---|
| `src/modules/sales/transporter-bill/transporter-bill.ts` (renamed and rewritten, was `courier-bill/courier-bill.ts`) | Create takes dispatch lines (dispatch id, billed kg, billed amount) and copies the AWB from the dispatch. New `GET /dispatches` (billable dispatches of a transporter), new `PUT /:id` (edit header and lines), attachment routes through the shared helper. Detail now returns dispatch, invoice, customer, vehicle and shipped weight per line. |
| `src/modules/sales/sales.routes.ts` | Routes are now `/transporters` and `/transporter-bills`. |

### Dispatch

| File | Change |
|---|---|
| `src/modules/sales/dispatch/dispatch.ts` | Status call accepts an optional `time` (HH:MM) for DISPATCHED and stores it, using the current time if none is sent. List and detail return `dispatchTime`, `transporterBillId` and `transporterBillNumber`. Column and field names renamed. |

### Rename only

| File | Change |
|---|---|
| `src/modules/sales/packing-master/packing-master.ts` | Master list renamed from couriers to transporters (table, columns, router, label). |
| `src/modules/sales/packing-list/packing-list.repository.ts`, `.schema.ts`, `.service.ts`, `.types.ts` | `courier` fields, snapshot columns and schema keys renamed. |
| `src/modules/sales/packing-list/packing-list.print.ts`, `src/modules/sales/delivery-order/delivery-box-labels.pdf.ts` | Only the column name read from the row changed. The label font name is unchanged. |
| `src/modules/reports/dispatch/transporter-reconciliation/*` (renamed from `courier-reconciliation`, 6 files) | Folder, files, types, route and queries renamed. The reconciliation still reads bill lines by AWB. |
| `src/modules/reports/reports.routes.ts` | Report path is now `/dispatch/transporter-reconciliation`. |
| `src/modules/reports/dispatch/dispatch-register/*`, `freight-recovery/*`, `pending-pod/*` | Column and field names renamed. |

## Why

The business calls them transporters, and a bill from a transporter has to be checked against real shipments. A bill that stores only a typed AWB cannot show which dispatch, invoice or vehicle it is for. The easy part was the rename (mostly mechanical, the compiler finds the misses). The real work was the migration, which has to keep existing rows and row level security working, and the bill rewrite.

## How

**Rename migration**: uses table and column renames, so data, foreign keys and row security policies follow automatically. Old migration files are left alone, because a fresh database runs them in order and 118 then renames what they create.

**Dispatch time**: kept as a separate time column next to the existing date column, so the reports that read the dispatch date are not affected.

**Bill lines from dispatches**: the server checks that every chosen dispatch belongs to the bill's transporter, has been dispatched, has an AWB and is not on another bill. The AWB on the line is copied from the dispatch, so the reconciliation report keeps working. A unique index stops a dispatch being billed twice, even in a race.

**Billable list while editing**: the list endpoint takes the bill id, so dispatches already on that bill stay in the list.

## Decisions made

**Full rename including the database.** The user asked for frontend and backend to be fully updated, so the tables and columns were renamed with a migration and not only the API wording.

**Left as "COURIER".** The supplier shipping mode value `COURIER` (with SEA and AIR) is a mode of transport, not the company, so it stays. The Courier-Bold font is a PDF font name.

**Legacy bill lines keep no dispatch.** Lines entered before migration 120 have no `dispatch_id` and are not back-filled by AWB, because matching could pick the wrong dispatch. Saving such a bill through the new update replaces its lines.

**Dispatch time is not checked against now on the server.** The screen blocks a future time, and the server stores what it gets.

## Bugs found while testing (already there before, not fixed here)

**1. Dispatch date is not checked against the invoice date.** The status call only rejects a delivery date earlier than the dispatch date. A dispatch date before the invoice date is accepted by the API. The screen now blocks it, but other callers are not blocked.

## Notes

- Before the migrations were run on the local database a dump was taken at `D:\Projects\EyeGen-Tool\db-backups\eyegen_tool-before-transporter-rename.dump`.
- The permission seed was re-run (`npm run root:seed`) so the new description text is in the database.
- The working tree also holds the unit conversion work (`117_uom_conversion.sql` and the `master-config/uom` and `item-conversion` files). It is staged and belongs to another task. It is **not part of this PR**.
- The API paths changed (`/couriers`, `/courier-bills` and the reconciliation report path), so the frontend PR must be deployed with this one.

## Next steps

- Enforce the pick quantity limits on the server as well.
- Reject a dispatch date earlier than the invoice date on the server.
- Decide whether old typed-in bill lines should be linked to dispatches by AWB.

## Test plan

**Automated tests (no automated tests were added or run):**
- [x] `npx tsc --noEmit`: passes
- [x] `npm run migrate`: 118, 119 and 120 applied cleanly on the local database

**Manual checks (local):**
- [x] After 118 and 119: `sales.transporter` exists, `sales.courier` does not, no column with "courier" in its name is left in the `sales` schema, `dispatch_time` exists
- [x] After the migrations: the dispatch join to transporters, the packing list snapshot column and the bill to bill line join all run and return rows (4 dispatches, 2 transporters, 6 packing lists with a snapshot)
- [x] After 120: the attachment table and the `dispatch_id` column exist, and the billable dispatches query runs without error
- [ ] Bill create, update, delete and attachment calls, and the new dispatch status call with a time - not called end to end, only the SQL was checked
- [ ] Transporter reconciliation report after the rename - not opened, covered only by the compiler
