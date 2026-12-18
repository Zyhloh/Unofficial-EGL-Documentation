## Gallery Service - Media: Delete Media

Deletes one clip (`postparty` action `deleteClip`, `delete_entry`). Edited copies and reels built from it (`editIds`, `reelIds`) are deleted with their own calls; failures are reported as `editsFailed` / `failedReelIds`.

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/:mediaId \
Method: DELETE \
Auth Required: Yes (Bearer EG1 access token)

## Path Parameters
`accountId`: Your account id <br/>
`mediaId`: Clip id

_Example Response (made-up id, 2026-12-18)_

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
