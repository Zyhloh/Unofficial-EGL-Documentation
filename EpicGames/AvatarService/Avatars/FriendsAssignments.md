## Avatar Service - Avatars: Friends Assignments

Avatars of the signed-in account's friends.

Status: returns 403 `Account is not entitled to access this deployment` for every account and client since December 2026, see [Avatar Service](../README.md#status-2026-12-18). The example below is from November 2026.

Added in 0.137: the launcher calls this route itself (`eglv2_lib::social::avatars::lookup`), see [Social Avatars](../../../Launcher/Social/Avatars.md).

URL: https://api.epicgames.dev/epic/avatar/v1/:deploymentId/assignments/friends \
Method: GET \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`X-Epic-Agent`: `epic-social` (overlay) <br/>
`Accept-Language`: empty (overlay `8a25a5dd...`) <br/>
`Accept`: `application/json` (launcher, inferred from `ReqwestTransport::get_json`) <br/>

## Path Parameters
`deploymentId`: Avatars deployment, `9c9906b240c74a92a6b9100d6e4ccbd0`

## Query Parameters
`accountId`: Optional, comma-separated friend account ids. Without it every friend is returned (18 of 18 in a live test, November 2026). The overlay sends at most 40 per request; the launcher sends up to `lookupBatchSize` ids per request (flag field, default 100, clamped to 1..100; the live `social-avatars` flag does not set it, 2026-12-18) and replaces the whole query with `accountId=<id>,<id>` (`Url::set_query`)

---

_Example Response (November 2026, shortened)_

```json
{
  "assignments": [
    {
      "accountId": "94b1569506b04f9f8557af611e8c5e47",
      "avatar": {
        "avatarId": "AthenaCharacter:cid_defaultoutfit[2,13]",
        "url": "https://cosmo.fdeb.live.use1a.on.epicgames.com/cdn-cgi/image/height={},format=png/v1/item/WER5RlAYhxo-8yifvRDInC-Q2XrexQd5yOUDL4gAPA4/png"
      }
    }
  ]
}
```

_Example Response (every account, 2026-12-18)_

```json
{
  "errorCode": "403",
  "errorMessage": "Account is not entitled to access this deployment",
  "intent": "prod",
  "messageVars": [],
  "numericErrorCode": -1,
  "originatingService": "avatar-service-v2-api"
}
```
