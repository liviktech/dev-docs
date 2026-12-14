# 2026-11-25 - live-cart-checkout-orders

## Summary
The Home, Categories, Product Details, Cart, Checkout, Orders, Order Tracking and Account screens were still showing mock data, even though the API services and hooks for them already existed. This PR connects those screens to the Medusa backend, fixes three places where the existing services did not match what the backend actually expects, and removes the mock catalog, mock orders and the local cart. Type check and lint pass, but nothing was tested against a running backend.

**Purchase orders, stock dashboard and reports are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### vegein-app
| File | Change |
|---|---|
| `src/app/(tabs)/index.tsx` | Uses `useProducts`, `useCategories` and `useCart` instead of the mock hooks. Cart badge comes from the real cart. Removed the hardcoded notification badge. |
| `src/app/(tabs)/categories.tsx` | Uses `useCategories` and the real cart count. |
| `src/app/product-details.tsx` | Uses `useProduct`. Add to Cart and Buy Now call the cart API, wait for it, and show an error toast if it fails. |
| `src/app/cart.tsx` | Reads the backend cart with loading, error and empty states. Quantity change, remove and clear all call the API. Totals come from the cart. "GST (5%)" is now "Tax". |
| `src/app/checkout.tsx` | Address from saved addresses, date and slot from the backend, credit from the backend, real totals on the button. Place Order runs the full flow (address, shipping, delivery slot, taxes, payment, complete cart) and blocks double taps. |
| `src/app/(tabs)/orders.tsx` | Lists real orders with loading, error, empty and load more states. Filter pills use a status mapped from the order. |
| `src/app/order-tracking.tsx` | Loads one order by id. Timeline stages are worked out from the order status. Shows scheduled delivery from the order metadata. |
| `src/app/(tabs)/account.tsx` | Credit limit and available credit from the backend, billing address from saved addresses. Removed the made up "Customer Price Group" row. |
| `src/features/products/services/productService.ts` | Sends a `region_id` on every product request. The region is looked up once and reused. |
| `src/features/cart/services/cartService.ts` | `updateCart` can now send shipping and billing addresses. |
| `src/features/cart/types.ts` | Added `CartAddressInput` and address fields on `UpdateCartInput`. |
| `src/features/checkout/services/checkoutService.ts` | Delivery slots, slot request, mock payment request now match the backend. Added `fetchCredit`. |
| `src/features/checkout/hooks/useCheckout.ts` | Added `useCredit`. Slot mutation no longer writes a cart into the cache. |
| `src/features/checkout/types.ts` | `DeliverySlot` is now `{ id, date, slot, label }`. Added `CreditSummary`. |
| `src/features/orders/services/orderService.ts` | Also asks for fulfillment status, payment status, item thumbnails and metadata. Reads delivery date and slot from metadata. |
| `src/features/orders/types.ts` | Added delivery fields and `orderDisplayStatus`, which maps Medusa statuses to Pending, Processing, Delivered and Cancelled. |
| `src/features/auth/context/AuthContext.tsx` | Clears the saved cart id when the session ends. |
| `src/store/app-context.tsx` | Removed cart, orders and notifications. Kept role, purchase orders, stock and analytics. |
| `src/data/mock-catalog.ts` | Deleted. |
| `src/data/mock-data.ts` | Removed mock categories and orders and their types. Kept stock, purchase order and analytics data. |

### ecommerce-vegetables-backend
| File | Change |
|---|---|
| all | no change |

## Why
The goal was to make the existing screens work with real backend data, without adding screens or redesigning anything. The service layer was already written but the screens were not using it, and some of it had been written on guesses about the backend.

## How
**Screens use the existing hooks**: Each screen now calls the React Query hooks that were already in the project. Cart mutations write the returned cart into the cache, so the cart badge, cart screen and checkout stay in sync without extra requests.

**Region on product requests**: Medusa only calculates prices when the request has a region. `productService` finds the store region once (INR if there is one, else the first) and adds it to every product request. If the lookup fails it retries on the next call.

