## Gallery Service - Media: Update Media

Sets favorite / viewed or removes the expiry of a clip (`postparty` actions `updateClip`, `reportViewed`). Built with `Client::patch` + `bearer_auth` + `json(ClipUpdate)` + `update_timeout`.

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/:mediaId \
Method: PATCH \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`Content-Type`: application/json <br/>

## Path Parameters
`accountId`: Your account id <br/>
`mediaId`: Clip id

## Body
```json
{
  "favorite": true,
  "viewed": true,
  "removeExpiration": true
}
```

Field names from `ClipUpdate`. The shell sends `null` for fields it does not change; whether `null` fields are skipped in the JSON is not recovered. Opening a clip sends `viewed: true, removeExpiration: true`.

_Example Response (made-up id, both a full body and one with `null` fields, 2026-12-18)_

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

Status `400`; the id is checked before the body, so the success answer and the `null` handling were not captured (the test account has no clips). Gallery ids are not 32-hex, 24-hex, UUID or ULID: every one of those answered 400 `Invalid id` (the launcher itself only refuses empty, `.` and `..` ids in `valid_clip_id`). The real id format was not seen (the test account has no clips).
