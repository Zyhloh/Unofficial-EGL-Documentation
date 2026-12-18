## Fab - Library: Get Library

Paged Fab library of the account (UE assets, plugins and engine-tied items). Walked by `eglv2_lib::api::fab` (`collect_fab_library`, `Fab.LibraryPageReceived`, `Fab.LibraryWalkCompleted`, `Fab.LibraryPageCapReached`, `Fab.LibraryCursorRepeated`) for the Library tab, for Fab install updates (`download::fab_update`), for the [update check](../../../../Launcher/Fab/Updates.md) on Linux, for [detection](../../../../Launcher/Fab/Detection.md) and for linking previous-launcher Fab content (`fab_import::online_link`).

URL: https://www.fab.com/e/accounts/:accountId/ue/library \
Method: GET \
Auth Required: Yes (Bearer access token)

## Headers
`Accept-Language`: UI language subtag (`eglv2_lib::api::fab::accept_language`, falls back to `en`) <br/>

## Path Parameters
`accountId`: The account id

## Query Parameters
`count`: Page size. The launcher clamps it to 10..1000 (`clamp_library_page_size`); `collect_fab_library` (update checks, detection) asks for `100` and stops after 1000 pages (`Fab.LibraryPageCapReached`, partial library) <br/>
`cursor`: `cursors.next` of the previous page <br/>

---

_Example Response (live, 0.137, shortened)_

```json
{
  "cursors": {
    "next": null
  },
  "results": [
    {
      "assetId": "7e7683d21dd6494ca8cbac7ea1ab6cc2",
      "assetNamespace": "89efe5924d3d467c839449ab6ab52e7f",
      "categories": [
        { "id": "411b0860-d182-4b80-8184-a6c0b970c929", "name": "Tools" }
      ],
      "description": "<p><span>In March 2024, Epic Games unveiled <em>Project Titan</em>, ...",
      "listingType": "Tutorials & Examples",
      "seller": "Epic Games",
      "distributionMethod": "COMPLETE_PROJECT",
      "images": [
        {
          "md5": null,
          "type": "Featured",
          "url": "https://media.fab.com/image_previews/gallery_images/eaa6ffeb-5a08-4288-8e5a-5c295b8b44d4/ab775e16-9c88-4e34-96e6-fbf887c33a93.jpg",
          "width": "1280",
          "height": "720",
          "uploadedDate": "2025-06-03T13:40:48.348491Z"
        }
      ],
      "projectVersions": [
        {
          "artifactId": "Titan_5.9",
          "engineVersions": ["UE_5.9"],
          "targetPlatforms": ["Windows", "Mac"],
          "buildVersions": [
            { "buildVersion": "5.9.0-61469031+++UE5+Release-5.9-Windows", "platform": "Windows" }
          ]
        }
      ],
      "source": "fab",
      "title": "Project Titan",
      "url": "https://www.fab.com/listings/c05aac82-4c1a-4e42-96b3-be668dc40fca",
      "customAttributes": [
        { "ListingIdentifier": "c05aac82-4c1a-4e42-96b3-be668dc40fca" }
      ],
      "legacyItemId": null
    },
    {
      "assetId": "1ce536b653df463bb2492f529d832b71",
      "assetNamespace": "ue",
      "listingType": "Legacy",
      "seller": null,
      "distributionMethod": "CODE_PLUGIN",
      "projectVersions": [
        {
          "artifactId": "QuixelBridge_5.7",
          "engineVersions": ["UE_5.7"],
          "targetPlatforms": ["Windows", "Mac"],
          "buildVersions": [
            { "buildVersion": "5.7.0-47537391+++UE5+Release-5.7-2025.0.1-47537391-Windows", "platform": "Windows" }
          ]
        }
      ],
      "source": "uem",
      "title": "Quixel Bridge",
      "url": "",
      "customAttributes": [
        { "AutoInstallWithEngine": "true" }
      ]
    }
  ]
}
```

Works with the launcher's normal access token. Re-checked live for 0.137 (`200`).

`cursors.next` is `null` on the last page. In 0.115 it was base64 of per-source offsets (`emp=2&fab=2&ues=1`); it is now base64 of `<ISO timestamp>|<uuid>` (for example `2024-12-12T04:41:59.214843+00:00|5e365a71-...`). Treat it as opaque.

Fields the launcher deserializes (`FabLibraryPage`, `FabAsset`, `FabProjectVersion`, `FabBuildVersion`): `cursors.next`, `results[].title`, `distributionMethod`, `assetId` (alias `assetID`), `assetNamespace`, `source`, `projectVersions[]` (`artifactId` / alias `artifactID`, `engineVersions`, `targetPlatforms`, `buildVersions[].{buildVersion, platform}`), `url`, `legacyItemId`. The rest is ignored by the Rust side.

Values seen: `source` `fab` (Fab listing, has `url` and `customAttributes[].ListingIdentifier` = listing uid) and `uem` (Marketplace-era engine content: engines, Quixel Bridge, Fab UE Plugin, `AutoInstallWithEngine`); `listingType` `Legacy`, `3D`, `Tutorials & Examples`; `distributionMethod` `ASSET_PACK`, `CODE_PLUGIN`, `COMPLETE_PROJECT`, `ENGINE`. Unreal Engine versions the account owns also appear here (`listingType` `Legacy`, `distributionMethod` `ENGINE`, `source` `uem`, `artifactId` e.g. `UE_4.27Chaos`). `89efe5924d3d467c839449ab6ab52e7f` is the namespace of Fab assets; Marketplace-era plugins use `ue`. The listing uid the launcher keys everything on is taken from `url` (`https://www.fab.com/listings/<uid>`, `download::fab_update::listing_uid_from_url`).
