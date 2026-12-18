# 2026-12-17 - sales-flow-party-settlement (frontend)

## Summary

Payment and receipt entry worked one order at a time, the sales screens followed the wrong order of steps, and confirming a sales order asked for stock lots. This PR adds one payment form for both sides with tick boxes for pending bills, reworks the sales screens to Quotation, Sales Order, Proforma Invoice, Sales Invoice, adds a work order picker for invoices and delivery orders, and removes the customer credit limit. The frontend builds.

**Advance payments to suppliers are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/components/finance/SettlementForm.tsx` (new) | Shared payment and receipt form: party, pending bills, partial payment, extra paid, refund |
| `src/components/finance/ExtraPaidPanel.tsx` (new) | Shows extra paid money on a PO, SO, bill or invoice |
| `src/services/settlementApi.ts` (new) | Calls for the shared settlement endpoints |
| `src/features/purchase/pages/PurchasePaymentNewPage.tsx`, `src/features/sales/pages/SalesReceiptNewPage.tsx` | Both now use the shared form |
| `src/features/purchase/pages/PurchasePaymentsPage.tsx`, `src/features/sales/pages/SalesReceiptsPage.tsx` | Renamed to Payment Receipts on purchase, bank column and refund tag, both pages look alike |
| `src/features/purchase/pages/PurchaseOrdersPage.tsx`, `src/features/purchase/components/PurchaseOrderModal.tsx` | Record Payment removed, extra paid shown |
| `src/features/purchase/pages/PurchaseBillsPage.tsx`, `src/features/purchase/components/PurchaseBillModal.tsx` | Create GRN is disabled when nothing is left to receive, extra paid shown |
| `src/features/sales/components/PartyApprovalModal.tsx` (new) | Customer approval with advance amount or percentage and bank account |
| `src/features/sales/components/WorkOrderPickerModal.tsx` (new) | Picks completed work orders for an invoice (one) or a delivery order (many) |
| `src/features/sales/components/ConfirmSalesOrderModal.tsx` | Now a simple confirm box |
| `src/features/sales/components/{ProformaModal,SalesOrderModal,SalesQuotationModal}.tsx` | Buttons follow the new flow |
| `src/features/sales/pages/{Quotations,SalesOrders,Proformas,ProformaForm}Page.tsx` | Sales order comes from a quotation, proforma comes from a sales order |
| `src/features/sales/pages/{SalesInvoices,SalesInvoiceForm,SalesInvoiceDetail}Page.tsx` | New invoice from a work order, advance and balance shown, Create Delivery Order button |
| `src/features/sales/pages/{DeliveryOrders,DeliveryOrderForm}Page.tsx` | Delivery order from one or more work orders of one customer |
| `src/features/sales/{api,types}.ts`, `src/features/purchase/types.ts` | Types and calls for the above |
| `src/components/commercial/{PartyDetailPage,PartyFormPage}.tsx`, `src/utils/commercial.ts` | Credit limit removed |
| `src/config/appConfig.ts`, `src/components/shared/DocumentStepper.tsx` | Sales menu order and Payment Receipts label |
| `src/routes/AppRoutes.tsx` | Route cleanup for the new flow |

## Why

Users need to see all pending bills of a party in one place and settle them together. The sales menu and buttons should lead through the real process, so nobody has to guess the next step.

## How

**Oldest first**: typing an amount ticks the oldest bills it reaches. With several bills ticked, the user can choose which one stays partly paid.

**Advance**: typing a percentage fills the amount from the proforma total, and typing an amount fills the percentage.

**Work order picker**: once one work order is ticked for delivery, other customers are greyed out.

## Decisions made

**Only a purchase bill can be paid.** The "Purchase Order" choice in the payment form was removed, so there is no supplier advance before billing.

**Create GRN is greyed out, not hidden.** Hovering shows why, so it does not look like the option went missing.

## Test plan

**Automated tests (build only):**
- [x] `npm run build` (type check and build): passed, with the chunk size warning

**Manual checks (local):**
- [ ] Payment and receipt form: pick a party, tick bills, pay in part, record a refund
- [ ] Customer approval: amount and percentage fill each other, more than the total is blocked
- [ ] New sales invoice and delivery order through the work order picker
- [ ] Purchase Bills: Create GRN is disabled once the PO is fully received
