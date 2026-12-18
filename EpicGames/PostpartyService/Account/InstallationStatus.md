## Postparty Service - Account: Installation Status

Whether the account has the Postparty app set up (`InstallationStatus`, read through `account_answer::<bool>`). Used for the link status on the Clips page (`postparty` action `linkStatus`, inferred).

URL: https://global-postparty.game-social.epicgames.com/app_installation/status \
Method: GET \
Auth Required: Yes (Bearer EG1 access token, any client)

## Headers
`X-Os-Type`: `other` (both 0.137 builds) <br/>
`X-Client-Version`: `1` <br/>

---

_Example Response (2026-12-18)_

```json
{
  "accountId": "94b1569506b04f9f8557af611e8c5e47",
  "isInstalled": true
}
```

The launcher reads only `isInstalled`. A second account answered `"isInstalled": false`, and so did the first one right after [Disconnect](Disconnect.md); a [Account Status](AccountStatus.md) `PUT` does not change it. `isInstalled` follows the Clips link, not a local app install (inferred from the change after Disconnect).
