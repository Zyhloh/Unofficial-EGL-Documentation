## Fab - Artifacts: Get Manifest

Resolves the download manifest of one Fab artifact (`FabApi::artifact_manifest`, `Fab artifact manifest resolved`). Used for Fab UE downloads into projects / engines / the FabLibrary folder (`fab::ue_download`, when the page's own manifest link fails or expires: `Fab.UeDownload.ManifestEndpointAnswered` / `ManifestEndpointRefused`), and by build confirmation of the [update check](../../../../Launcher/Fab/Updates.md) (`fab::build_confirm::get_manifest`).

URL: https://www.fab.com/e/artifacts/:artifactId/manifest \
Method: POST \
Auth Required: Yes (Bearer access token)

## Path Parameters
`artifactId`: `projectVersions[].artifactId` from [Get Library](../Library/GetLibrary.md)

## Headers
`Content-Type`: application/json <br/>

## Body
```json
{
  "namespace": "89efe5924d3d467c839449ab6ab52e7f",
  "item_id": "7e7683d21dd6494ca8cbac7ea1ab6cc2",
  "platform": "Windows"
}
```

`namespace`: `assetNamespace` from the library <br/>
`item_id`: `assetId` from the library (the `legacyItemId` gives a 500). 0.137 sends `item_id` (`FabManifestRequest`); the server accepts `itemId` too <br/>
`platform`: `Windows` or `Mac`. `fab_ue_platform` passes the OS through only when it is one of those two and sends `Windows` otherwise, so the Linux build asks for Windows builds (`"Linux" is not a valid choice.` is a 400)

---

_Example Response (live, 0.137)_

```json
{
  "downloadInfo": [
    {
      "type": "manifest",
      "assetFormat": "asset-format/game-engine/unreal-engine",
      "artifactId": "Titan_5.9",
      "buildVersion": "5.9.0-61469031+++UE5+Release-5.9-Windows",
      "manifestHash": "51709e43be6f271c453ed3ce63ebb6db4b54b525",
      "metadata": {},
      "distributionPoints": [
        {
          "manifestUrl": "https://egs-cloudfront-chunks.epicgamescdn.com/Builds/Rocket/Automated/Titan/CloudDir/Titan_5.95.9.0-61469031%2B%2B%2BUE5%2BRelease-5.9-Windows.manifest?cf_token=1797607151_d8451acc10be49c72f41d2fc17b344f1fa1483c2",
          "signatureExpiration": "2026-12-18T15:19:11.285Z"
        },
        {
          "manifestUrl": "https://epicgames-download1.akamaized.net/Builds/Rocket/Automated/Titan/CloudDir/Titan_5.95.9.0-61469031%2B%2B%2BUE5%2BRelease-5.9-Windows.manifest?ak_token=exp=1797607151~hmac=cf87d10d2fc7fdc2b4799ab7e4f29701c0c7ef636072bcae12c9b3b374cef282",
          "signatureExpiration": "2026-12-18T15:19:11.285Z"
        },
        {
          "manifestUrl": "https://egdownload.fastly-edge.com/Builds/Rocket/Automated/Titan/CloudDir/Titan_5.95.9.0-61469031%2B%2B%2BUE5%2BRelease-5.9-Windows.manifest?f_token=1797607151_595c06bc66494851d232654229046efc6bac06bc",
          "signatureExpiration": "2026-12-18T15:19:11.285Z"
        }
      ],
      "distributionPointBaseUrls": [
        "https://egdownload.fastly-edge.com/Builds/Rocket/Automated/Titan/CloudDir",
        "https://epicgames-download1.akamaized.net/Builds/Rocket/Automated/Titan/CloudDir",
        "https://egs-cloudfront-chunks.epicgamescdn.com/Builds/Rocket/Automated/Titan/CloudDir"
      ]
    }
  ]
}
```

Re-checked live for 0.137 (`200` with `item_id` and with `itemId`). The manifest and its chunks are the same [Manifest](../../../ArtifactDeliveryService/Builds/Manifest.md) / [Chunk](../../../ArtifactDeliveryService/Builds/Chunk.md) format as game builds; `distributionPointBaseUrls` are the chunk bases. `manifestHash` is the SHA-1 of the manifest file. The signed URLs expire 5 minutes after the request (`signatureExpiration`). The Akamai token here is `exp=<unix>~hmac=<hex>`.

Fields the launcher reads (`FabManifestResponse`, `FabDownloadInfo`, `FabDistributionPoint`): `downloadInfo[].{type, assetFormat, artifactId, buildVersion, manifestHash, distributionPoints[].{manifestUrl, signatureExpiration}, distributionPointBaseUrls}`. Only the first `downloadInfo` entry is used (`Fab manifest response carried more than one downloadInfo entry; V1 assumes exactly one and this path takes the first`). An entry whose `artifactId` differs from the one asked for is dropped (`Fab manifest response answered for another artifact`). A refusal during build confirmation marks the artifact's placements `unavailable` (`Fab refused the manifest of ...; its placements are marked unavailable`).

_Example Response (missing body fields, `400`)_

```json
{
  "detail": {
    "namespace": ["This field is required."],
    "itemId": ["This field is required."],
    "platform": ["This field is required."]
  }
}
```

_Example Response (unsupported platform, `400`)_

```json
{
  "detail": {
    "platform": ["\"Linux\" is not a valid choice."]
  }
}
```
