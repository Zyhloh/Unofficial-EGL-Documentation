## Purchase Service - Purchase: Quick Purchase

Claims a free offer for an account without a checkout. Added in 0.137. The launcher uses it from the entitlement flow (`eglv2_lib::entitlement::order_verify_refresh`, log `Claiming the free offer through the purchase service offer=...`, event `Entitlement.FreeClaimPlacing`). The caller is the installer-requested (preauth) install claim: `preauth_install::claim` calls `entitlement::claim_unattended` with the offer that `preauth_install::claim_offer` looked up in the `preauth-free-claim-offers` flag (see below), signed in before the install is queued or at the next sign-in after a signed-out install. `claim_unattended` passes the purchase-service variant to `order_verify_refresh` (tag 1, branch at `entitlement.rs:439`), which calls `api::purchase::purchase_service_quick_purchase`; `acquire_entitlement_boxed` passes tag 0 and goes to the [Order Processor](../../OrderProcessorService/Orders/QuickPurchase.md) instead. Store purchases do not use it; see [Purchase](../../../Launcher/Flows/Purchase.md).

URL: https://purchase-service-prod-public.cdce.live.use1a.on.epicgames.com/purchase/api/identities/:accountId/quickPurchase \
Method: POST \
Auth Required: Yes (Bearer access token)

## Headers
`Content-Type`: application/json <br/>

## Path Parameters
`accountId`: The account id

## Body
```json
{
  "salesChannel": "Linux-Store-EGSLauncherV2",
  "lineOffers": [
    {
      "offerId": "09176f4ff7564bbbb499bbe20bd6348f",
      "quantity": 1,
      "namespace": "fn"
    }
  ]
}
```

Field names from `PurchaseServiceQuickPurchaseRequest` (`salesChannel`, `lineOffers`) and `QuickPurchaseLineOffer` (`offerId`, `quantity`, `namespace`). Unlike the [Order Processor](../../OrderProcessorService/Orders/QuickPurchase.md) request there is no `entitlementSource`, no `returnSplitPaymentItems` and no `country` / `locale` query. The launcher sends one line offer with `quantity` 1. `Linux-Store-EGSLauncherV2` is the literal in the Linux build; the Windows build uses `Windows-Store-EGSLauncherV2` for the order processor (assumed the same here). The request is built with `http::Method` tag 2 (`POST`, checked against `<http::method::Method as Debug>::fmt`).

The live flag value (`preauth-free-claim-offers`) maps `<namespace>:<catalogItemId>` to the offer to claim:

```json
{
  "fn:4fe75bbc5a674f4f9b356b5c90567da5": {
    "namespace": "fn",
    "offerId": "09176f4ff7564bbbb499bbe20bd6348f"
  }
}
```

---

_Example Response (shape from client)_

```json
{
  "quickPurchaseStatus": "SUCCESS",
  "reasonCode": "..."
}
```

Read as `QuickPurchaseResponse` (`quickPurchaseStatus`, `reasonCode`), the same struct the order processor answer uses. `quickPurchaseStatus` is trimmed and matched case-insensitively (`QuickPurchaseResponse::outcome`, then `purchase_service_quick_purchase`) and mapped to `PurchaseServiceOutcome`: `Owned` or `NotGranted(..)`, which carries a `NotGrantedStatus` (`Checkout`, `Rejected`, `CaptchaVerifyFailed`, `RateLimited`, `Unknown`) and the trimmed `reasonCode` (none when empty):

| Answer | Outcome |
|---|---|
| Parsed answer, `success` or `REACHED_PURCHASE_LIMIT` | `Owned` |
| Parsed answer, `CHECKOUT` | `NotGranted`, status `Checkout` |
| Parsed answer, `REJECTED` | `NotGranted`, status `Rejected` |
| Parsed answer, `CAPTCHA_VERIFY_FAILED` | `NotGranted`, status `CaptchaVerifyFailed` |
| Parsed answer, anything else | `NotGranted`, status `Unknown` |
| Request failed with `AppError::RateLimited` | `NotGranted`, status `RateLimited`, no reason code |
| Any other error | Error propagated |

`CAPTCHA_VERIFY_FAILED` is compared against `quickPurchaseStatus` of a parsed answer (21 bytes, ASCII case-insensitive), not against an error body. Anything not `Owned` is logged as `The purchase service granted the requested game nothing (reason_code=...); the install goes on and the next sign-in tries again`, event `Checkout.PurchaseServiceQuickPurchaseReturned`.

Not tested live (it would place an order). An unauthenticated or authenticated `GET` on the same path returns `404` with an empty body from Cloudflare, so the route has no GET handler.
