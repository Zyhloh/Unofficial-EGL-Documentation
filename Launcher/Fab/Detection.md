# Fab detection

Added in 0.137 (`eglv2_lib::fab::detect`). Scans Unreal projects and engines for Fab content the launcher did not place (bought and added by the old launcher, the Fab UE plugin, or by hand), attributes it to owned listings, and offers to adopt it as a [placement](Placements.md). Driven by `fab_detect_scan`; the 0.137 frontend has a binding (`commands.fabDetectScan`) but no caller.

## Command

`fab_detect_scan({ action })`, `action` (`FabDetectAction`): `start`, `ensure`, `cancel`, `status`. `ensure` starting a scan only when targets are unscanned (`start_unscanned`) is inferred from the function names. Returns `FabDetectSnapshot`:

```json
{
  "state": "done",
  "progress": { "scannedProjects": 3, "totalProjects": 3, "scannedFiles": 18240 },
  "items": [
    {
      "id": "pack:c05aac82:/home/user/Documents/Unreal Projects/Demo",
      "kind": "pack",
      "listingUid": "c05aac82-4c1a-4e42-96b3-be668dc40fca",
      "uid8": "c05aac82",
      "title": "Project Titan",
      "thumbnailUrl": "https://media.fab.com/image_previews/...",
      "fabUrl": "https://www.fab.com/listings/c05aac82-4c1a-4e42-96b3-be668dc40fca",
      "target": { "kind": "project", "path": "/home/user/Documents/Unreal Projects/Demo" },
      "evidence": {
        "source": "v1Manifest",
        "samplePath": "Content/Titan/Maps/Main.umap",
        "assetCount": 412,
        "rootPath": "/home/user/Documents/Unreal Projects/Demo/Content/Titan",
        "bytes": 734003200
      },
      "adoptable": true,
      "adopted": false
    }
  ],
  "lastFinishedAt": 1797607151000,
  "durationMs": 5321
}
```

_Shape from the `FabDetectSnapshot` / `FabDetectedItem` / `FabDetectedEvidence` serializers; values (id format, `evidence.source` value) inferred._ `state`: `running`, `done`, `cancelled`, `failed`. `kind` (`FabDetectedKind`): `plugin`, `import3D`, `pack`.

## Scan

1. Targets: the known projects and engines (`discover_targets`).
2. Owned listings: one walk of [Get Library](../../EpicGames/Web/Fab/Library/GetLibrary.md) per account, remembered in `fab/detect-cache/library-walk.json` (`SavedWalk { version, account, walkedAt, listings, unresolved }`, each listing `{ uid, title, thumbnailUrl, catalogId, namespace, artifactIds, legacyItemId }`) and reused while recent (`recent_library_walk`). Without it, content is found but stays unattributed (`detection runs without the Fab library, owned content it never placed stays unattributed`).
3. Each target is walked (`walk_tree`), skipping folders named `intermediate`, `node_modules`, `__externalactors__`, `__externalobjects__` (stored lowercase, so compared case-insensitively, inferred). Evidence it looks for, from the string pool of `fab/detect/scan.rs` (mapping to kinds inferred):
   - `.uplugin` descriptors under `Plugins` / `Engine/Plugins/Marketplace` / `Engine/Plugins/Fab` (`plugin`).
   - The editor config section `[/Script/Fab.FabLocalAssets]` key `PathsListingID` under `Saved/Config/WindowsEditor|MacEditor|LinuxEditor` (written by the Fab UE plugin; `editor PathsListingID in ...`).
   - `assetImportData` source paths in `.uasset` packages (`import3D`).
   - Package sets under `/Game` / `Content` matched against the file lists of the previous launcher's vault-cache manifests and of artifact manifests (`match_pack`, `fab::artifact_match`, `fab::detect::v1`, `pack`), with a Megascans special case (`is_megascans`).
4. Per-target results are cached in `fab/detect-cache/<target key>.json` (`ProjectCache { version, root, files }`, each file `{ s, m, f }`; size / mtime / finding is inferred), so a rescan rereads only changed files (`detection cache did not parse, rescanning the target in full`).
5. Titles and thumbnails come from the library walk, [Get Listing](../../EpicGames/Web/Fab/Listings/GetListing.md) or a thumbnail embedded in a nearby `.uasset` (`ThumbSource` `fab` / `uasset`), cached in `fab/listing-meta` (`Index { version, entries }`, entry `{ title, thumb, rev, fabCheckedAt, fabOk, uassetTried }`).

## Actions

Through `fab_placement_action({ action })` (`FabPlacementAction`, tagged on `action`):

| `action` | Fields | Effect |
| --- | --- | --- |
| `adoptDetected` | `detectedId`, `target` | Record a placement with `origin: "detected"` (`Fab.DetectAdopted`, `detected item adopted into ...`) |
| `revealDetected` | `detectedId` | Open the item's folder (`Fab.DetectedRevealed`) |
| `describeDetected` | `detectedId` | Resolve title / thumbnail; emits `fab://listing-described` (inferred) |
| `update` | `placementId` | [Update](Updates.md) a placement (only engine plugins in 0.137) |
| `remove` | `placementId` | [Remove](Placements.md#removal) a placement |

Which fields each variant takes is partly inferred: the deserializer has one field set `placementId` and one `detectedId` / `target`.
