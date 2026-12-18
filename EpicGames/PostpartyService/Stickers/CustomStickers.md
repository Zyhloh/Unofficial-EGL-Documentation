## Postparty Service - Stickers: Custom Stickers

The account's own stickers (`postparty_stickers::list_custom`), fetched together with [Common Stickers](CommonStickers.md).

URL: https://global-postparty.game-social.epicgames.com/v2/stickers/:id/all \
Method: GET \
Auth Required: Yes (`social:postparty:stickers READ`; desktop client EG1 token, see [Common Stickers](CommonStickers.md))

## Path Parameters
`id`: Passed in by the caller of `custom_url`; the account id is inferred. With the caller's account id and a desktop client token the route answers 500 `errors.com.epicgames.server_error` (2026-12-18, account without clips), with a `launcherAppClient2` token 403 `social:postparty:stickers READ`; `/v2/stickers/all` answers 404

---

_Example Response (shape from client)_

```json
{
  "stickers": [
    {
      "id": "...",
      "png": "https://...",
      "width": 256,
      "height": 256
    }
  ]
}
```

`CustomSticker` has 4 fields: `id`, `png`, `width`, `height`.
