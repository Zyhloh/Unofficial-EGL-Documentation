## Gallery Service - Media: Batch Delete

Deletes several clips at once (`postparty` action `deleteClips`, `batch_delete_request`).

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/batchDelete \
Method: POST \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`Content-Type`: application/json <br/>

## Path Parameters
`accountId`: Your account id

## Body
```json
{
  "ids": ["94b1569506b04f9f8557af611e8c5e47"]
}
```

The `ids` key is written inline in `batch_delete_request`; the value is the list of clip ids (`serde_json::to_value(&[&str])`).

---

_Example Response (two made-up ids, 2026-12-18)_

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

Status `400`; the error names the first invalid id. Gallery ids are not 32-hex, 24-hex, UUID or ULID: every one of those answered 400 `Invalid id` (the launcher itself only refuses empty, `.` and `..` ids in `valid_clip_id`). The real id format was not seen (the test account has no clips).
