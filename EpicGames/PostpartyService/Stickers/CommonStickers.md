## Postparty Service - Stickers: Common Stickers

Stickers offered in the clip editor (`postparty` action `listStickers`, `postparty_stickers::list_common`). Fetched together with [Custom Stickers](CustomStickers.md); the launcher merges and orders them (`order_stickers`) and downloads the images itself.

URL: https://global-postparty.game-social.epicgames.com/v2/stickers/list \
Method: GET \
Auth Required: Yes (`social:postparty:stickers READ`; an EG1 token of the launcher's desktop client `c85f4c6238b04d3399bc0080e83b83fd` has it, a `launcherAppClient2` token does not)

---

_Example Response (shortened, 70 stickers on 2026-12-18)_

```json
{
  "stickers": [
    {
      "id": "1HP.png",
      "url": "https://postparty-cdn-prod.game-social.epicgames.com/stickers/1HP.png",
      "width": 800,
      "height": 800
    },
    {
      "id": "BattleBus.png",
      "url": "https://postparty-cdn-prod.game-social.epicgames.com/stickers/BattleBus.png",
      "width": 800,
      "height": 800,
      "gameSpecific": { "gameName": "Fortnite" }
    }
  ]
}
```

`gameSpecific` is only present on game stickers. The client struct also knows `png` and `clipId`; neither was served.

_Example Response (`launcherAppClient2` token: the permission is only granted to the launcher's desktop client)_

```json
{
  "messageVars": ["social:postparty:stickers", "READ"],
  "errorMessage": "Sorry your login does not posses the permissions 'social:postparty:stickers READ' needed to perform the requested operation",
  "errorCode": "errors.com.epicgames.common.missing_permission",
  "numericErrorCode": 1023,
  "responseStatus": 403,
  "intent": "prod",
  "originatingService": "postparty-service"
}
```

The launcher hands the shell `{ resourceId, src, width, height, source }` per sticker, `source` one of `game` (stickers for this clip's game), `otherGame`, `common`, `custom`.
