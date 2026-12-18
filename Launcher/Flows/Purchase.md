# Purchase

How a purchase started in the Store webview completes. Rust: `eglv2_lib::commands::purchase`, `commands::checkout`, `commands::store`, `commands::launcher_bridge`, `commands::store_auth`, `api::purchase`. The store page drives it through the injected store bridge (`store-bridge.js`, see [Events](../IPC/Events.md#bridge-objects-in-content-webviews)).

## Store sign-in

The store is a remote page (`https://store.epicgames.com`) in the `store-webview` child webview. The launcher adds `Authorization: Bearer <EG1 access token>` to the store document navigation (`Store.AuthHeaderDocument`, `Store.AuthHeaderSubresource`; it never overrides an `Authorization` the page set itself). On Windows this is a WebView2 request filter (`Store.AuthHeaderFilterAdded`); on Linux (WebKitGTK, 0.137) it is a navigation policy that defers the first navigation and re-issues it with the header (`commands::store_auth::navigation_policy`, `defers_first_navigation`, `Store.AuthHeaderReissueFailed`, `Store.AuthHeaderRetried`). When the header lands it emits `store-auth-injected-event`. The page also reads the token and user through `ue.launcher.getaccesstoken` (`bridge_get_access_token`) and `ue.common.getsignedinuser` (`bridge_get_signed_in_user`). `bridge_get_client_version` advertises client version `19.0.0` and API versions `purchase`, `signin`, `layout` = `1.0.0`; the store gates its purchase flow on `apiversions.purchase`.

Staff builds can load the EGS v2 store behind Cloudflare Access instead (`egsZeroTrust` setting, `egs_zero_trust` command, popup `egs-zero-trust-signin` to `epicgamesinc.cloudflareaccess.com`, `CF_Authorization` cookie).

## Steps

1. User clicks Get / Buy. The store runs its own quickPurchase on its backend first, then calls `window.ue.webmarketplace.requestpurchase([{ offernamespace, offerid, ... }])` (all casings and `RequestPurchaseV2` map to the same function) or `requestpurchasecart({ lineoffers, highlightcolor, locale, externalplayerid })`.
2. The bridge invokes `bridge_request_purchase` (`{ offers }`) or `bridge_request_purchase_cart` (`{ cart }`); the store awaits one Promise. Line offers accept camelCase or lowercase keys: `offerId`, `offerNamespace`, `offerType`, `quantity`, `giftId`, `membershipId`.
3. In 0.137 the native side goes straight to the checkout overlay (`Store purchase goes straight to the checkout overlay; the store already ran quickPurchase`). It no longer calls [Quick Purchase](../../EpicGames/OrderProcessorService/Orders/QuickPurchase.md) for store purchases. Signed out: `Purchase attempted while signed out`. Missing commerce hosts for the environment: refused (`Checkout.CommerceHostsUnconfigured`).
4. The launcher opens the single-instance `checkout-overlay` webview on the [Checkout Page](../../EpicGamesStore/Purchase/Checkout.md) off-screen, attaches the EG1 bearer to the document load (`Checkout route: attaching EG1 bearer to overlay document load`) and reveals it after first paint (`bridge_notify_content_painted { label: "checkout" }`, `Checkout.OverlayRevealReady`). `checkout-overlay-visibility-event` tells the shell to dim. A second request while one is open brings the open one forward (`Checkout.OverlayAlreadyOpen`).
5. Payment popups (PayPal, Adyen, Stripe, Cloudflare) open in app or in the system browser (`popup_opens_in_app`, `Checkout popup routed to the system browser url=...`). A hand-off to an external gateway is remembered (`take_external_handoff`) and the return to `launcher.store.epicgames.com` with `orderId` is recorded (`Checkout.OrderReturnSeen`). On Linux the return navigation is re-issued once with the bearer (`commands::checkout::linux_return`, `Checkout.ReturnReissued`, `checkout return: ... re-issued too often; left as sent`).
6. From bridge API `1.1` on, the page sends the completed order to `window.ue.purchaseflow.receipt(receipt)` about 3 s before it closes; the bridge invokes `bridge_checkout_receipt` (`{ receipt }`). The receipt is read as `RawCheckoutReceipt`: `{ TransactionId, TransactionState, Offers: [{ OfferId, OfferNamespace, Items: [{ ItemId, ItemNamespace }] }] }`. A receipt that does not cover the cart or comes from another webview is refused (`Checkout receipt refused; the purchase falls back to the library check`).
7. The page ends with `window.ue.purchaseflow.requestclose(reason)`; the bridge calls `bridge_checkout_complete` (`{ reason }`: `WasSuccessful`, `UserCanceled`, `PurchaseFailed`, `LoadFailure`). Outcome codes logged: `succeeded`, `user_cancelled`, `user_cancelled_nav_away`, `failed`. A Store navigate-away while the overlay is open cancels it (`Checkout.CanceledByNavAway`).
8. On success the launcher confirms ownership by walking the library for the offer's items (`verify_then_receipt`, `api::purchase::probe_owned_catalog_items_in_namespaces`, `Checkout.OwnershipConfirmed`). A receipt that covers the cart skips the library wait (`Checkout page's receipt covers the cart; purchased without a library ...`). All-gift carts cannot be confirmed from the buyer's library (`every line offer is a gift`).
9. The Promise from step 2 settles with `PurchaseResult`: `{ "outcome": "success", "value": { "transactionid", "transactionstate", "offers": [{ "offerid", "offernamespace" }] } }`, or a terminal result whose `value` is the completion state the store maps to its UX: `WasSuccessful`, `UserCanceled`, `PurchaseFailure`, `PreChecksFailed`, `EulaDeclined`. The launcher refreshes the library, adds an optimistic tile from the offer art (`Checkout.OfferArtResolved`, `Checkout.RecentPurchaseRecorded`; the library item carries `fromRecentPurchase`).
10. If the checkout ended without success, a late-grant watch keeps polling ownership (`Purchase grant listed after its checkout ended; refreshing the library` / `No late grant seen after the checkout ended`; a newer purchase stops it).

`bridge_open_native_library` (`{ offerId, sandboxId, sort, url }`) lets the store jump to the owned title in the native library (`open-native-library-event`).

Fab purchases use Fab's own in-page checkout (`fab.com/payment/web/purchase?offers=...`) and do not go through this flow.

## Free claims outside the store

| Trigger | Endpoint |
|---|---|
| Engine / tool / UEFN entitlement (`acquire_engine_entitlement`, `acquire_tool_entitlement`, `acquire_uefn_entitlement`) | [Order Processor Quick Purchase](../../EpicGames/OrderProcessorService/Orders/QuickPurchase.md); `CHECKOUT` opens the same `checkout-overlay` (`run_entitlement_checkout`) |
| Sign-in after a signed-out install (`preauth-free-claim-offers` flag) | [Purchase Service Quick Purchase](../../EpicGames/PurchaseService/Purchase/QuickPurchase.md) (Added in 0.137) |

Both live in `eglv2_lib::entitlement::order_verify_refresh`. The caller picks the endpoint: `entitlement::claim_unattended` (preauth claim) passes a signed-in guard with tag 1 and the account id, which takes the purchase-service branch (`entitlement.rs:439`, log `Claiming the free offer through the purchase service`); `acquire_entitlement_boxed` passes tag 0 and places an order-processor order (`Placing free product order (quickPurchase)`). With tag 1 the claim is only made while the same account is still signed in (`still_signed_in`). `acquire_entitlement_with_missing_base` calls `api::purchase::quick_purchase` itself, also against the order processor.

Live (December 2026, 0.137 request, desktop client token): for a free weekly game the purchase service granted it (`SUCCESS`, then `REACHED_PURCHASE_LIMIT` on a repeat), while the order processor answered `CHECKOUT` for the same offer both before and after it was owned. A store free game sent down the order-processor path would therefore end in the checkout overlay.

## Policy links

The shell menu opens `store_refund_policy` (`https://www.epicgames.com/site/<lang>/store-refund-policy`) and, Added in 0.137, `fab_refund_policy` (`https://www.fab.com/refund-policy?lang=<lang>`) through `open_account_link { link }`. Both are `AccountLink` values, not commands. See [Account Links](../Auth/AccountLinks.md).
