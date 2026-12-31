# 2026-12-30 - qc-pending-invoice-email-payments (frontend)

**Companion PR**: `pvc-plastic-backend` - `<backend PR link>` (QC pending status, invoice email, paying bills and purchase orders together). Merge the backend first and this right after. If this goes first, the QC pending tab fails to load, "Send Invoice" marks the invoice as sent without emailing it, and payments that include a purchase order are not saved correctly.

## Summary
The Work Order page had no place for orders that are fully made and only waiting for QC, so they sat in In progress. This PR adds a QC pending tab between In progress and Completed. An order moves there only when its full quantity is submitted to QC, so 30 of 50 pipes stays in In progress. It also adds a Send Invoice dialog that emails the PDF, one payment for bills and purchase orders together, an Order Raw Materials button when stock is short, a Customer Approved tab for quotations, and several smaller fixes. Type check passes. The screens were not opened in a browser for this document.

## What changed

### Work orders, shift entry and QC
| File | Change |
|---|---|
| `src/features/production/pages/ProductionPage.tsx` | New QC pending tab with a count, placed right after In progress. The status chart names it too. After creating work orders, the page goes to the Pending tab and loads them. |
| `src/features/production/components/WorkOrderTab.tsx` | The QC pending tab uses the same columns as In progress. |
| `src/features/production/types.ts` | `QC_PENDING` added to the work order status. |
| `src/features/production/components/ApproveWorkOrderModal.tsx` | When raw material is short, the line, remarks and Approve button are hidden and an Order Raw Materials button is shown (only to users who can create purchase orders). The note about the line now says when it becomes free. |
| `src/features/production/pages/ShiftEntryPage.tsx` | Reopen Draft also works on QC pending work orders. Accepted and rejected together cannot be more than what is left to make. Full batches are left out of the dropdowns. The raw material table shows the total expected kg. |
| `src/features/production/components/QcBatchStatus.tsx` (new) | Batch badge that shows approved batches as "Not moved to stock" and finished ones as moved. |
| `src/features/production/components/QcBatchCard.tsx`, `pages/ProductionQcWorkOrderPage.tsx` | Use the new badge. The page opens on a batch still to be moved when none is waiting for QC. |
| `src/features/production/pages/ProductionQcPage.tsx` | The row action on the approved tab reads "Move to Stock". |

### Invoices, quotations, orders and dispatch
| File | Change |
|---|---|
| `src/features/sales/components/SendInvoiceDialog.tsx` (new) | Dialog to email an invoice, with the option to change the address for this send. |
| `src/features/sales/components/invoicePdf.tsx` (new) | Draws the invoice off screen and turns it into a PDF. |
| `src/features/sales/components/invoiceSheet.ts` (new) | GST rows, QR code and file name, moved out of the print preview so both use them. |
| `src/features/sales/components/SalesInvoicePrintPreviewModal.tsx` | Uses the shared file above, no real change. |
| `src/features/sales/pages/SalesInvoiceDetailPage.tsx`, `SalesInvoicesPage.tsx` | "Send Invoice" or "Resend Invoice" replaces "Mark Sent". Create Dispatch opens the form for that invoice. The detail page shows the email history. |
| `src/features/sales/pages/SalesInvoiceFormPage.tsx` | Batch no. is filled from the work order and can still be changed. |
| `src/features/sales/pages/DispatchFormPage.tsx` | Opened from an invoice, it lists and selects only that invoice. |
| `src/features/sales/pages/QuotationsPage.tsx` | New Customer Approved tab. The list moves there after the approval. |
| `src/features/sales/useOpenSalesOrder.ts` (new) | Opens a new sales order in edit mode, or view only for users who cannot edit. |
| `src/features/sales/pages/QuotationsPage.tsx`, `QuotationFormPage.tsx`, `SalesOrdersPage.tsx`, `components/SalesQuotationModal.tsx` | After creating a sales order, that order opens instead of the list. |
| `src/features/sales/pages/SalesOrdersPage.tsx` | Tabs stay in the order they are written. |
| `src/features/sales/api.ts`, `types.ts` | Send with PDF, email log, invoice filter for dispatch, and batch numbers. |

### Payments, purchase and shared
| File | Change |
|---|---|
| `src/components/finance/SettlementForm.tsx`, `PendingPaymentList.tsx` | Bills and purchase orders are ticked in one list and paid together. The separate Advance mode is gone. A typed amount fills the oldest bills first, then the oldest purchase orders. Each row shows what is left. |
| `src/services/settlementApi.ts` | New totals and order ids. The separate advance call is removed. |
| `src/features/purchase/pages/PurchaseOrderPage.tsx` | Opened from a work order (`?workOrderId=`), it fills in the short raw materials with quantity, last paid rate and GST. |
| `src/features/purchase/components/PurchaseQuotationModal.tsx` | One button now uses the primary style. |
| `src/components/shared/SendQuotationDialog.tsx` | The wording can name another document, used for invoices. |
| `src/components/shared/DocumentEmailHistory.tsx` | "Changed email" label removed. |
| `src/components/ui/DatePicker.tsx` | The date no longer wraps onto two lines. |

## Why
When all pipes are made the machine is free, and the team needs to see which orders are only waiting for QC. The other changes remove extra steps: marking an invoice as sent without sending it, finding the same invoice again on the dispatch form, typing short materials into a purchase order, and paying bills and orders separately.

## How
**QC pending**: The backend works out the status and the page only asks for it. Add shift entry and Add downtime are hidden, because they only show for In progress.
**Tab order**: The shared filter bar sorts tabs by its own ranking, which put QC pending in the wrong place. The Work Order page now sets `keepTabOrder`.
**Invoice PDF**: It uses the same layout as the print preview. Unlike the preview, it stops with an error if something cannot load, so a customer never gets an incomplete invoice. The request can take up to 2 minutes.
**Payments**: Rows ticked by hand are filled first. Extra paid money is used on bills only.

## Decisions made
**A work order short of raw material cannot be approved from the dialog.** Before, it was only a warning. The block is only on this screen, the backend does not check it.
**No separate QC pending card at the top.** The four cards are unchanged, so QC pending orders are counted in Total but not in In Progress.
**No partly made orders in the QC pending tab.** They stay in In progress until the full quantity is submitted.

## Notes
- If a QC pending work order has an entry reopened, it goes back to In progress, even if its line is already on another work order. See the backend PR.
- An order also stays in In progress while it has a draft shift entry or an open downtime.

## Test plan
**Automated tests (type check passing):**
- [x] `npx tsc -b --noEmit`: clean
- [ ] `pvc-plastics-e2e-tests`: not run for this update

**Manual checks (not done yet):**
- [ ] Work Order tabs read Pending, In progress, QC pending, Completed, All, with correct counts
- [ ] Submit 30 of 50 pipes: stays in In progress. Submit the rest: moves to QC pending, with no Add shift entry or Add downtime in the menu
- [ ] Approve another work order on the same line while the first is QC pending
- [ ] Reopen a shift entry from a QC pending work order
- [ ] Approve a work order with short raw material: Order Raw Materials opens a purchase order with the short items filled in
- [ ] Shift entry: accepted plus rejected above what is left is refused, and full batches are not listed
- [ ] QC: approved batches show "Not moved to stock"
- [ ] Send and resend an invoice, check the PDF and the email history
- [ ] Create Dispatch from an invoice shows only that invoice
- [ ] Invoice from a work order has its batch numbers filled in
- [ ] Record a customer approval: the quotation moves to Customer Approved. Convert it: the new sales order opens
- [ ] Pay a bill and a purchase order together, and type an amount to see the oldest filled first
