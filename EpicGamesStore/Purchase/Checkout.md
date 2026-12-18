## Epic Games Store - Purchase: Checkout Page

Checkout page loaded into the `checkout-overlay` webview. In 0.137 every store purchase (`bridge_request_purchase` / `bridge_request_purchase_cart`) opens it directly; the entitlement flow opens it when [Quick Purchase](../../EpicGames/OrderProcessorService/Orders/QuickPurchase.md) answers `CHECKOUT` (`run_entitlement_checkout`). The overlay is single-instance and loads off-screen until first paint. The launcher injects the checkout bridge (`window.ue.purchaseflow`: `requestclose`, `receipt`, `getapiversion`) and waits for `bridge_checkout_complete`. See [Purchase](../../Launcher/Flows/Purchase.md).

URL: https://launcher.store.epicgames.com/purchase \
Method: GET \
Auth Required: Yes (`Authorization: Bearer` EG1 access token on the document load; without one `Checkout route: no access token at overlay open ... overlay will load unauthenticated and likely 400`)

## Query Parameters
`showNavigation`: `true` <br/>
`highlightColor`: Accent colour (cart `highlightColor`) <br/>
`locale`: UI locale <br/>
`offers`: One per line offer, `{quantity}-{namespace}-{offerId}-{x}-{y}` (`build_checkout_url`). `{x}` and `{y}` come from two optional line-offer fields and are empty when unset; the line offer has `offerType`, `giftId` and `membershipId`, which two are used was not resolved <br/>

## Bridge

| Call | IPC | Payload |
|---|---|---|
| `purchaseflow.getapiversion()` | - | Answers `"1.1"` |
| `purchaseflow.receipt(receipt)` | `bridge_checkout_receipt` | `{ receipt }`, sent about 3 s before `requestclose` |
| `purchaseflow.requestclose(reason)` | `bridge_checkout_complete` | `{ reason }` |
| first contentful paint | `bridge_notify_content_painted` | `{ label: "checkout" }` |

The bridge has no token methods; the page is authenticated only by the injected header.

_Example Receipt (shape from client, `RawCheckoutReceipt`)_

```json
{
  "TransactionId": "94b1569506b04f9f8557af611e8c5e47",
  "TransactionState": "Purchased",
  "Offers": [
    {
      "OfferId": "94b1569506b04f9f8557af611e8c5e47",
      "OfferNamespace": "94b1569506b04f9f8557af611e8c5e47",
      "Items": [
        {
          "ItemId": "94b1569506b04f9f8557af611e8c5e47",
          "ItemNamespace": "94b1569506b04f9f8557af611e8c5e47"
        }
      ]
    }
  ]
}
```

`TransactionState` values seen in the binary: `Purchased`, `Failed`.

| `reason` | Outcome logged |
|---|---|
| `WasSuccessful` | `succeeded` |
| `UserCanceled` | `user_cancelled` (`user_cancelled_nav_away` when the Store navigated away) |
| `PurchaseFailed`, `LoadFailure` | `failed` |
