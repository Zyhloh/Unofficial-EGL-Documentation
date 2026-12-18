## Gallery Service - Media: Get Media

One clip, used by `postparty` action `getClip` (`get_entry`) and to refresh expired media links (`fresh_clip`). Sent with `Client::get` + `bearer_auth` + a timeout.

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/:mediaId \
Method: GET \
Auth Required: Yes (`social:gallery:media:postparty READ`, desktop client EG1 token, see [List Media](ListMedia.md))

## Path Parameters
`accountId`: Your account id <br/>
`mediaId`: Clip id (`valid_clip_id` checks it before the call)

---

_Example Response (shape from client)_: one `Entry` object as in [List Media](ListMedia.md).

_Example Response (made-up id, desktop client token, 2026-12-18)_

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
