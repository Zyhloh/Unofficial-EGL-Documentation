## E3S Service - Session: Join

Removed in 0.137 (Linux build): no E3S HTTP client is left in the binary, only the trait and a debug stub; see [E3S Service](../README.md). The Windows 0.137 build still has the join step (`game-invite: weblink join failed`, `Social.Invites.WeblinkJoinFailed`). This page describes 0.115 (Windows), re-checked against the Windows 0.137 strings.

Second step of a game-invite weblink, after [Resolve Coordinates](../Coordinates/Resolve.md) (`src\api\e3s.rs`). A failure is logged as `game-invite: weblink join failed` (`Social.Invites.WeblinkJoinFailed`). In 0.115 the debug command `debug_simulate_weblink_invite` stubbed this call; in 0.137 the stub sits behind `debug_simulate_invite` (`debug_simulate_weblink_invite: stub E3S join called session_id=`).

URL: https://e3s-prod.social.live.on.epicgames.com/api/v1/session/join \
Method: POST \
Auth Required: Yes (Bearer access token)

The path is built by pushing the segments `api`, `v1`, `session`, `join` onto the E3S base URL (`E3S base URL cannot be a base`, `invalid E3S base URL`).

## Headers
`Content-Type`: application/json <br/>

## Body
```json
{
  "jsonWebToken": "<weblink token>",
  "platform": "<platform>"
}
```

Field names from `JoinSessionRequest`. The `platform` value was not recovered.

---

The response type was not recovered.
