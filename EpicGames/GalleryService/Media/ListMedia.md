## Gallery Service - Media: List Media

Lists the account's clips for the Clips page (`postparty` action `listClips`, `postparty_gallery::list`). The trailing `/` is part of the path (the URL builder pushes an empty last segment).

URL: https://gallery-service-prod.social.live.on.epicgames.com/api/v1/postparty/gallery/:accountId/media/ \
Method: GET \
Auth Required: Yes (`social:gallery:media:postparty READ`; an EG1 token of the launcher's desktop client `c85f4c6238b04d3399bc0080e83b83fd` has it, a `launcherAppClient2` token does not)

## Path Parameters
`accountId`: Your account id

## Query Parameters
`type`: `Simple` (recorded clips) and/or `Composite` (highlight reels); may be sent twice <br/>
`limit`: Page size <br/>
`lastSeen`: Cursor, the id of the last entry of the previous page (must be a valid id: `lastSeen=00000000000000000000000000000000` answers 400 `Invalid id`) <br/>
`favorite`: `true`, only with the favorites filter <br/>
`viewed`: `false`, only with the unseen filter <br/>
`metadata.productId`: Filter by game <br/>

`list_url` appends `type`, `limit`, `lastSeen`, `favorite`, `viewed`, `metadata.productId` in that order; which ones depends on `ClipsQuery` (`favorite`, `unseen`, `product_id`, `reels`) and the page cursor:

| Filter | Parameters |
| --- | --- |
| none | `type=Simple&type=Composite` |
| `unseen` | `type=Simple&viewed=false` |
| `reels` | `type=Composite` |
| `favorite` | adds `favorite=true` |
| `product_id` | adds `metadata.productId=<id>` |

`type=Simple` is sent unless `reels`; `type=Composite` is sent when `reels` or not `unseen`. `limit` is always sent, `lastSeen` only with a cursor. The shell sets `productId` only when Rocket League alone is picked (`e6bcca5b37d0457ca881aec508205542`); a Fortnite-only pick is filtered in the shell. `urls` (next to `true` in the string run) is not used by `list_url`. All the combinations above answer 200 with a desktop client token (2026-12-18); `type=Bogus` answers 400 `Invalid value provided for type parameter`.

---

_Example Response (shape from client)_

```json
{
  "entries": [
    {
      "id": "94b1569506b04f9f8557af611e8c5e47",
      "type": "Simple",
      "status": "Completed",
      "media": [
        { "key": "thumbnail", "url": "https://...", "jwt": "<jwt>" },
        { "key": "sharing_clip", "url": "https://...", "jwt": "<jwt>" }
      ],
      "createdAt": "2026-12-18T12:00:00.000Z",
      "expiresAt": "2027-01-17T12:00:00.000Z",
      "viewed": false,
      "deleted": false,
      "favorite": false,
      "metadata": {
        "gamePlatform": "...",
        "gameVersion": "...",
        "productId": "...",
        "app_storyId": "...",
        "clip_event_type": "...",
        "app_islandCode": "..."
      },
      "editMetadata": null,
      "subEntries": []
    }
  ]
}
```

Field names from `EntriesResponse`, `Entry` (12 fields), `Media` and `Metadata`; values and the timestamp format are placeholders. `editMetadata` is set on edited copies (`originId`, `startTimeMillis`, `endTimeMillis`, `annotations`), `subEntries` (`[{ "id" }]`) lists the clips inside a `Composite`. The `jwt` of a media item is checked for `exp` (`clips::jwt_exp`) and goes into the signed download URL (`clips::signed_url`, inferred). `media[].key` values `thumbnail` and `sharing_clip` are from `entry_dto` / `origin_video`.

| `status` | Clips page state |
| --- | --- |
| `Initialized`, `Queued`, `Processing`, `PendingModeration` | `processing` |
| `Completed` | `ready` |
| `Blocked`, `Error` | not listed as playable (inferred) |

_Example Response (desktop client token, account without clips, 2026-12-18)_

```json
{
  "entries": []
}
```

_Example Response (`launcherAppClient2` token)_

```json
{
  "messageVars": ["social:gallery:media:postparty", "READ"],
  "errorMessage": "Sorry your login does not posses the permissions 'social:gallery:media:postparty READ' needed to perform the requested operation",
  "errorCode": "errors.com.epicgames.common.missing_permission",
  "numericErrorCode": 1023,
  "responseStatus": 403,
  "intent": "prod",
  "originatingService": "gallery-api-prod"
}
```
