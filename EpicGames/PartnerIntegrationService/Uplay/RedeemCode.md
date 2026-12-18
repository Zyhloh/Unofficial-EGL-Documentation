## Partner Integration Service - Uplay: Redeem Code

Redeems the Ubisoft code of one game on the linked Ubisoft account. `redeem` step of `redeem_partner_codes` (`{ appId }`, `eglv2_lib::api::partner_integration::redeem_url`).

URL: https://partnerintegration-public-service-prod.ol.epicgames.com/partnerintegration/api/v2/uplay/account/:accountId/code/:gameId \
Method: POST \
Auth Required: Yes (Bearer access token)

## Path Parameters
`accountId`: The account id <br/>
`gameId`: Game id from [Get Account Codes](GetAccountCodes.md) (inferred: the last segment is a caller-supplied string) <br/>

## Query Parameters
`uplayAccountId`: Linked Ubisoft account id <br/>

The method is inferred; the URL builder only shows path and query. In 0.137 `redeem_url` builds the segments `api`, `v2`, `uplay`, `account`, account id, `code`, and one more caller value; the 0.115 page listed this path without the last segment and under [Claim Code](ClaimCode.md). The response shape was not recovered.
