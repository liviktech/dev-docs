# 2026-11-30 - qc-purchase-ui-fixes (frontend)

## Summary

This PR updates the Quality Check, Purchase, Purchase Order, Purchase Return, and Enquiry screens to align modal layouts, typography, table column widths, photo previews, and confirmation flows with the rest of the application. No backend API contracts were broken, and all changes were verified in the browser.

## What changed

| File | Change |
|---|---|
| `src/components/ui/confirm-action-modal.tsx` | Added an optional `pendingMessage` prop that renders an inline status banner with a `Loader` while `isPending` is true. |
| `src/components/ui/detail-cards-dialog.tsx` | Added `colSpan?: 2 | 3` to `DetailFieldItem` so fields can span 2 columns in the 3-column grid. |
| `src/components/ui/photo-preview-modal.tsx` | Replaced the custom circular close button with the reusable `CloseIconButton` component. |
| `src/features/inventory/purchase-tab.tsx` | Added `ConfirmActionModal` confirmations with informative `pendingMessage` loaders for both **Approve Bill** and **Reopen Bill** actions. |
| `src/features/inventory/components/purchase-dialog.tsx` | Moved **Invoice / Bill / Receipt** after **Supplier Description** (below **Invoice Date**), widened **HSN** (`min-w-[120px]`) and **Rate** (`min-w-[176px] w-44`), reordered Additional Charges to **S.no -> Charge -> Remarks -> Amount (₹) -> Actions** with a total footer row, moved the percentage tax amount inline beside the Tax Profile select, and narrowed the **Tax** column back to `min-w-[140px]` once rows are confirmed. |
| `src/features/inventory/components/purchase-view-dialog.tsx` | Removed **QA Done By**, **QA Remarks**, and the unused `QA_DONE_BY_LABEL` map. |
| `src/features/inventory/components/purchase-reference-cards.tsx` | Updated the **Remark** cell in `PurchaseChargesBreakdown` to `font-semibold text-slate-800` to match the rest of the modal. |
| `src/features/inventory/purchase-return-tab.tsx` | Moved the **All** filter tab to the end (`Pending Approval`, `Approved`, `Cancelled`, `All`). |
| `src/features/inventory/components/purchase-return-view-dialog.tsx` | Removed `sm:col-span-2` from **Reason** so **Remarks** sits directly below **Kept At**. |
| `src/features/inventory/qc/quality-check-tab.tsx` | Renamed **Purchase No** to **Purchase Number**, made purchase numbers clickable to open `PurchaseViewDialog`, replaced `ThumbsUp` with `CheckCircle2`, and removed `canRemovePhotos` from `QcViewDialog`. |
| `src/features/inventory/qc/queries.ts` | Added `useQcAttachmentUrls` hook to fetch authenticated QC attachments into same-origin `blob:` URLs with cleanup on unmount. |
| `src/features/inventory/qc/qc-form-dialog.tsx` | Redesigned the modal into framed section cards (`Quality Check Details`, `Products`, `Remarks & Photos`), added inline tick/edit row confirmation (`ConfirmActionButton` / `EditActionButton` / `FormCloseButton`), disabled number spinners on `Received` / `Rejected` inputs, updated photo upload to the dashed **Upload photos** button with previews, added uploaded photo viewing (`PhotoPreviewModal`) and staged deletion (only deleted on **Save**), and hid the form modal while previewing photos. |
| `src/features/inventory/qc/qc-view-dialog.tsx` | Redesigned to match `PurchaseViewDialog` / `PurchaseReturnViewDialog` (`CARD`, `FRAMED_TABLE`, `GeneralField`, `StatusLabel`, and `Status History`), showed only `purchaseNo` in **Purchase Number**, replaced `ThumbsUp` with `CheckCircle2`, updated **Edit** button styling, removed the footer **Close** button and photo delete action, and wired clickable photo thumbnails to `PhotoPreviewModal` (hiding the view modal while previewing). |
| `src/features/procurement/procurement-tabs.tsx` | Renamed the **Order Status** kebab menu item on Purchase Orders to **Update Order Status**. |
| `src/features/enquiries/enquiry-view-modal.tsx` | Moved **Remarks** into **General Details** right after **Visit ID** with `colSpan: 2` (below **Sales Rep** and **Source**) and removed the separate **Remarks** section. |

## Why

Several inventory, procurement, and enquiry screens had inconsistent layouts, typography, or missing safeguards compared to the rest of the application: Approve/Reopen Bill ran immediately without confirmation, QC modals used a different card/table style and lacked photo gallery/staged deletion support, cross-origin `<img>` requests failed for QC photos, and field placements in New Purchase, Purchase Return Details, and Enquiry Details needed alignment.

## How

**Staged photo deletion and blob preview in Quality Check**: `useQcAttachmentUrls` fetches each QC attachment with `credentials: 'include'` and creates `blob:` URLs (revoked on cleanup) so thumbnails, `PhotoPreviewModal`, and downloads work across origins. In `QcFormDialog`, clicking remove on an existing photo adds its ID to `removedAttachmentIds` and hides it locally; `removePhoto.mutateAsync` only runs when the user clicks **Save**, so **Cancel** or **Close** leaves server attachments untouched.

**Modal switching for Photo Preview**: Both `QcViewDialog` and `QcFormDialog` keep their dialog `open` / `isOpen` bound to `previewIndex === null`, so opening `PhotoPreviewModal` closes the parent dialog and closing `PhotoPreviewModal` restores it with state intact.

**Unified Bill Confirmation**: `PurchaseTab` uses a single `billAction` state (`approve` or `reopen`) with `ConfirmActionModal` and `pendingMessage`, avoiding duplicate modal markup while giving clear feedback on slow requests.

## Test plan

**Automated tests:**
- [x] `npx tsc -b tsconfig.json`: exited with code 0.

**Manual checks (local):**
- [x] Tested all Quality Check flows (Enter, Edit, View, Approve, photo upload, photo preview gallery, staged photo removal on Save vs Cancel, and clickable Purchase Number) in the browser.
- [x] Tested Purchase Order (`Products` column, `Update Order Status` label, dynamic `Request Date`), New Purchase modal layout and inline tax alignment, Purchase `Approve Bill` / `Reopen Bill` confirmation modals, Purchase Details, Purchase Return tab order and Details layout, and Enquiry Details `Remarks` placement in the browser.
