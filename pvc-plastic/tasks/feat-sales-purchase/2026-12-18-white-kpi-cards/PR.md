# 2026-12-18 - white-kpi-cards

## Summary
The first KPI card on several pages was dark (the "featured" style) while the rest were white. This PR removes that style so every KPI card is white on the Dashboard, Employees, Accounts and Expenses pages. Only the frontend changed, and the type check passes.

**Other uncommitted edits in the working tree (DataTable, inventory pages, WorkOrderTab) are not included on purpose.** They are not part of this change, so they are left for their own PR.

## What changed

### pvc-plastic-frontend
| File | Change |
|---|---|
| `src/components/common/StatCard.tsx` | removed the `featured` prop and all its dark styles, so the card is always white |
| `src/features/dashboard/pages/DashboardPage.tsx` | stopped passing `featured` |
| `src/features/employees/EmployeeDirectoryTab.tsx` | stopped passing `featured` |
| `src/features/employees/AttendanceTab.tsx` | stopped passing `featured` |
| `src/features/employees/PayrollTab.tsx` | stopped passing `featured` |
| `src/features/expenses/pages/ExpenseEntriesPage.tsx` | stopped passing `featured` |
| `src/features/accounts/pages/*.tsx` (Vouchers, Ledgers, LedgerReport, LedgerMapping, TrialBalance, ProfitLoss, BalanceSheet, DayBook, CreditNotes, DebitNotes) | stopped passing `featured` |
| `src/features/employees/EmployeesPage.tsx` | no real change (it has no KPI cards) |

## Why
The first card looked different from the others, which made the row look uneven. The request was to make all KPI cards white.

## How
**Remove the option**: `featured` was the only thing making a card dark, so it was deleted from `StatCard` and from every page that used it. This stops anyone using the dark style by accident later.

## Decisions made
**Removed the prop instead of ignoring it.** Keeping an unused prop would hide the change and leave dead code. Removing it makes the compiler flag any leftover use.

## Notes
- Sales, Purchase, Inventory and Production pages never used `featured`, so they are unchanged.

## Test plan
**Automated tests:**
- [x] `tsc --noEmit`: no errors
- [ ] lint: not run

**Manual checks (local):**
- [ ] Open Dashboard, Employees (all three tabs), Accounts pages and Expenses and confirm all KPI cards are white - not checked in a browser yet
