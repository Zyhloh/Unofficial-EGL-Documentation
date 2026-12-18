## Postparty Service - Account: Account Status

Links the signed-in account to Postparty and reports whether it is banned from Clips (`postparty` action `linkAccount`, `commands::postparty::link_account`). Logs: `Clips account linked to Postparty`, `Postparty says the Clips account is banned; Clips is refused for this launcher session`.

URL: https://global-postparty.game-social.epicgames.com/account/status \
Method: PUT \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`X-Os-Type`: `other` (both 0.137 builds) <br/>
`X-Client-Version`: `1` <br/>

No body: `postparty_account::request` builds the request without one (method `PUT` passed by the call site, see [Postparty Service](../README.md)). `GET` returns 405.

---

_Example Response (2026-12-18, desktop client EG1 token)_

```json
{
  "accountId": "94b1569506b04f9f8557af611e8c5e47",
  "status": {
    "isEulaAccepted": false,
    "isEntitlementBanned": false,
    "shouldWarn": false
  }
}
```

`AccountStatus` has one field `status`; `StatusFlags` has `isEntitlementBanned`. The service also sends `accountId`, `isEulaAccepted` and `shouldWarn`, which the 0.137 launcher does not read. A link with `isEulaAccepted: false` still answers 200, but [Create Test Clip](CreateTestClip.md) then fails with `missing_or_inactive_entitlement`. Each `PUT` relinks: after [Disconnect](Disconnect.md) it sets [Installation Status](InstallationStatus.md) back to `isInstalled: true`.

`isEulaAccepted` is not the EULA tracking state: after the account accepted the `postparty` agreement (version 2) through [Accept Agreement](../../EulaTrackingService/Agreements/AcceptAgreement.md) (204, and [Get Agreement](../../EulaTrackingService/Agreements/GetAgreement.md) for `postparty` then answers `204` with no body), `PUT /account/status` still answered `isEulaAccepted: false`, also 90 s later, and Create Test Clip still answered 403. The account has no entitlement mentioning Postparty or clips either. How Postparty sets its own flag and entitlement was not found (inferred: during onboarding in Postparty's own app).
