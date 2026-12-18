## Gallery Service - Media: Save Revision

Saves a trimmed / stickered edit of a clip as a new media entry (`postparty` action `saveEdit`, `postparty::edit::revision_body`). Sent with `Client::post`.

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/:mediaId/clientSideRevision \
Method: POST \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`Content-Type`: application/json <br/>

## Path Parameters
`accountId`: Your account id <br/>
`mediaId`: Id of the original clip

## Body (inferred)
```json
{
  "startTimeMillis": 1000,
  "endTimeMillis": 9000,
  "annotations": [
    {
      "id": "...",
      "x": 0.5,
      "y": 0.5,
      "width": 0.2,
      "height": 0.2,
      "zOrder": 0,
      "rotationDegrees": 0,
      "startTimeMillis": 1000,
      "endTimeMillis": 9000,
      "contentType": "...",
      "content": { "resourceId": "..." }
    }
  ],
  "clientVersion": "..."
}
```

Key names are from `revision_body` and its annotation closure; `x` / `y` are inferred from the matching read side (`RawAnnotation`). Values are placeholders. The shell passes `startMs`, `endMs` and its sticker list (`annotations`).

---

_Example Response (shape from client)_

```json
{
  "newMediaId": "94b1569506b04f9f8557af611e8c5e47"
}
```

`RevisionResponse` has one field; an empty value is an error (`the answer has an empty newMediaId`). Not sent live (write).
