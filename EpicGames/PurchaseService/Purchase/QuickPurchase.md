## Purchase Service - Purchase: Quick Purchase

Claims a free offer for an account without a checkout. Added in 0.137. The launcher uses it from the entitlement flow (`eglv2_lib::entitlement::order_verify_refresh`, log `Claiming the free offer through the purchase service offer=...`, event `Entitlement.FreeClaimPlacing`). The caller is the signed-out install claim: after a game was installed signed out (`preauth-install-enabled`), the next sign-in claims the offer listed in the `preauth-free-claim-offers` flag (`claim_unattended`; inferred from the log lines, see below). Store purchases do not use it; see [Purchase](../../../Launcher/Flows/Purchase.md).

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

Field names from `PurchaseServiceQuickPurchaseRequest` (`salesChannel`, `lineOffers`) and `QuickPurchaseLineOffer` (`offerId`, `quantity`, `namespace`). Unlike the [Order Processor](../../OrderProcessorService/Orders/QuickPurchase.md) request there is no `entitlementSource`, no `returnSplitPaymentItems` and no `country` / `locale` query. The launcher sends one line offer with `quantity` 1. `Linux-Store-EGSLauncherV2` is the literal in the Linux build; the Windows build uses `Windows-Store-EGSLauncherV2` for the order processor (assumed the same here). The method is inferred from the request builder (JSON body, `http::Method` POST).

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

Read as `QuickPurchaseResponse` (`quickPurchaseStatus`, `reasonCode`), the same struct the order processor answer uses. `quickPurchaseStatus` is matched case-insensitively (`QuickPurchaseResponse::outcome`) and mapped to `PurchaseServiceOutcome` (`Owned`, `NotGranted { status }`, `NotGrantedStatus`: `Checkout`, `Rejected`, `CaptchaVerifyFailed`, `RateLimited`, `Unknown`). The pairing below is inferred from the compared strings and the variant names:

| `quickPurchaseStatus` | Outcome |
|---|---|
| `success` | `Owned` |
| `CHECKOUT` | `NotGranted { status: Checkout }` |
| `REJECTED` | `NotGranted { status: Rejected }` |
| `REACHED_PURCHASE_LIMIT` | `NotGranted { status: RateLimited }` |
| anything else | `NotGranted { status: Unknown }` |

An error answer whose text is `CAPTCHA_VERIFY_FAILED` becomes `NotGranted { status: CaptchaVerifyFailed }` (which field is compared was not resolved). Anything not `Owned` is logged as `The purchase service granted the requested game nothing (reason_code=...); the install goes on and the next sign-in tries again`, event `Checkout.PurchaseServiceQuickPurchaseReturned`.

Not tested live (it would place an order). An unauthenticated or authenticated `GET` on the same path returns `404` with an empty body from Cloudflare, so the route has no GET handler.
