## Gallery Service - Media: Create Composite

Creates a highlight reel from several clips (`postparty` action `createReel`, `postparty::reels::composite_body`). Sent with `Client::post`. The trailing `/` is part of the path (inferred: `media_url` pushes an empty last segment when no id is given).

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/ \
Method: POST \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`Content-Type`: application/json <br/>

## Path Parameters
`accountId`: Your account id

## Body
```json
{
  "clientVersion": "egl-v2-clips-0.137.0+gee72a20",
  "displayName": "PlayerName",
  "metadata": {
    "eventType": "...",
    "gameName": "Fortnite",
    "gamePlatform": "...",
    "gameVersion": "...",
    "productId": "..."
  },
  "subEntries": [
    { "id": "94b1569506b04f9f8557af611e8c5e47" },
    { "id": "94b1569506b04f9f8557af611e8c5e47" }
  ]
}
```

Built as a `serde_json` map (keys come out sorted). `displayName` is the signed-in account's display name (`AuthState.displayName`, empty string when unknown); the shell only sends `entryIds`. `clientVersion` is `egl-v2-clips-` + the launcher version (`postparty::edit::client_version`, same as [Save Revision](SaveRevision.md)). `subEntries` has one `{ "id" }` per source clip, in source order (not sorted). Each `metadata` value is a string: the sources are sorted by clip id, the field is collected from each, duplicates dropped, and the rest joined with `", "` (two games give e.g. `"Fortnite, Rocket League"`, in clip id order). All five keys are always sent, also when the values are empty strings.

---

_Example Response (shape from client)_

```json
{
  "id": "94b1569506b04f9f8557af611e8c5e47"
}
```

`CompositeResponse` has one field; an empty `id` is an error (`the answer has an empty id`). Not sent live (write).
