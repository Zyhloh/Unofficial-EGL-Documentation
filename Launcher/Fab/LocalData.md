# Fab local data

Paths are relative to the launcher data dir (Windows `%LOCALAPPDATA%\com.epicgames.eglv2`, Linux `~/.local/share/com.epicgames.eglv2`). Folder joins built from string pieces are inferred where marked. On the test machine only an empty `fab/` and `ue/custom-engines.json` existed, so the shapes below come from the serde structs.

| File | Added | Content |
| --- | --- | --- |
| `fab.jsonl` (+ `.prev`, `.tmp`) | 0.115 | FabLibrary log (`fab-library` crate): one `ListingRecord` per listing, tombstones `{ uid, writtenAt }` on removal. Replaced `fab/library.json`, which `fab_migration` converts at startup and keeps if the log cannot be written |
| `fab/placements.jsonl` (+ `.prev`, `.tmp`) | 0.137 | [Placements](Placements.md) ledger |
| `fab/detect-cache/library-walk.json` | 0.137 | Saved library walk for [Detection](Detection.md) and the provenance backfill (join of `fab`, `detect-cache`, `library-walk.json` inferred) |
| `fab/detect-cache/<target>.json` | 0.137 | Per-target detection cache |
| `fab/listing-meta` | 0.137 | Listing titles / thumbnails for detected items |
| `fab-settings.json` | 0.115 | `FabSettings` |
| `project-locations.json`, `project-state.json` | 0.115 | Registered project folders (`{ path, addedAt }`) and per-project state (`ProjectStateEntry { projectDir, launchedAt, savedAt, contentAt, sizeBytes, stale }`) |
| `ue/custom-engines.json` | 0.115 | Custom / source engines (`CustomEngineDto { path, name, version, sizeBytes, source: discovered / manual, dismissed, built, changelist, installedBuild, branch, folderMissing, buildType }`) |

## `fab.jsonl` record

```json
{
  "uid": "c05aac82-4c1a-4e42-96b3-be668dc40fca",
  "title": "Project Titan",
  "listing_type": "tutorials-and-examples",
  "category": "tools",
  "namespace": "89efe5924d3d467c839449ab6ab52e7f",
  "thumbnail_url": "https://media.fab.com/image_previews/...",
  "distribution_method": "complete_project",
  "compatibility": null,
  "raw_json": "{...}",
  "downloads": [
    {
      "format": "unreal-engine",
      "quality": null,
      "is_converted": false,
      "platform_included": "Windows",
      "path": "/home/user/FabLibrary/Project Titan",
      "cache_size": 734003200,
      "downloaded_at": 1797607151,
      "complete": true,
      "artifact_id": "Titan_5.9",
      "build_version": "5.9.0-61469031+++UE5+Release-5.9-Windows",
      "build_compatibility": ["UE_5.9"]
    }
  ],
  "accounts": ["94b1569506b04f9f8557af611e8c5e47"],
  "writtenAt": 1797607151000
}
```

_Field names from `fab_library::types::{ListingRecord, LocalListing, DownloadMeta}`; values inferred._ `complete: false` with a folder on disk is what [Leftovers](Leftovers.md) offers to remove.

## `fab-settings.json`

```json
{
  "downloadLocation": "/home/user/FabLibrary",
  "preferredFormat": "unreal-engine",
  "preferredQuality": "high",
  "targetPlatform": "Windows",
  "downloadAdditionalFiles": false,
  "pluginOverrides": {
    "blender": { "customSocketPort": 28889, "customExportLocation": null }
  },
  "exportLocation": null,
  "exportSocketPort": null
}
```

_Field names from `fab::settings::{FabSettings, FabPluginOverride}`; values inferred._ The page sees it in lowercase wire form (`FabSettingsWire`, see [Bridge](Bridge.md)). "Remove launcher data" keeps only the download location when asked to keep Fab content (`Kept Fab settings trimmed to the download location`).

## Previous launcher

- `FabLibrary/listings_v1.db` under the old FabLibrary folder: SQLite index of the previous launcher's Fab plugin (tables `catalog`, `format`, `download_meta`, `listing_acquisition`, `local_listing`, `tag`). `fab_import` copies it to a temp file, reads it and appends the listings to `fab.jsonl` (`Read the previous launcher's Fab index downloads=...`, `V1 Fab import complete skipped=...`).
- The old launcher's `VaultCacheDirectories` (vault cache) manifests are swept (`fab_import::manifest_sweep`) and linked to library listings through the library walk (`fab_import::online_link`; `Could not read the Fab library to link legacy Marketplace manifests; they stay unlinked`). Their chunks can be adopted for downloads.
- Detection reads the same manifests (`fab::detect::v1`) to recognise packs in projects.
- `%PROGRAMDATA%\Epic\UnrealEngineLauncher\LauncherInstalled.dat` registers v1 engines as targets (see [Local Data](../LocalData.md)).

`kept-by-uninstall.json` (`keptGames`) in the same string table belongs to the library / uninstall area (kept game installs), not to Fab.
