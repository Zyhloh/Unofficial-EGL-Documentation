## Gallery Service - Media: Delete Media

Deletes one clip (`postparty` action `deleteClip`, `delete_entry`). Edited copies and reels built from it (`editIds`, `reelIds`) are deleted with their own calls; failures are reported as `editsFailed` / `failedReelIds`.

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/:mediaId \
Method: DELETE \
Auth Required: Yes (Bearer EG1 access token)

## Path Parameters
`accountId`: Your account id <br/>
`mediaId`: Clip id

Not sent live (write).
