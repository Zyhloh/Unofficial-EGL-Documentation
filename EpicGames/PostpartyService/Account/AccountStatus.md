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

_Example Response (shape from client)_

```json
{
  "status": {
    "isEntitlementBanned": false
  }
}
```

`AccountStatus` has one field `status`; `StatusFlags` has `isEntitlementBanned`. The nesting is inferred from the struct order. Not sent live (account link is a write).
