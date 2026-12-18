# Fab downloads

Two download paths exist. UE-format listings (asset packs, code plugins, complete projects) are BuildPatch builds: a manifest plus chunks, run by the launcher's normal chunk pipeline (`fab::ue_download`). Every other format (FBX, GLB, USD, texture sets, DCC packages) is a single signed file fetched by the `fab-blob` crate. Both show up as rows in the launcher's download manager; the frontend gets `fab://download-display` `{ appId, source, title, imageUrl, listingUid }` to label them.

## UE-format listing (Add to project)

1. The page calls `window.ue.fab.downloadunreallistings(listings, metadata)` ([Bridge](Bridge.md)). `listings` already carries the signed manifest link (`downloadurl`), `distributionpointbaseurls` and the namespace / item / artifact ids of every build.
2. `fab_egl_prepare_add_to_project` parses the elements (`parse_ue_element`, `downloadunreallistings: UE asset has no elements` when empty), stashes them as a pending asset and opens the target picker: event `fab://add-to-project` `{ listingUid, compatibility, distributionMethod }` (`Fab.TargetPickerShown`).
3. The picker calls `fab_ue_compatible_targets(listingUid, compatibility, distributionMethod)` and then `fab_ue_add_to_project(listingUid, targetKind, targetPath)`, or `fab_ue_install_code_plugin_to_engine` / `_to_project` for code plugins. The last target per family is remembered under the key `EGS_FAB_LAST_TARGET_<family>` (`Fab last target saved family=...`; where the key is stored is not resolved).
4. `choose_build` picks the one build the target's engine version needs (`listing ... ships no build for engine ...` when none). If that build is already in the listing folder, nothing downloads. If another build of the listing is downloading, this one queues behind it; the same build joins the running download. Offline, a different build is refused (`Fab add-to-project needs another build of the asset while offline`).
5. The manifest link is tried in this order (inferred from the log strings): the page's link, then a fresh one from [Get Manifest](../../EpicGames/Web/Fab/Artifacts/GetManifest.md), then from [Get File Download Info](../../EpicGames/Web/Fab/Listings/GetDownloadInfo.md) (`fab::ue_download::try_source` / `fresh_source` / `download_info_source`). A link past `signatureExpiration`, a CDN refusal or a short / unparseable body moves to the next source; fresh links have a time budget (`the Fab API did not sign a fresh link within ...`). Chunk bases not on the allowed CDN list are dropped (`Fab.CdnBaseUrlRefused`).
6. Chunks download into the listing's folder under the FabLibrary download location. Files already on disk or trusted from the resume journal are reused (`Fab UE element downloaded; ... bytes already on disk were reused`); a legacy (previous launcher) chunk cache is adopted when present (`Adopted a legacy Fab chunk cache`; the `.fab-staging` folder is used for this, inferred). Hash mismatches abort the element (`Fab.UeDownload.HashMismatch`).
7. Deploy into the target (`fab_ue_targets::deploy`, `Fab add-to-project: deploy complete method=...`): asset packs copy their `Content` into the project (inferred); a complete project is created as a new project under the chosen parent (default `Unreal Projects`), its `EngineAssociation` stamped to the chosen engine unless that is a named / custom / source build, and optionally opened.
8. A [placement](Placements.md) is recorded for the target, and the FabLibrary record (`fab.jsonl`) gets the download.

## Code plugins

- Into a project (`fab::ue_project_plugin`): the build downloads into a staging root, then the plugin folder moves into `<project>/Plugins/<Name>` (`Fab code plugin installed into project`). Payload outside `Engine/Plugins/Marketplace/<Name>` is discarded, since only an engine install would place it. A project whose `.uproject` names no engine version is refused (`project ... does not identify which Unreal Engine version it uses`). Stale staging roots are reclaimed at start.
- Into an engine: queued as an engine plugin installation (child of the engine record, `parentInstallationId`) and installed by the normal install pipeline (`Enqueuing an engine plugin alongside its engine`). Only launcher-installed engines qualify.

## File (blob) downloads

1. The page resolves the `download-info` URL itself and calls `fab_egl_download_ondemand(url, metadata)` with the signed URL and `_eglv2resolve` ids.
2. `fab-blob` downloads into the listing folder: direct connection, no system proxy, internal DNS answers refused, redirects only to allowed `https` hosts ([Get File Download Info](../../EpicGames/Web/Fab/Listings/GetDownloadInfo.md)). Byte counts are journaled so a restart can resume with `Range`.
3. When the signed URL expires or the CDN refuses it, native re-resolves `download-info` itself on its own Fab host with the launcher token (decision "D8"; `Fab blob URL re-resolved`).
4. Zip archives are extracted (`Fab blob: extracted archive for export`); on failure the raw file is kept.
5. A `library` placement is recorded and the FabLibrary record is updated.

## After a restart

`download::fab_restore` turns interrupted Fab downloads into paused rows (`Reconcile: restored interrupted Fab downloads as paused rows`). Resuming asks for a fresh link (`could not get a fresh link for a restored Fab download`). An Add to project download whose target folder is gone is dropped (`Dropping an interrupted Fab Add to project download: its target ...`). A download that did not finish leaves its folder behind; those are the [Leftovers](Leftovers.md).
