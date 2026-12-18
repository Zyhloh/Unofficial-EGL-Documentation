## Postparty Service - Account: Disconnect

Unlinks the Clips account (`postparty` action `unlink`, `postparty::link::unlink_result`). Postparty allows one unlink per minute: `unlinking hit Postparty's one-a-minute limit` (`rate_limited`). On success: `Clips account unlinked from Postparty`.

URL: https://global-postparty.game-social.epicgames.com/disconnect \
Method: POST \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`X-Os-Type`: `other` (both 0.137 builds) <br/>
`X-Client-Version`: `1` <br/>

No body; the method `POST` is passed by the call site (see [Postparty Service](../README.md)).

---

_Example Response (2026-12-18)_: `200` with an empty body. Afterwards [Installation Status](InstallationStatus.md) answered `"isInstalled": false` for the same account (it was `true` before).

_Example Response (second call within a minute)_

```json
{
  "messageVars": ["59"],
  "errorMessage": "Operation access is limited by throttling policy, please try again in 59 second(s).",
  "errorCode": "errors.com.epicgames.common.throttled",
  "numericErrorCode": 1041,
  "responseStatus": 429,
  "intent": "prod",
  "originatingService": "postparty-service"
}
```

Status `429`; this is the `rate_limited` case.

Result kinds: `succeeded`, `rate_limited`, `linked`, `banned`, `suppressed`, `signed_out` (`UnlinkResult`, inferred from the strings next to `unlink_result`).
