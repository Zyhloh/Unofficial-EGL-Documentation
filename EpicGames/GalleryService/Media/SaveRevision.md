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

## Body
```json
{
  "annotations": [
    {
      "content": { "resourceId": "BattleBus.png" },
      "contentType": "resource",
      "endTimeMillis": 9000,
      "height": 200,
      "id": "...",
      "rotationDegrees": 15.0,
      "startTimeMillis": 1000,
      "width": 200,
      "x": 640,
      "y": 360,
      "zOrder": 0
    }
  ],
  "clientVersion": "egl-v2-clips-0.137.0+gee72a20",
  "endTimeMillis": 9000,
  "startTimeMillis": 1000
}
```

Built as a `serde_json` map (keys come out sorted). `startTimeMillis` / `endTimeMillis` are the trim points, rounded to whole milliseconds (`u64`). Per annotation (`revision_body::{closure#1}`): `x`, `y`, `width`, `height`, `startTimeMillis`, `endTimeMillis` are rounded to integers (`i64`, saturating), `rotationDegrees` is a float passed through `geometry::normalize_degrees`, `zOrder` is the annotation's index in the list handed to `revision_body` (not the shell's own `zOrder` value), `contentType` is always `resource` and `content.resourceId` is the shell annotation's `resourceId` (sticker). The shell annotation (`clips::Annotation`) has `id`, `resourceId`, `x`, `y`, `width`, `height`, `zOrder`, `rotationDegrees`, `startMs`, `endMs`. `clientVersion` is `egl-v2-clips-` + the launcher version (`postparty::edit::client_version`, `format!("egl-v2-clips-{}", version)`). The shell passes `startMs`, `endMs` and `annotations`. Values are placeholders.

---

_Example Response (shape from client)_

```json
{
  "newMediaId": "94b1569506b04f9f8557af611e8c5e47"
}
```

`RevisionResponse` has one field; an empty value is an error (`the answer has an empty newMediaId`). The success answer was not captured (no clip).

_Example Response (made-up clip id, body as above, 2026-12-18)_

```json
{
  "messageVars": [],
  "errorMessage": "Invalid id: c1797a8b1dbe45ca8e09b26d2111cae4",
  "errorCode": "errors.com.epicgames.validation.validation_failed",
  "correlationId": "Zjk2NGY4YWUwNGZmNDEwYW",
  "numericErrorCode": 1040,
  "responseStatus": 400,
  "intent": "prod",
  "originatingService": "gallery-api-prod"
}
```

Status `400`. Gallery ids are not 32-hex, 24-hex, UUID or ULID: every one of those answered 400 `Invalid id` (the launcher itself only refuses empty, `.` and `..` ids in `valid_clip_id`). The real id format was not seen (the test account has no clips).
