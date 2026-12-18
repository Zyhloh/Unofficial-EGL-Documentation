## Partner Integration Service - Uplay: Claim Code

Claims the Ubisoft code of one game for the linked Ubisoft account. `claim` step of `redeem_partner_codes` (`eglv2_lib::api::partner_integration::claim_url`).

URL: https://partnerintegration-public-service-prod.ol.epicgames.com/partnerintegration/api/uplay/account/:accountId \
Method: POST \
Auth Required: Yes (Bearer access token)

## Path Parameters
`accountId`: The account id

## Query Parameters
`uplayAccountId`: Linked Ubisoft account id <br/>
`gameId`: Game id from [Get Account Codes](GetAccountCodes.md) <br/>

Sent by `claim_uplay_code` (label `claim`) with `http::Method` tag 2 (`POST`) and no body (`request_json<(), UplayCode>`). In 0.137 the path and query were re-read from `claim_url` (segments `api`, `uplay`, `account`, account id; query `uplayAccountId`, `gameId` from `GameId::as_str`); the 0.115 page had this request under [Redeem Code](RedeemCode.md). Only called when the launcher has no code id yet.

---

_Example Response (shape from client)_

```json
{
  "id": "18868e0d78bb4af5a2ebf9a0f9dcb882",
  "gameId": "f667bb94543e43eb87ca008f497df782",
  "uplayAccountId": "00000000-0000-0000-0000-000000000000",
  "redeemedOnUplay": false
}
```

Read as `UplayCode` (`id`, `gameId`, optional `uplayAccountId`, `redeemedOnUplay`), the same entry type as [Get Account Codes](GetAccountCodes.md). The launcher keeps only `id` and passes it to [Redeem Code](RedeemCode.md). The success answer was not captured: the test account owns no Ubisoft title.

_Example Response (game the account does not own, 2026-12-18)_

```json
{
  "errorCode" : "errors.com.epicgames.partnerintegration.entitlement_not_found",
  "errorMessage" : "Entitlement for game id f667bb94543e43eb87ca008f497df782 not found for account id 94b1569506b04f9f8557af611e8c5e47",
  "messageVars" : [ "f667bb94543e43eb87ca008f497df782", "94b1569506b04f9f8557af611e8c5e47" ],
  "numericErrorCode" : 100101,
  "originatingService" : "partnerintegration",
  "intent" : "prod"
}
```

Status `404`. The entitlement is checked before `uplayAccountId` (a zero UUID was sent).

_Example Response (unknown `gameId`, or no query at all)_

```json
{
  "errorCode" : "errors.com.epicgames.partnerintegration.game_not_found",
  "errorMessage" : "A game with id 00000000000000000000000000000000 is not found.",
  "messageVars" : [ "00000000000000000000000000000000" ],
  "numericErrorCode" : 101001,
  "originatingService" : "partnerintegration",
  "intent" : "prod"
}
```

Status `400`; without `gameId` the message reads `A game with id null is not found.` The service pretty-prints its JSON (`"key" : value`).
