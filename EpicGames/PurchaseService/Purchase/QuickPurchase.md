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

Field names from `PurchaseServiceQuickPurchaseRequest` (`salesChannel`, `lineOffers`) and `QuickPurchaseLineOffer` (`offerId`, `quantity`, `namespace`). Unlike the [Order Processor](../../OrderProcessorService/Orders/QuickPurchase.md) request there is no `entitlementSource`, no `returnSplitPaymentItems` and no `country` / `locale` query. The launcher sends one line offer with `quantity` 1. `Linux-Store-EGSLauncherV2` is the literal in the Linux build; the Windows build uses `Windows-Store-EGSLauncherV2` for the order processor (assumed the same here; not checked live). The request is built with `http::Method` tag 2 (`POST`, checked against `<http::method::Method as Debug>::fmt`).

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

_Example Response (free weekly game, first claim, December 2026)_

```json
{
  "quickPurchaseStatus": "SUCCESS",
  "purchaseResponse": {
    "orderId": "F0000000000000000",
    "identityId": "94b1569506b04f9f8557af611e8c5e47",
    "type": "PURCHASE",
    "status": "COMPLETED",
    "morId": "453f924e6f184f6fadcf6a850c80ca1a",
    "xEpicEnv": "PUBLIC",
    "salesChannelId": "Linux-Store-EGSLauncherV2",
    "merchantGroup": "EGS_MKT",
    "lineOffers": [
      {
        "price": {
          "promotions": [
            {
              "amount": 1999,
              "currency": "USD",
              "type": "PROMOTION_RULE",
              "promotionId": "103f048d0b4f417ba8606df9931a6838",
              "initiatedBy": "SELLER"
            }
          ],
          "discountedPrice": { "amount": 0, "currency": "USD" },
          "convenienceFee": { "amount": 0, "currency": "USD" },
          "totalPrice": { "amount": 0, "currency": "USD" },
          "basePrice": { "amount": 1999, "currency": "USD" },
          "basePayout": { "amount": 0, "currency": "USD" },
          "revenueWithoutTax": { "amount": 0, "currency": "USD" }
        },
        "offerIdx": 1,
        "namespace": "7d0ad96b326943a599dde07a9503c54c",
        "offerId": "436bd24946b34e9792449f1d41989454",
        "appliedSubOffers": [],
        "quantity": 1,
        "offerItems": [
          {
            "itemId": "2ab7cd20a1664baca67bf2d221222481",
            "entitlementId": "94b1569506b04f9f8557af611e8c5e47",
            "entitlementName": "2ab7cd20a1664baca67bf2d221222481",
            "entitlementRevoked": false,
            "namespace": "7d0ad96b326943a599dde07a9503c54c"
          }
        ],
        "sellerId": "o-tu774lnkf4nwbdhs5echd7pzq2u5gx"
      }
    ],
    "taxSettings": { "type": "TAX", "included": false, "enabled": true, "b2bReverseCharge": false },
    "purchaseOrderPriceSummary": {
      "purchasePrice": {
        "promotions": [
          {
            "amount": 1999,
            "currency": "USD",
            "type": "PROMOTION_RULE",
            "promotionId": "103f048d0b4f417ba8606df9931a6838",
            "initiatedBy": "SELLER"
          }
        ],
        "discountedPrice": { "amount": 0, "currency": "USD" },
        "convenienceFee": { "amount": 0, "currency": "USD" },
        "totalPrice": { "amount": 0, "currency": "USD" }
      },
      "orderPrice": { "amount": 0, "currency": "USD" },
      "paymentAmount": { "amount": 0, "currency": "USD" }
    },
    "redeemRewardAmount": 0
  }
}
```

The launcher reads only `quickPurchaseStatus` and `reasonCode`; `purchaseResponse` (the completed order) is ignored. The status is upper case `SUCCESS` live; the case-insensitive compare makes it `Owned`.

_Example Response (offer already owned: same offer again, or the `fn` offer from the flag)_

```json
{
  "quickPurchaseStatus": "REACHED_PURCHASE_LIMIT",
  "reasonCode": "errors.com.epicgames.ecommerce.orderprocessor.purchase_limit_error"
}
```

_Example Response (offer id not in the catalog, or empty body `{}`)_

```json
{
  "quickPurchaseStatus": "CHECKOUT"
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

Tested live (December 2026) with an EG1 token of the 0.137 desktop client (`c85f4c6238b04d3399bc0080e83b83fd`) and the exact launcher body: a weekly free game (price 0 during the promotion, checked with the price engine first) answered `200 SUCCESS` and the game was in the library afterwards; the same offer again and the `fn` flag offer (already owned) answered `REACHED_PURCHASE_LIMIT`. A `launcherAppClient2` token is accepted too (same `REACHED_PURCHASE_LIMIT`). A `salesChannel` of `Bogus-Channel` was not rejected. An unknown offer id and an empty body answer `200 CHECKOUT`, not an error. `CAPTCHA_VERIFY_FAILED` and `REJECTED` were not seen. An unauthenticated or authenticated `GET` on the same path returns `404` with an empty body from Cloudflare, so the route has no GET handler.
