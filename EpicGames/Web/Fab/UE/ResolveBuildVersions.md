## Fab - UE: Resolve Build Versions

Added in 0.137. Bulk lookup of the current (`Live`) build of Fab / Marketplace UE artifacts for one platform (`FabApi::resolve_build_versions`, `Fab bulk build versions resolved requested=... `). Used by the [update check](../../../../Launcher/Fab/Updates.md): `fab::update_check::answer_from_bulk` for placements in projects / engines and `download::fab_update` for Fab items installed through the launcher (engine plugins, FabLibrary downloads).

URL: https://www.fab.com/p/egl/ue/bulk/resolve-build-versions \
Method: POST \
Auth Required: Yes (Bearer access token)

## Headers
`Content-Type`: application/json <br/>

## Query Parameters
`platform`: `Windows` or `Mac` (required; `Linux` is a 400). The launcher maps the installed platform with `download::fab_update::bulk_platform` (`Windows` / `Win64` / `Win32` -> `Windows`, `Mac` / `MacOS` / `macOS` -> `Mac`) <br/>

## Body
```json
{
  "items": [
    {
      "artifactId": "Titan_5.9",
      "catalogId": "7e7683d21dd6494ca8cbac7ea1ab6cc2",
      "sandboxId": "89efe5924d3d467c839449ab6ab52e7f"
    },
    {
      "artifactId": "QuixelBridge_5.7",
      "catalogId": "1ce536b653df463bb2492f529d832b71",
      "sandboxId": "ue"
    }
  ]
}
```

`artifactId`: artifact (app name) of the installed build <br/>
`catalogId`: catalog item id (`assetId` in [Get Library](../Library/GetLibrary.md)) <br/>
`sandboxId`: namespace (`assetNamespace`) <br/>

---

_Example Response (live)_

```json
{
  "buildVersions": [
    {
      "appName": "Titan_5.9",
      "labelName": "Live",
      "namespace": "89efe5924d3d467c839449ab6ab52e7f",
      "catalogId": "7e7683d21dd6494ca8cbac7ea1ab6cc2",
      "buildVersion": "5.9.0-61469031+++UE5+Release-5.9-Windows"
    },
    {
      "appName": "QuixelBridge_5.7",
      "labelName": "Live",
      "namespace": "ue",
      "catalogId": "1ce536b653df463bb2492f529d832b71",
      "buildVersion": "5.7.0-47537391+++UE5+Release-5.7-2025.0.1-47537391-Windows"
    }
  ]
}
```

Verified live (`200` for `Windows` and `Mac`). The launcher reads `buildVersions[].{appName, labelName, namespace, catalogId, buildVersion}` (`FabBulkResolveResponse`, `FabResolvedBuild`) and compares `buildVersion` with the installed one. An item missing from the answer is `unknown` / `notInResponse`.

_Example Response (one unknown item in the batch, `500`)_

```json
{
  "detail": "Internal error"
}
```

A single item the service cannot resolve fails the whole batch with a 500. The launcher handles this by splitting the batch (`Fab bulk resolve answered a server error; splitting the batch`) until the failing item is alone (`Fab bulk resolve: one item fails on its own; marking it unknown`), within a call budget (`Fab bulk resolve hit its call budget; the remaining items count as failed`). A refusal keeps that platform unchecked (`Fab bulk resolve refused; this platform stays unchecked`). Batch size and call budget are not resolved statically.

_Example Response (missing `platform`, `400`)_

```json
{
  "detail": {
    "platform": ["This field is required."]
  }
}
```
