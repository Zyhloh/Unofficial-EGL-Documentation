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

Not sent live (no clip id available).
