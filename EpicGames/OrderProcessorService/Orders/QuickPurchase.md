## Order Processor Service - Orders: Quick Purchase

Places a free order without a checkout. In 0.137 the launcher calls it only from the entitlement flow (`eglv2_lib::entitlement::order_verify_refresh` via `eglv2_lib::api::purchase::quick_purchase`): free engine, tool and UEFN entitlements (`acquire_engine_entitlement`, `acquire_tool_entitlement`, `acquire_uefn_entitlement`; log `Placing free product order (quickPurchase) offer=...`, event `Entitlement.FreeOrderPlacing`). Store purchases (`bridge_request_purchase`) no longer call it natively: `Store purchase goes straight to the checkout overlay; the store already ran quickPurchase`. See [Purchase](../../../Launcher/Flows/Purchase.md). The signed-out install claim uses the [Purchase Service](../../PurchaseService/Purchase/QuickPurchase.md) instead.

URL: https://orderprocessor-public-service-ecomprod01.ol.epicgames.com/orderprocessor/api/shared/accounts/:accountId/orders/quickPurchase \
Method: POST \
Auth Required: Yes (Bearer access token)

## Headers
`Content-Type`: application/json <br/>

## Path Parameters
`accountId`: The account id

## Query Parameters
`country`: Always `US` (literal in `order_verify_refresh` and `acquire_entitlement_with_missing_base`) <br/>
`locale`: Storefront locale of the launcher UI language (`entitlement::order_locale`: `i18n::to_storefront_locale(i18n::current_locale())`) <br/>

## Body
```json
{
  "salesChannel": "Windows-Store-EGSLauncherV2",
  "entitlementSource": "Windows-Store-EGSLauncherV2",
  "returnSplitPaymentItems": false,
  "lineOffers": [
    {
      "offerId": "94b1569506b04f9f8557af611e8c5e47",
      "quantity": 1,
      "namespace": "94b1569506b04f9f8557af611e8c5e47"
    }
  ]
}
```

Field names and order come from `QuickPurchaseRequest` / `QuickPurchaseLineOffer`. `salesChannel` is `Windows-Store-EGSLauncherV2` on Windows (0.115 binary) and `Linux-Store-EGSLauncherV2` on Linux (0.137). `quick_purchase_boxed` builds the channel string once and uses it for both `salesChannel` (a clone) and `entitlementSource`; `returnSplitPaymentItems` is always `false`. The launcher sends one line offer with `quantity` 1. `country` and `locale` are query pairs (`quickPurchase: issuing order-processor request country=... sales_channel=... order_host=...`).

---

_Example Response_

```json
{
  "quickPurchaseStatus": "CHECKOUT"
}
```

Read as `QuickPurchaseResponse` (`quickPurchaseStatus`, `reasonCode`) and mapped to `QuickPurchaseOutcome` (`Owned`, `NeedsCheckout`, `Refused { reason_code }`, `Failed`). `QuickPurchaseResponse::outcome` trims the status and compares it case-insensitively:

| `quickPurchaseStatus` | Outcome |
|---|---|
| `success`, `REACHED_PURCHASE_LIMIT` | `Owned`, `Free product order succeeded (Owned)` |
| `CHECKOUT` | `NeedsCheckout`, the launcher opens the [Checkout Page](../../../EpicGamesStore/Purchase/Checkout.md) (`Free order requires checkout; opening the hosted checkout overlay`) |
| `REJECTED` | `Refused { reason_code }` (`reasonCode` trimmed, empty becomes none) |
| anything else | `Failed` |

Tested live (November 2026) with the 0.115 body and a plain account access token: both a weekly free game (price 0 during the promotion) and a free-to-play base game (Rocket League, base offer price 0) answered `200 {"quickPurchaseStatus":"CHECKOUT"}` and granted nothing; the library was unchanged afterwards.

Re-tested live (December 2026, 0.137) with the exact 0.137 request (`?country=US&locale=en-US`, `Linux-Store-EGSLauncherV2` for both channel fields) and an EG1 token of the 0.137 desktop client (`c85f4c6238b04d3399bc0080e83b83fd`): a weekly free game (price 0, not owned) answered `200 {"quickPurchaseStatus":"CHECKOUT"}` and granted nothing. The same game, after it was claimed through the [Purchase Service](../../PurchaseService/Purchase/QuickPurchase.md), and the owned `fn` Fortnite offer also answered `CHECKOUT`, never `REACHED_PURCHASE_LIMIT`; a `launcherAppClient2` token gets the same. Store games are therefore not granted here; only the engine / tool / UEFN offers the launcher sends are expected to give `success` (not tested: the account already owns them).

_Example Response (offer id not in the catalog)_

```json
{
  "errorCode": "errors.com.epicgames.ecommerce.orderprocessor.invalid_offer_from_catalog_service",
  "errorMessage": "Sorry, the namespace:offer 7d0ad96b326943a599dde07a9503c54c:00000000000000000000000000000000 is not found from Catalog.",
  "messageVars": ["7d0ad96b326943a599dde07a9503c54c:00000000000000000000000000000000"],
  "numericErrorCode": 2007,
  "originatingService": "com.epicgames.orderprocessor.public",
  "intent": "prod"
}
```

Status `400`. Live, `2007` is this catalog error, not a subscription error: the launcher's `2007` rule (below) would send an unknown offer to the checkout overlay.

Errors are read as `OrderErrorEnvelope` (`errorCode`, `numericErrorCode`). `2007` (subscription) routes to the checkout overlay (`quickPurchase rejected with numeric error 2007 (subscription); routing to checkout overlay`); other errors propagate (`quickPurchase failed (not the subscription/2007 case); propagating to orchestrator`).