**Place Order sequence**: Checkout sets the email and addresses on the cart, adds the first shipping option the backend offers, saves the delivery slot, refreshes taxes, creates the payment collection and session, then completes the cart. On success it clears the cart, refreshes the orders list and opens Order Tracking with the new order id. On any failure it shows the error and reloads the cart.

**Payment providers**: UPI uses `pp_razorpay_razorpay`, Cash on Delivery uses `pp_system_default` and Credit uses `pp_credit_credit`. For UPI, if the session is a mock one (`order_mock_...`), the app calls `/store/mock-payment` to mark it paid. Anything else stops with a clear message.

**Order status labels**: The four labels on the UI are worked out from the order status and fulfillment status in one function, so the orders list and tracking screen agree.

## Decisions made
**Purchase orders, stock dashboard and reports stay on static data.** The backend has no routes for them. The supplier requests API is a different feature with its own supplier login, so mapping purchase orders onto it would be a new feature. Left alone and listed under next steps.

**No new screens for addresses or profile editing.** The hooks for them already exist, but the Account screen has no form to attach them to. The brief said no new screens, so they stay unused.

**Shipping method is picked automatically.** Checkout has no shipping picker, so it uses the first option the backend returns. Adding a picker would be new UI.

**Mock data is not used as a fallback.** When a request fails the screens show an error with retry, or an empty state.

**The `/store/search` service is left as it is.** It is not used by any screen and its request and response shapes are not confirmed. Home search uses the product list `q` filter instead.

## Bugs found while testing (already there before, not fixed here)
**1. Product prices were never requested with a region.** Without a region, Medusa does not calculate prices, so the product list would have shown "Price on request". This is fixed here because the screens depend on it.

**2. The delivery slot and mock payment services used the wrong request shapes.** They sent `delivery_slot_id` and `cart_id`, but the backend expects `date` and `slot`, and `order_id` and `result`. Also fixed here for the same reason.

**3. Search service contract is a guess.** `searchService.ts` assumes a body and response shape that has not been checked against `/store/search`. Not fixed, no screen uses it.

## Notes
- Needs `EXPO_PUBLIC_API_URL` and `EXPO_PUBLIC_MEDUSA_PUBLISHABLE_KEY` in `.env`. Without the URL every call fails with a config error.
- The UPI option only works when the backend runs with `PAYMENT_MODE=mock`. With real Razorpay the app shows "Online payment is not available in this app build yet" and does not place the order.
- The delivery date on Order Tracking depends on Medusa copying the cart metadata onto the order. This was not confirmed. If it does not, the screen shows "Not scheduled".
- The payment provider ids follow Medusa naming but were not checked against a running backend.
- Stages after "Order Placed" on the tracking timeline have no time, because the backend does not send one.

## Next steps
- Add a Razorpay checkout so UPI works outside mock mode.
- Add address and profile forms to the Account screen and connect the existing hooks.
- Decide whether purchase orders should use the supplier requests API, and whether stock and reports need new backend routes.
- Confirm the `/store/search` request and response shape, then use it for search.
- Add a shipping method picker if more than one option will exist.

## Test plan
**Automated tests (no test script in this project):**
- [x] `npx tsc --noEmit`: passes with no errors.
- [x] `npx expo lint`: 0 errors, 1 existing warning in `splash-video-overlay.tsx`.

**Manual checks (local):**
- [ ] Login, then browse Home and Categories and confirm real products, prices and categories load - not run, needs a running backend.
- [ ] Add to Cart from Product Details, change quantity and remove in Cart, confirm the badge and totals follow - not run, needs a running backend.
- [ ] Checkout with Cash on Delivery and with Credit, confirm the order appears in My Orders and Order Tracking - not run, needs a running backend.
- [ ] Checkout with UPI against a mock payment backend - not run, needs `PAYMENT_MODE=mock`.
- [ ] Turn the backend off and confirm each screen shows an error with retry and no fake data - not run.
