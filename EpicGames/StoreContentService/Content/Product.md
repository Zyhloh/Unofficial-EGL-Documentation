## Store Content Service - Content: Product

Store CMS document for a product slug (`eglv2_lib::api::store_content::fetch_product_content`, parsed by `parse_product_art`). `get_store_product_art` builds `StoreProductArt` (`logoUrl`, `landscapeUrl`, `portraitUrl`, `media`, `releaseDate`, `videoUrl`, `landscapeHeroCopy`) from it. Trailers are media ref ids resolved with [Get Media Ref](../../../EpicGamesStore/GraphQL/GetMediaRef.md). Results are cached in `cache/<env>/product-art-cache.json`.

URL: https://store-content.ak.epicgames.com/api/:locale/content/products/:slug \
Method: GET \
Auth Required: No

## Headers
`Accept-Language`: UI locale <br/>

## Path Parameters
`locale`: e.g. `en-US` <br/>
`slug`: Product slug from [Product Mapping](ProductMapping.md), e.g. `fortnite`

---

A 404 is logged as `Store CMS has no page for slug`. The response is the full store CMS document; keys read by the client include `logoImage`, `backgroundImageUrl`, `portraitBackgroundImageUrl`, `video`, `releaseDate`, `developer`, `gallery` / `galleryImages`, and a video's `recipes` / `sources`.

The art sits under `pages[].data.hero` (`logoImage.src`, `backgroundImageUrl`, `portraitBackgroundImageUrl`) and `pages[].data.carousel.items[].video`. An epic-hosted video carries `recipes`, a JSON string keyed by locale with one entry per recipe (`video-hls`, `video-fmp4`, `video-webm`), each with `outputs` (`contentType`, `key`, `url`) and a `mediaRefId`.

Tested live (December 2026, 0.137) for `en-US` / `fortnite`: `200`, top-level keys `productName`, `namespace`, `_slug`, `_locale`, `pages`, ...
