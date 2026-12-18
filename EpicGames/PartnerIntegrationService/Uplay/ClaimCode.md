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

Read as `UplayCode` (`id`, `gameId`, optional `uplayAccountId`, `redeemedOnUplay`), the same entry type as [Get Account Codes](GetAccountCodes.md). The launcher keeps only `id` and passes it to [Redeem Code](RedeemCode.md).
