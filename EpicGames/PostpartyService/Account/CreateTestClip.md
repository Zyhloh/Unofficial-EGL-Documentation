## Postparty Service - Account: Create Test Clip

Asks Postparty to put a test clip into the account's gallery (`postparty` action `createTestClip`, shown in the Clips developer settings). Failure log: `asking Postparty for a test clip failed: `.

URL: https://global-postparty.game-social.epicgames.com/automation/clip \
Method: POST \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`X-Os-Type`: `other` (both 0.137 builds) <br/>
`X-Client-Version`: `1` <br/>

No body; the method `POST` is passed by the call site (see [Postparty Service](../README.md)).

---

_Example Response (account linked with [Account Status](AccountStatus.md), `isEulaAccepted: false`, desktop client token)_

```json
{
  "messageVars": [],
  "errorMessage": "The user is missing or has an inactive entitlement",
  "errorCode": "errors.com.epicgames.social.missing_or_inactive_entitlement",
  "numericErrorCode": 1003,
  "responseStatus": 403,
  "intent": "prod",
  "originatingService": "postparty-service"
}
```

Status `403`. The account had no Clips entitlement, so no test clip was created and the success answer was not captured. Accepting the `postparty` EULA tracking agreement did not change this (same 403 afterwards, see [Account Status](AccountStatus.md)). The launcher does not accept a Clips EULA itself (no Postparty EULA call in the binary).
