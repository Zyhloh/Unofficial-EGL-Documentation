# Fab placements

Added in 0.137. A placement is one Fab build the launcher put somewhere: an asset pack or complete project in a project, a code plugin in a project or engine, a file export to a DCC app, or a download into the FabLibrary folder. Placements are what the content view lists per target, what the [update check](Updates.md) checks and what "Remove" deletes. Code: `eglv2_lib::fab::placements` over the `fab-placements` crate.

## Ledger

`<data dir>/fab/placements.jsonl` (Linux: `~/.local/share/com.epicgames.eglv2/fab/placements.jsonl`), with `placements.jsonl.prev` (backup) and `placements.jsonl.tmp` (write temp). It is an append-only JSON-lines transaction log (`jsonl_txlog`, like `installations.jsonl` and `fab.jsonl`); the newest line per `id` wins (`newest_first`). Line kinds (`fab_placements::Line` is an untagged enum of the first two; removals are `jsonl_txlog` tombstones, `Entry::to_line`):

| Line | Shape |
| --- | --- |
| Header | `{ "version", "writtenAt", "entries" }`, written when the file is created or rewritten (`header_line_bytes`, `Log::rewrite`) |
| Full record | `PlacementRecord` (below) |
| Amendment | `{ "id", "writtenAt", ...changed fields }` (the changed fields are a flattened map, e.g. `buildVersion` or `buildCheck`) |
| Removal | `{ "id", "deleted": true, "writtenAt" }` |

Timestamps are RFC 3339 UTC to the second (`jsonl_txlog::now_stamp`, `to_rfc3339_opts(Secs, true)`, e.g. `2026-12-18T09:35:12Z`). `PlacementsDb::record` sets `installedAt` and `writtenAt` from the same stamp and uses the caller's `id` if given (engine plugin placements: `engine-plugin:<app id>`, which `update` strips), otherwise a new hyphenated lowercase UUID v4. The log is compacted at startup (`Could not compact the Fab placements log at startup`). Recovery events: `FabPlacements-UsedBackup`, `-UsedTornBackup`, `-TornTail`, `-Reset`. If it cannot be opened the session runs from memory (`Failed to open the Fab placements log; using in-memory fallback (no persistence this session)`). Lines a newer launcher wrote are kept unread (`Kept ... Fab placement records a newer launcher wrote, unread and unchanged`).

_Record (shape from `fab_placements::PlacementRecord`)_

```json
{
  "id": "5f0b6c1e-2a8d-4c7e-9b3a-1d2c4e6f8a0b",
  "writtenAt": "2026-12-18T09:35:12Z",
  "accountId": "94b1569506b04f9f8557af611e8c5e47",
  "listingUid": "c05aac82-4c1a-4e42-96b3-be668dc40fca",
  "assetFormat": "unreal-engine",
  "fileId": null,
  "artifactId": "Titan_5.9",
  "buildVersion": "5.9.0-61469031+++UE5+Release-5.9-Windows",
  "catalogId": "7e7683d21dd6494ca8cbac7ea1ab6cc2",
  "sandboxId": "89efe5924d3d467c839449ab6ab52e7f",
  "kind": "completeProject",
  "target": { "kind": "project", "path": "/home/user/Documents/Unreal Projects/Titan", "engineInstallationId": null },
  "root": "/home/user/Documents/Unreal Projects/Titan",
  "files": [
    { "path": "Content/Titan/Maps/Main.umap", "bytes": 1048576 }
  ],
  "installedAt": "2026-12-18T09:35:12Z",
  "title": "Project Titan",
  "thumbnailUrl": "https://media.fab.com/image_previews/...",
  "origin": "detected",
  "buildCheck": { "artifactId": "Titan_5.9", "latest": "5.9.0-61469031+++UE5+Release-5.9-Windows", "result": "differs", "at": "2026-12-18T09:40:02Z" }
}
```

Field names are from the serde structs; values other than `id` / `writtenAt` / `installedAt`, the format of `buildCheck.at` and whether `files[].path` is relative to `root` are inferred. `origin` is `detected` for content adopted from [Detection](Detection.md) and absent otherwise (inferred).

| Enum | Values |
| --- | --- |
| `kind` (`PlacementKind`) | `codePlugin`, `export`, `completeProject`, `model3d`, `assetPack` (the IPC form `FabPlacementKind` spells `model3D`) |
| `target.kind` (`TargetKind`) | `engine`, `dcc`, `project` (IPC `FabTargetKind` adds `library`) |
| `buildCheck.result` | `differs`, `unavailable`, `unrecognised`, `older` |

