## Postparty Service - Stickers: Custom Stickers

Custom stickers for one clip (`postparty_stickers::list_custom`), fetched together with [Common Stickers](CommonStickers.md). A failure here does not fail the list: `sticker_lists` returns the common list with the custom result as a separate `Result`.

URL: https://global-postparty.game-social.epicgames.com/v2/stickers/:id/all \
Method: GET \
Auth Required: Yes (`social:postparty:stickers READ`; desktop client EG1 token, see [Common Stickers](CommonStickers.md))

## Path Parameters
`id`: Clip id: the `originId` the shell sends with `listStickers` (the original clip of the one being edited). `sticker_lists` checks it with `check_clip_id` and passes the same string to `custom_url`

A random 32-hex id and the account id both answer 500 `errors.com.epicgames.server_error` with a desktop client token (2026-12-18, account without clips and without the Clips entitlement, so no real clip id could be tried); a `launcherAppClient2` token gets 403 `social:postparty:stickers READ`. `/v2/stickers/all` answers 404.

---

_Example Response (shape from client, not captured)_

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
