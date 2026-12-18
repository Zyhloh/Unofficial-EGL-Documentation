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

The method is inferred; the URL builder only shows path and query. In 0.137 the path and query were re-read from `claim_url` (segments `api`, `uplay`, `account`, account id; query `uplayAccountId`, `gameId`); the 0.115 page had this request under [Redeem Code](RedeemCode.md). The response shape was not recovered.