## Writers

`record_placement` is called after: an Add to project deploy (`fab_ue_add_to_project`, deferred deploys), a code plugin install into a project (`install_staged_plugin_into_project_recorded`), an engine plugin install (`record_engine_plugin_provenance`), a FabLibrary UE download (`run_ue_download`) or blob download (`start_blob_download`), a DCC export reply (`ensure_export_listener`, `export_replied`), and adopting a detected item (`fab_placement_action` `adoptDetected`). If another placement already wrote some of the same files, `Fab.PlacementOverwroteFiles` is logged and the files are tracked as shared. Build bookkeeping writes amendments: `build_backfill` fills a missing `buildVersion`, `build_confirm` writes `buildCheck` ([Updates](Updates.md)).

## Reading

`fab_placements_for_target({ target })` returns `FabTargetContent`:

```json
{
  "target": { "kind": "project", "path": "/home/user/Documents/Unreal Projects/Titan", "engineInstallationId": null },
  "placements": [
    {
      "id": "5f0b6c1e-2a8d-4c7e-9b3a-1d2c4e6f8a0b",
      "listingUid": "c05aac82-4c1a-4e42-96b3-be668dc40fca",
      "assetFormat": "unreal-engine",
      "fileId": null,
      "artifactId": "Titan_5.9",
      "buildVersion": "5.9.0-61469031+++UE5+Release-5.9-Windows",
      "catalogId": "7e7683d21dd6494ca8cbac7ea1ab6cc2",
      "sandboxId": "89efe5924d3d467c839449ab6ab52e7f",
      "kind": "completeProject",
      "target": { "kind": "project", "path": "/home/user/Documents/Unreal Projects/Titan", "engineInstallationId": null },
      "files": { "count": 1532, "totalBytes": 734003200, "root": "/home/user/Documents/Unreal Projects/Titan" },
      "installedAt": "2026-12-18T09:35:12Z",
      "accountId": "94b1569506b04f9f8557af611e8c5e47",
      "title": "Project Titan",
      "thumbnailUrl": "https://media.fab.com/image_previews/...",
      "fabUrl": "https://www.fab.com/listings/c05aac82-4c1a-4e42-96b3-be668dc40fca",
      "origin": null,
      "state": "installed",
      "update": { "status": "upToDate", "checkedAt": "2026-12-18T09:40:02Z" }
    }
  ],
  "detected": [],
  "updatesCheckedAt": "2026-12-18T09:40:02Z"
}
```

_Shape from `FabTargetContent` / `FabPlacement` / `FabPlacementFiles` / `FabUpdateStatus` serializers; values inferred._ `state` (`FabPlacementState`) is `installed`, `missing` (files gone from disk, `state_on_disk`) or `updating`. `update` (`FabUpdateStatus`, tagged on `status`) is `{ status: "updateAvailable", latestBuildVersion, checkedAt }`, `{ status: "upToDate", checkedAt }` or `{ status: "unknown", reason }` (`reason`: `noBuildForPlatform`, `unsupported`, `batchFailed`, `notChecked`, `notInResponse`, `buildUnverified`; no `checkedAt`). `target` (`FabTargetRef`) is `{ kind, path, engineInstallationId }`, `kind` `engine` / `project` / `library` / `dcc`, `engineInstallationId` a string or `null`. `updatesCheckedAt` is a string or `null`; timestamp values inferred. `detected` holds [detected items](Detection.md) for the same target.

## Removal

`fab_placement_action({ action: { action: "remove", placementId } })` -> `remove_placement`:

1. `removal_plan` lists the files the placement owns, minus files another placement also wrote (`files_held_by_others`; `... files another placement also wrote are left for it`, `Fab.PlacementFilesShared`) and minus anything outside the target root (`Fab.PlacementFilesOutsideTarget`).
2. Files go to the OS recycle bin / trash (`fab::recycle::move_to_recycle_bin`, run in `remove_placement`'s blocking task; on Linux `gio trash`), in batches, falling back to permanent deletion when no trash is available. This removal is the only caller of `fab::recycle`; [leftover](Leftovers.md) removal (`fab_remove_leftover` -> `remove_local_listing`) does not use it.
3. An engine plugin placement is removed through the engine plugin path (`placements::remove_engine_plugin`; that it is the same opt-out as `set_engine_plugin_installed(false)` is inferred), refused while that engine's editor runs.
4. The ledger gets a removal line (`Fab.PlacementRemoved`).

When a listing is removed from the FabLibrary its `library` placements are forgotten (`forget_library_placements`; `the library placements of a removed listing were kept` if that fails).
