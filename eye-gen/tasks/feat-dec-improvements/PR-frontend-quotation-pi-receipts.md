# 2026-12-19 - quotation-pi-receipts (frontend)

**Companion PR**: `eyegen-tool-backend` - `<backend PR link>` (supplier balance, customer list balances, order changes from Edit PI, customer credit on receipts, UPI QR in PDFs). Merge and deploy the backend first. If the frontend goes out first, supplier and customer list balances will not show, and saving order changes or extra receipt money will not work.

## Summary
This fixes a batch of day to day gaps on menus, supplier and customer addresses, supplier approval, quotations, proforma invoices (PI), receipts, material indents, the customer list and some status wording. It also adds Due and Credit balances and tags where users pick a customer or supplier on quotations. Edit PI and transporter bill Edit never actually opened before, and receipts could not take more money than was due. No screen in this PR was checked live in the running app (it needs a sign-in), so it rests on build, lint and code reading.

**TCS on sales orders and purchase documents is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/components/layout/nav-items.ts` | New icons for the Sales, Purchase, Production and Inventory menu groups |
| `src/components/layout/admin-sidebar.tsx` | Parent menu items now show their icon, child items are indented under them |
| `src/features/party/party-shipping-tab.tsx` | Add Address stays on with "Same as Billing Address" ticked. Only the billing copy card is locked |
| `src/features/party/party-ui.tsx` | Default radio can be hidden |
| `src/features/party/party-form-page.tsx` | Removed the "Click Edit to make changes" toast and the pulsing Edit button |
| `src/features/purchase/suppliers/supplier-approval-panel.tsx`, `supplier-documents-panel.tsx`, `supplier-evaluation-panel.tsx`, `supplier-form-page.tsx` | Approve, Block, Upload, Renew, Remove and Evaluate open their dialogs on the View page too |
| `src/features/purchase/suppliers/view-only-lock.tsx` | Small change to match the above |
| `src/features/party/party-standing.tsx` (new), `use-party-standing.ts` (new) | Due or Credit amount and tag chips for a customer or supplier |
| `src/features/purchase/suppliers/api.ts`, `queries.ts` | Read the new supplier balance |
| `src/features/sales/quotations/quotation-customer-block.tsx`, `quotation-info-cards.tsx` | Sales quotation shows balance and tags. The view summary follows the same row order as the form, and Round Off is gone from the Additional Charges panel |
| `src/features/sales/quotations/quotation-detail-page.tsx`, `quotation-lines-card.tsx` | Download PDF moved to the page header |
| `src/features/purchase/rfqs/components/quotation-entry-page.tsx`, `supplier-selected-row.tsx` | Purchase quotation shows balance and tags, and uses the same summary order |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx`, `purchase-order-detail-page.tsx`, `src/features/purchase/purchase-bills/purchase-bill-form-page.tsx` | Same summary order as sales. GST rows now include the GST on charges, grand totals are unchanged |
| `src/features/sales/proforma-invoices/proforma-invoice-form-page.tsx` | Edit PI can change the order's addresses, expected delivery, shipping details and line quantity and price |
| `src/features/sales/proforma-invoices/use-order-edit.ts` (new), `order-edit-fields.tsx` (new) | State and inputs for those changes |
| `src/features/sales/proforma-invoices/api.ts`, `queries.ts`, `types.ts` | Send the order changes and read why an order is locked |
| `src/features/sales/sales-orders/sales-order-view-details.tsx`, `sales-order-lines-view.tsx` | Optional editable fields, used only by Edit PI. Read only views look the same |
| `src/routes/sales/proforma-invoices_.$proformaId_.edit.tsx` (renamed), `transporter-bills_.$billId_.edit.tsx` (renamed) | The edit pages were nested inside the view pages, so they never showed |
| `src/features/sales/receipts/receipt-new-page.tsx`, `types.ts` | The amount can be more than what is due. The extra is saved as customer credit |
| `src/features/purchase/material-indents/components/view-material-indent-page.tsx` | Review & Approve button in the header of a pending indent |
| `src/features/sales/status.ts`, `src/features/purchase/purchase-bills/purchase-bills-page.tsx`, `src/features/reports/returns-register-columns.tsx`, `returns-register-page.tsx`, `unadjusted-advances-columns.tsx` | Status wording changed from "Partly" to "Partially" (Received, Passed, Fulfilled). Codes are unchanged |
| `src/features/sales/customers/customers-tab.tsx`, `customer-balances.ts` (new), `export-columns.ts`, `types.ts` | Customer list and export have Due Amount and Credit Amount columns |
| `src/routeTree.gen.ts` | Generated, no need to review |

## Why
These came from a list of user reported problems and requests on the screens above.

## How
**Summary order**: Sales and purchase summaries read Item Total, Discount, Sub Total, GST, Additional Charges, TCS (sales only), Round Off, Grand Total.

**Edit PI**: A PI has no lines of its own, so changes are saved on the confirmed sales order behind it. The fields turn read only, with the reason shown, once money is received, picking or delivery starts, or the order is invoiced. Editing also needs the sales order edit right.

**Receipt credit**: The amount still defaults to what is due. Anything above is allowed only once every unpaid invoice in that currency is fully applied (or above the advance on a proforma), and is sent as a separate credit receipt.

## Decisions made
**TCS stays on sales quotations and invoices only.** Adding it to sales orders or purchase documents needs new database columns, so it was left out.

**The balance is the ledger balance.** Confirmed orders that are not billed yet are not counted.

**The supplier View page actions work without Edit.** All three sections were opened up, not only the approval buttons.

**Edit PI changes the sales order, not a PI copy.** A copy on the PI would let the invoice differ from the PI.

**No add or remove line on Edit PI.** Only quantity and price were asked for.

**Purchase bills have no Discount row.** Bills have no discount field.

## Bugs found while testing (already there before, not fixed here)
**1. Lint error in the purchase bill form.** `purchase-bill-form-page.tsx` line 415 calls setState inside an effect. This PR does not touch that code.

**2. Receipts on one voucher are not saved together.** Each invoice gets its own request, so a failure halfway leaves the earlier receipts saved. This affects anyone applying one payment to several invoices.

**3. The customer ledger leaves out credit and debit notes.** The customer balance shown on quotations comes from that ledger, so it leaves them out too.

## Notes
- Restart the backend before testing, the new fields and balances depend on it.
- The Due Amount and Credit Amount columns on the customer list cannot be sorted.
- A customer with nothing due and no order selected cannot record a pure credit yet.

## Test plan
**Automated tests (none exist for these files):**
- [x] `npm run build`: passes
- [ ] `eslint` on the changed files: 1 error and 2 warnings, the error is the old one listed above

**Manual checks (local):**
- [ ] Sidebar icons and alignment - not checked on screen
- [ ] Supplier and customer address tab with "Same as Billing Address" on and off - not checked on screen
- [ ] Approve, Upload and Evaluate from the supplier View page - not checked on screen
- [ ] Balance, tags and summaries on quotations, purchase orders and bills - not checked on screen
- [ ] Edit PI: change address, date, quantity and price, save and reload - not checked on screen
- [ ] Transporter bill Edit opens - not checked on screen
- [ ] Receipt with more than the due amount, then an invoice for the same customer that uses the credit - not checked on screen
- [ ] Review & Approve button on a pending indent - not checked on screen
- [ ] Due Amount and Credit Amount columns and their export - not checked on screen
- [ ] "Partially" wording on proforma invoices, purchase bills and the two reports - not checked on screen
