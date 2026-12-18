## Gallery Service - Media: Create Composite

Creates a highlight reel from several clips (`postparty` action `createReel`, `postparty::reels::composite_body`). Sent with `Client::post`. The trailing `/` is part of the path (inferred: `media_url` pushes an empty last segment when no id is given).

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/ \
Method: POST \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`Content-Type`: application/json <br/>

## Path Parameters
`accountId`: Your account id

## Body (inferred)
```json
{
  "displayName": "...",
  "subEntries": [{ "id": "94b1569506b04f9f8557af611e8c5e47" }],
  "clientVersion": "...",
  "metadata": {
    "gameName": "Fortnite",
    "gamePlatform": "...",
    "gameVersion": "...",
    "productId": "...",
    "eventType": "..."
  }
}
```

Key names are from `composite_body`; the nesting and values are inferred. Sub-entries are mapped to `{ "id" }` (closure of `composite_body`).

---

_Example Response (shape from client)_

```json
{
  "id": "94b1569506b04f9f8557af611e8c5e47"
}
```

`CompositeResponse` has one field; an empty `id` is an error (`the answer has an empty id`). Not sent live (write).
