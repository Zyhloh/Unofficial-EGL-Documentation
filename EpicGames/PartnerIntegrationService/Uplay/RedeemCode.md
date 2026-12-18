## Partner Integration Service - Uplay: Redeem Code

Redeems the Ubisoft code of one game on the linked Ubisoft account. `redeem` step of `redeem_partner_codes` (`{ appId }`, `eglv2_lib::api::partner_integration::redeem_url`).

URL: https://partnerintegration-public-service-prod.ol.epicgames.com/partnerintegration/api/v2/uplay/account/:accountId/code/:codeId \
Method: POST \
Auth Required: Yes (Bearer access token)

## Path Parameters
`accountId`: The account id <br/>
`codeId`: The code `id` (as in [Get Account Codes](GetAccountCodes.md)): the one the redemption entry already holds, otherwise the `id` of the [Claim Code](ClaimCode.md) answer <br/>

## Query Parameters
`uplayAccountId`: Linked Ubisoft account id <br/>

`eglv2_lib::commands::partner::redeem_one` (`partner.rs:1729`) uses the code id it already has, or calls Claim Code first and keeps only the first field of the `UplayCode` answer (`id`), then passes it to `redeem_url` (segments `api`, `v2`, `uplay`, `account`, account id, `code`, code id). The request (label `redeem`) is sent with `http::Method` tag 2 (`POST`) and no body through `request_no_content<()>`, so the answer body is not read. The 0.115 page listed this path without the last segment and under [Claim Code](ClaimCode.md).

---

_Example Response (unknown code id, with or without `uplayAccountId`, 2026-12-18)_

```json
{
  "errorCode" : "errors.com.epicgames.partnerintegration.uplay_code_not_found",
  "errorMessage" : "Uplay code with id 00000000000000000000000000000000 not found",
  "messageVars" : [ "00000000000000000000000000000000" ],
  "numericErrorCode" : 102002,
  "originatingService" : "partnerintegration",
  "intent" : "prod"
}
```

Status `404`. The success answer (no content, per `request_no_content`) was not captured: the test account has no Ubisoft codes.
