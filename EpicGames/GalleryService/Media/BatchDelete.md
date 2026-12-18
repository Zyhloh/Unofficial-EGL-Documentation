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

The `ids` key is written inline in `batch_delete_request`; the value is the list of clip ids (`serde_json::to_value(&[&str])`). Not sent live (write).
