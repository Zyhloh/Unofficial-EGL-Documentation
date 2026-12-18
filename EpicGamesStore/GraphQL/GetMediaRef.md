## Epic Games Store - GraphQL: Get Media Ref

Resolves a store trailer media ref id to video URLs. Used by `get_store_product_art` for library hero trailers (`eglv2_lib::api::store_content::fetch_media_ref_video`). The ids come from the `mediaRefId` entries of a video's `recipes` JSON string in the [Product](../../EpicGames/StoreContentService/Content/Product.md) document.

URL: https://store.epicgames.com/graphql \
Method: POST \
Auth Required: No

## Headers
`Content-Type`: application/json <br/>
`User-Agent`: EpicGamesLauncher/2 (+https://store.epicgames.com) <br/>

## Body
```json
{
  "query": "query getVideo($mediaRefId: String!) { Media { getMediaRef(mediaRefId: $mediaRefId) { outputs { url key contentType } } } }",
  "variables": {
    "mediaRefId": "94b1569506b04f9f8557af611e8c5e47"
  }
}
```

---

_Example Response (shortened, 2 of 6 outputs)_

```json
{
  "data": {
    "Media": {
      "getMediaRef": {
        "outputs": [
          {
            "url": "https://media-cdn.epicgames.com/fe03a4ad2573459b9b4ff806f4b26171/fe03a4ad2573459b9b4ff806f4b26171-high_v4.m3u8",
            "key": "high",
            "contentType": "application/x-mpegURL"
          },
          {
            "url": "https://media-cdn.epicgames.com/fe03a4ad2573459b9b4ff806f4b26171/fe03a4ad2573459b9b4ff806f4b26171.m3u8",
            "key": "manifest",
            "contentType": "application/x-mpegURL"
          }
        ]
      }
    }
  }
}
```

Keys returned for an HLS ref: `audio`, `high`, `medium`, `low`, `thumbnail`, `manifest`. Tested live (December 2026, 0.137): `200`.

The client reads `/data/Media/getMediaRef/outputs`; an empty list is `Media ref returned no outputs`.
