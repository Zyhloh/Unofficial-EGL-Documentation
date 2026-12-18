## Fab - Listings: Get Listing

Added in 0.137. Title, ids and thumbnails of one Fab listing (`FabApi::listing`). Used to name and picture content found by [detection](../../../../Launcher/Fab/Detection.md) (`fab::detect::listing_meta::from_fab`, `Fab.ListingMetaFailed`, `listing metadata from Fab failed: ...`); results are cached in `fab/listing-meta` (`fabCheckedAt`, `fabOk`).

URL: https://www.fab.com/p/egl/listings/:listingUid \
Method: GET \
Auth Required: Yes (Bearer access token)

## Path Parameters
`listingUid`: Fab listing uid (the UUID in `https://www.fab.com/listings/<uid>`)

---

_Example Response (live)_

```json
{
  "assetId": "7e7683d21dd6494ca8cbac7ea1ab6cc2",
  "assetNamespace": "89efe5924d3d467c839449ab6ab52e7f",
  "legacyItemId": null,
  "thumbnails": [
    {
      "id": "c1af0110-003c-4c0d-8d22-b685a653d64d",
      "width": 160,
      "height": 90,
      "size": 9459,
      "url": "https://media.fab.com/image_previews/gallery_images/7edba391-0d43-4d9c-9e5f-59e02fe8894c/c1af0110-003c-4c0d-8d22-b685a653d64d.jpg"
    },
    {
      "id": "86c4aa0c-0db1-4309-a7aa-19351365c973",
      "width": 1280,
      "height": 720,
      "size": 408013,
      "url": "https://media.fab.com/image_previews/gallery_images/7edba391-0d43-4d9c-9e5f-59e02fe8894c/86c4aa0c-0db1-4309-a7aa-19351365c973.jpg"
    }
  ],
  "title": "Project Titan"
}
```

Verified live (`200`; 5 thumbnails 160x90 to 1280x720, shortened here). The launcher reads `title`, `distributionMethod`, `assetId`, `assetNamespace` and `thumbnails[].{url, width}` (`FabListingRef`, `FabListingImage`); `distributionMethod` was not in the live answer. Thumbnails are only fetched from allowed hosts (`listing_meta::is_allowed_thumb_url`; the exact host list is not resolved, `media.fab.com` serves these), downscaled and stored locally.

_Example Response (unknown uid, `404`)_

```json
{
  "detail": "No Listing matches the given query."
}
```
