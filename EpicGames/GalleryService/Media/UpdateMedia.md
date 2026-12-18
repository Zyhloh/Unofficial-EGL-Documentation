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

Not sent live (write).
