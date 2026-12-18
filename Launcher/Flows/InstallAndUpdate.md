# Install and Update

How a library item becomes files on disk, and how the launcher keeps it updated, verified and repaired. Every step was reproduced with a standalone client ([Download Client](../../Examples/DownloadClient)), which installs, updates, verifies, repairs and uninstalls games, apps, add-ons and engines without the launcher.

## Overview

| Step | Request |
| ---- | ------- |
| Owned items | [Library Items](../../EpicGames/LibraryService/Library/Items.md) |
| Titles, categories, add-ons, custom attributes, art | [Catalog Bulk Items](../../EpicGames/CatalogService/Catalog/BulkItems.md) |
| Build of an item | [Get Asset (v2)](../../EpicGames/LauncherService/Assets/GetAssetV2.md) |
| Dependencies (Fortnite) | [Artifact Dependency Config](../../EpicGames/LauncherService/ArtifactDependencies/GetConfig.md) |
| Optional components | [Selective Download Metadata](../../EpicGames/ArtifactDeliveryService/Builds/SdMeta.md) |
| File and chunk list | [Manifest](../../EpicGames/ArtifactDeliveryService/Builds/Manifest.md) |
| File data | [Chunk](../../EpicGames/ArtifactDeliveryService/Builds/Chunk.md) |
| Update check | [Batch App Info](../../EpicGames/LauncherService/Assets/AppInfo.md) |
| Smaller updates | [Delta Manifest](../../EpicGames/ArtifactDeliveryService/Builds/Delta.md) |
| Deployment id for launch | [Bulk Sidecars](../../EpicGames/LauncherService/Assets/BulkSidecars.md) |

Manifests, chunks and `.sdmeta` files need no Epic token; their URLs carry a short-lived signed query token instead (chunks also download without it).

## IPC

| Command | Args | Purpose |
| ------- | ---- | ------- |
| `get_manifest_info` | `appId`, `selectedTags` | `{ downloadSize, installSize }` for the install dialog |
| `get_selective_download_info` | `appId` | Optional components (`SelectiveDownloadInfo`) |
| `get_dlc_manifest_sizes` | `parentAppId`, `items` | Sizes of add-ons for one game |
| `prefetch_manifest` | `appId`, `hold` | Fetch and hold the manifest before the user confirms |
| `install_game` | `appId`, `installPath`, `selectedTags`, `operationId` | Start an install |
| `modify_install` | `appId`, `newTags` | Add / remove components |
| `update_game` | `appId` | Start an update |
| `verify_game_files` / `cancel_verify` | `appId` | Verify and repair |
| `resume_download`, `resume_incomplete_install` | `appId` | Resume |
| `get_installed_games`, `get_all_product_states` | | Install records and per-game state (`canLaunch`, `canInstall`, `updating`, `installing`, `paused`, `verifying`, `repairing`, ...) |
| `get_dlc_installation_pools` | `parentAppId`, `items` | Added in 0.137. Add-ons that share the parent's installation pool, see [Installation pools](#add-on-installation-pools-0137) |
| `pending_install_drive_prompt` / `answer_install_drive_prompt` | `promptId`, `root` | Added in 0.137, see [Install drive prompt](#install-drive-prompt-0137) |
| `is_signed_out_install` | `appId` | Added in 0.137. Whether an install runs signed out ([Signed-out installs](#signed-out-installs-0137)) |
| `plan_game_move` / `move_game` / `cancel_game_move` | `appId`, `destination` | Added in 0.137, see [Moving a game](#moving-a-game-0137) |
| `describe_game_folder` / `fix_game_folder_permissions` | `appId` (+ `action`) | Added in 0.137, see [Folder permissions](#folder-permissions-0137) |

Progress is pushed with `download-progress-event`, `download-queue-state-event` and `product-state-changed-event`; 0.137 adds `game-move-progress-event`, `install-drive-prompt-event`, `drive-full-event`, `folder-update-held-event`, `install-disk-sizes-updated-event`.

## Install

1. **Catalog**: `releaseInfo[]` gives the app name per platform; `mainGameItem` marks an add-on, which installs into its base game's folder (see [Add-ons](../Library/Addons.md)); `customAttributes.FolderName` is the default folder name; `ThirdPartyManagedApp` / `ThirdPartyManagedProvider` route the title to a partner client instead (see [Third-party Titles](../Library/ThirdPartyTitles.md)); `eulaIds` trigger the EULA prompt first.
2. **Build info**: Get Asset (v2) for `platform / namespace / catalogItem / app / label` (`platform` is always `Windows` on the Windows build; the Linux build asks `Windows` for titles without a Linux build, see [Linux](../Linux.md#builds-and-platforms); `label` is `Live` unless the launcher was started with `-applabel=<label>` (letters, digits, `-`, `_`) or switched with the `set_build_label` command) (10 s timeout, up to 3 retries from 250 ms). It returns `buildVersion`, the manifest `hash` (SHA-1), the manifest mirrors, and optionally `selectiveDownload` + `sdMetaHash`, `metadata.hasDependencyConfig`, `sidecar`. An add-on the account does not own returns `403 not_entitled`; a title with no Epic build returns `404 download_info_not_found`.
3. **Dependencies**: only when `metadata.hasDependencyConfig` is true. Stored on the install record (`dependencyConfig`).
4. **Manifest**: the mirrors are tried in the order given; a copy is accepted when its SHA-1 equals `hash`. Signed tokens expire about 5 minutes after step 2.
5. **Components**: the selected components' install tags filter the file list. A file with no tags is always installed; a tagged file when any of its tags is selected. Without a `.sdmeta`, the tags themselves are the options (Unreal Engine: `templates`, `engine_source`, `platform_*`, ...).
6. **Chunks**: every chunk referenced by a selected file is downloaded once, from the healthiest CDN, decompressed and SHA-1 checked (24 to 64 in parallel, retries, failover and stall timeout in [Chunk](../../EpicGames/ArtifactDeliveryService/Builds/Chunk.md)). Chunks are held in RAM and spill to `<install>\.egstore\chunk_cache` when the budget is full, on pause or on exit.
7. **Assembly**: each file is its chunk parts concatenated in order, written in place (very large files go through `.egl-part` temps) and SHA-1 hashed while streaming. A mismatch flags the file for repair instead of failing the install.
8. **Verify**: with `verifyFilesOnInstall` (on by default; in 0.115 the switch is `verifyFilesOnDrive`, "Verify files on the drive itself") the files are read back after a drive cache flush and hashed again; corruption is repaired.
9. **Prerequisites**: the manifest's `prereqPath` / `prereqArgs` run elevated (UAC). See [Third-party Titles](../Library/ThirdPartyTitles.md#prerequisites-seen). Skipped on Linux (`Download.PrereqSkippedNonWindows`).
10. **Record**: the manifest is saved as `<install>\.egstore\<installationId>.manifest`, and the install is appended to `installations.jsonl` (`version` = `buildVersion`, `tags`, `componentSelection`, `dependencyConfig`, `sidecar`, `launchCommand`, `launchExecutable`, `parentInstallationId` for add-ons). An uninstall entry is written under `HKCU\...\Uninstall` (Windows only).

Live example, Crosshair V2: 626 files, 203 chunks, 101.5 MB download, 201.5 MB on disk, about 1.5 s on a fast connection.

## Sizes without installing

- `get_manifest_info`: steps 2 and 4, then sums file sizes (install) and chunk file sizes (download) for the selected tags.
- `prefetch_manifest { hold: true }`: runs steps 2 and 4 ahead of the click and holds the parsed manifest for a while.
- `get_dlc_manifest_sizes`: a cached `ManifestSummary` (`cache/manifest-summaries/<installationId>.json`: `formatVersion` 3, `buildVersion`, `manifestBytes`, `manifestSha1`, `fileCount`, `installSize`, `downloadSize`, `tags`, `ownershipToken`), the local manifest in `.egstore`, else steps 2 and 4.
- `get_selective_download_info`: served from `sd-cache.json`, revalidated in the background against `buildVersion` + `sdMetaHash`.

## Background update check

1. The first check runs 5 s plus up to 3 s after start, once signed in. After that the delay is `interval + random(0, interval * jitter / 1000)` from the LaunchDarkly flags `game-update-check-interval` (default 20 minutes, clamped to 1 minute - 24 hours) and `game-update-check-jitter` (default 1500), so one check every 20 to 50 minutes. The library refresh uses the same timer settings. A deep link or `trigger_update_check` runs a check early.
2. Installed apps are sent to Batch App Info in groups of 50: `{"appKeys":[{"artifactId","catalogId","sandboxId"}]}`. The response is a bare array of `{appName, labelName, buildVersion, catalogItemId, namespace, assetId}`.
3. An update exists when `buildVersion` differs from the install record's `version`. The same pass refreshes sidecars and notices `sdMetaHash` changes.
Changes since 0.95, from the launcher's own [patch notes](../SelfUpdate.md) (`patch-notes/en.json`):

- 0.102: update checks also run when Play is pressed and when a game closes; downloads wait for the network instead of failing.
- 0.104: a game with a pending update is updated before it launches.
- 0.105: a game and its owned DLC are installed together as a single install operation.
- 0.110: closing the installer window during an install cancels the install and rolls it back.
- 0.113: when a drive is full the download queue pauses and its items wait.
- 0.114: installs on hard disk drives are up to three times faster.

4. Since 0.115, with `updateGamesWhilePlaying` on, an update can download while the game runs (at the active download speed limit), staged as a temporary copy of the changed files and applied once the game closes; the game can't be started again until it is applied. Automatic download: only with `automaticDownloadsEnabled`, the game's `autoUpdate` setting, and inside the download window (`downloadScheduleEnabled`, `downloadScheduleStartMinute`, `downloadScheduleEndMinute`). Add-ons wait for their parent's update. Otherwise the update is offered manually. The new manifest and delta can be fetched ahead of the click.

## Update

1. The old manifest is read from `.egstore` ("No old manifest found in .egstore, treating all files as new").
2. A [delta manifest](../../EpicGames/ArtifactDeliveryService/Builds/Delta.md) is merged into the new manifest when available; otherwise old and new manifests are diffed.
3. Files whose SHA-1 is unchanged are kept. Changed files are built as `<file>.new` temps and swapped in at the end, so an interrupted update resumes from them. Chunk data that already exists in installed files is read from disk ("Chunk-level dedup: reusing existing chunks from installation"); only the rest is downloaded. An in-place mode with a journal also exists (`EGL_DESTRUCTIVE_UPDATES`; in 0.115 also the `in-place-updates-enabled` kill switch, which patches changed files where they sit when on). On 13 November 2026 the Deck relay served that flag as `false`, so production updates used the `.new` staging path; on 18 December 2026 (0.137) it served `true`, see [In-place updates](#in-place-updates-0137).
4. Files the new build no longer has are deleted after the swap, except files that another installation in the same folder still lists (add-ons and their parent share a folder). If a sibling's manifest cannot be read, nothing is deleted.
5. With `verifyAllFilesOnUpdate` the untouched files are verified while the download runs.

Live example, Fortnite 42.30 -> 42.40 (launcher log and our client agree on every number):

| Step | Result |
| ---- | ------ |
| Batch App Info | `buildVersion` `++Fortnite+Release-42.40-CL-59086525-Windows` differs from the record |
| Delta | `Deltas/Ui2VxPBjUkymuiCJyoZ-FA/vtuT6fElREubMbN1CCx_7g.delta`, 11 MB, merged (449 files, 149,599 chunks) |
| Diff | 694 selected files: 324 unchanged, 370 changed, 44 removed |
| Chunks | 63,642 needed, 60,234 read from installed files, 3,408 downloaded (3.01 GB, shown as "2.8 GB"); "Written 3.3 GB" in the UI is the uncompressed chunk data |
| Assembly | 370 files rebuilt into temps (29 files over 256 MiB streamed), 59.9 GB read from the old files, then renamed over the originals; 44 obsolete files deleted |
| Time | 33 s on a fast NVMe drive and connection |

Without the delta the same update would download 13,286 chunks (12.3 GB).

Smaller example, Quixel Bridge 5.7 build updated in place to the 5.8 build (no delta, different apps): 231 files, 198 kept, 33 rewritten, 2 deleted, 32 MB downloaded instead of 80 MB.

`modify_install` (changing components) goes through the same path with the installed build: newly selected tags are downloaded, deselected files are deleted.

## Verify and repair

1. The latest manifest is fetched (steps 2 and 4). If it cannot be downloaded the verify fails (`FNO-P-11`).
2. Every selected file is hashed (SHA-1) against the manifest; `verify-repair-started-event` reports how many are corrupt or missing.
3. Repair rebuilds what it can from local data, downloads the chunks of the remaining bad files and retries a bounded number of times ("Repair: exhausted retries, leaving the installation incomplete").

Live example: one corrupted and one deleted file in Crosshair V2 were found and repaired by downloading 2 chunks.

## In-place updates (0.137)

With `in-place-updates-enabled` on (served `true` on 2026-12-18, together with `in-place-parallel-giants-enabled`), updates patch changed files where they sit instead of building `<file>.new` copies (`eglv2_lib::download::in_place`). Live, a Fortnite update to `++Fortnite+Release-44.10-CL-61568780-Windows` on the Linux build (NVMe):

| Step | Log |
| ---- | --- |
| Delta | `Update delta computed files_total=882 file_count=509 count=13` (509 changed, 13 removed) |
| Reuse check | `Hashed the chunks the update reads from the old install chunk_count=5577 bytes=5819855087 duration_ms=1324`; 83 chunks the old install held only in part were downloaded instead (`Download.ReuseUnverifiable`) |
| Plan | `Destructive update planned: 356 of 509 changed files patched in place, 74 sent back to the safe path by a read, 0 kept by downloading` (`Download.InPlacePlanned`) |
| Room | `In-place update room chosen: spill capped at 512 MB, 94 MB copied aside; planned order peaks at 2363 MB (temps 1597 MB) plus a 1024 MB margin` (`mode=ram reason=fits`) |
| Swaps | Staged files swapped in as soon as they are built and removed files deleted early, copying aside what other files still read from them (`Download.InPlaceSwapsPlanned`, `InPlaceAsideOnDemand`, `InPlaceRemovedEarly`) |
| Patch | `Patched files in place` 356 files, 845 MB, 33.2 s |
| Read back | `Read back the files the update patched in place` 356 files, 0 corrupt (`Download.InPlaceVerifyComplete`) |

A file that another changed file still has to read from cannot be patched first; it goes back to the safe (staged) path or its source ranges are copied aside. Progress is journaled (`in_place::Journal`: `files`, `extra_fetch`, `written`, `swapped`, `landed`, `deleted`), so an interrupted patch resumes (`Download.InPlaceSwapsResumed`); a foreign journal is refused (`Download.InPlaceJournalForeign`). Low disk space during a patch is reported as `Download.InPlaceLowDiskSpace`.

## Download engine (0.137)

New or reworked parts of `eglv2_lib::download`:

| Module | What |
| ------ | ---- |
| `storage_class` | Classes each install volume (`nvme`, SSD, HDD, removable; Linux from sysfs: bus, rotational, mount type) and uses it for verify I/O (`verify: 8 files at once with 1024 KiB reads` on NVMe), the resume checkpoint mode and the hung-drive policy. HDD tuning switches `EGL_HDD_PROFILE`, `EGL_HDD_GATHER`, `EGL_HDD_DRAINS`, `EGL_HDD_CHECKPOINT`; flag `install-disk-profile-enabled` (`true`) |
| `checkpoint` | Resume journal next to the chunk cache, `<install>/.egstore/chunk_cache/.resume_checkpoint.<target>.jrnl` (`JournalHeader { v, target, apps }`, records `{ f, d, b }`). Mode `boot` stamps the OS boot id (`BootStamp`), so a resume after a reboot does not trust writes that may not have reached the disk |
| `settle` | `settle.json` marker listing the files whose writes may not have reached the disk (`Settle marker lists the files whose writes may not have reached the disk count=737 bytes=7464778372`); checked on the next start (`Download.SettleCheckCompleted`) |
| `disk_watch` | Watchdog for drives that stop answering; per volume hang policy (`A hung drive check of ~/Games/Fortnite is handled as wait_out`), error `install_location_not_responding` |
| `occupancy` | Refuses an install folder that already holds another installation, v1 or v2 (`Occupancy check for ~/Games/Fortnite done ... result=allowed`; error `INSTALL_LOCATION_OCCUPIED`); add-ons in their parent's folder are exempt |
| `network_wait` | Downloads wait for the network instead of failing: CDN probes with backoff, resume when a link answers (`set_network_reachable` from the frontend) |
| `repair_reuse` | Repair rebuilds bad files from chunk data already on disk (other files of the install) before downloading (`Download.RepairReuseStarted`, `RepairReusedLocal`) |
| `selective_download` | `.sdmeta` components can carry rules: an expression language (`expr`: operators, function calls, `d3d12_check`) evaluated against host facts (`sdmeta rule host probed: ram_gb=32 gpu_vendor=None d3d12_features=[]`), plus upgrade-path logic and invisible components |
| `in_place` | See [In-place updates](#in-place-updates-0137) |
| `adaptive`, `transport` | Concurrency controller (`Concurrency controller initialized mode=manager concurrency=24`), HTTP/2 transport (`download client transport h2`); `EGL_DOWNLOAD_TRANSPORT`, `EGL_DOWNLOAD_CONNECTIONS`, `EGL_DOWNLOAD_INFLIGHT`, `EGL_DOWNLOAD_PERMIT_RELEASE` |

Experiments served by the Deck relay on 2026-12-18 (`unit: device`, 50/50 split, `status: running`):

| Flag | Variants |
| ---- | -------- |
| `exp-download-adaptive-concurrency` | `control`, `adaptive` |
| `exp-download-chunk-connections` | `control`, `pool` (with `download-chunk-connections` / `download-chunk-connections-max`) |
| `exp-download-slot-release` | `control`, `on` |
| `exp-download-reuse-hash` | `control`, `on`: hash the chunks an update reads from the old install before trusting them |
| `exp-download-repair-local-reuse` | `control`, `on`: the `repair_reuse` path |

Failure codes reported by the engine (one string run): `insufficient_space`, `disk_full`, `data_drive_full`, `file_locked`, `install_location_unavailable`, `install_location_not_responding`, `record_write_failed`, `io_failed`, `drive_corrupt`, `verification_failed`, `chunk_file_rejected`, `chunk_parse_failed`, `chunk_decrypt_failed`, `chunk_inflate_failed`, `build_info_failed`, `manifest_fetch_failed`, `manifest_hash_mismatch`, `manifest_parse_failed`, `manifest_uri_invalid`, `manifest_build_changed`, `platform_unavailable`, `not_permitted`.

Interrupted operations are listed in `download/resume-at-launch.json` (`{ version, accountId, operations }`) and resumed at the next start once the account signs in.

## Add-on installation pools (0.137)

Get Asset (v2) `metadata.installationPoolId` groups a game and its add-ons (Fortnite and UEFN: `FortniteInstallationPool`). The install dialog calls `get_dlc_installation_pools { parentAppId, items }`; it returns the add-on app ids that share the parent's pool, and the dialog turns those on by default. `download::manager::addons`: the platform is the parent's installed platform, else `resolve_install_platform`; the parent's pool and every item's pool are fetched together (`installation_pool_of`: cached Get Asset (v2) element, `metadata.installationPoolId`; a failed lookup counts as no pool); the result is the items whose pool is set and equal to the parent's, in request order. No parent pool or no items: `[]`. Live: `add-on installation pools resolved parent_has_pool=true dlc_count=3 count=2` (`Download.DlcPoolsResolved`).

## Install drive prompt (0.137)

When an install started without the install dialog (signed-out / installer-link installs, `eglv2_lib::preauth_drive`) finds the default folder's drive short of space, it asks: "The default drive ... is short of space for the requested install; asking the player" (`install-drive-prompt-event`, `pending_install_drive_prompt`).

```json
{
  "promptId": 1,
  "appId": { "namespaceId": "fn", "itemId": "4fe75bbc5a674f4f9b356b5c90567da5", "appName": "Fortnite" },
  "title": "Fortnite",
  "kind": "picker",
  "requiredBytes": 71139188041,
  "defaultDrive": "C:",
  "defaultFreeBytes": 20000000000,
  "drives": [ { "root": "D:\", "letter": "D:", "name": "Games", "freeBytes": 900000000000 } ],
  "noPermissionDrive": null
}
```

_Shape from client (`InstallDrivePrompt`, `InstallDriveChoice`)._ `kind`: `picker` (other drives have room) or `noSpace` ("None of the drives we can install to has the {{required}} needed"). `noPermissionDrive` names a drive that has room but cannot be written. The answer is `answer_install_drive_prompt { promptId, root }`.

## Signed-out installs (0.137)

`eglv2_lib::preauth_install`: a game requested before the player signs in (the installer link of a game-specific launcher download, inferred from `DeepLink.InstallerLinkWaitsForRequest` and `installer_session_id`) is claimed and installed. Request file `<data dir>/download/preauth-install.json` (`request_path`: `app_paths::data_dir` + `download` + `preauth-install.json`). The installer writes it ("The installer asks for a game"); the launcher never creates it: every writer (`record`, `record_claimed`, `launch::write_auto_launch`) reads the file first and writes back its handling fields ("The installer's request was handled", "The request file changed meanwhile; ..."). It is read at startup and when an installer link arrives (`installer_link::decide`, `deep_link::dispatch_install`). `RequestFile`: `version`, `appId`, `writtenAtUnixSecs`, `outcome`, `handledAtUnixSecs`, `attempts`, `operationId`, `signedOut`, `claimedAtUnixSecs`, `autoLaunch`, `launchReadyAtUnixSecs`, `launchFoundReady`); admitted signed-out operations in `download/preauth-admitted.json`.

- Flags: `preauth-install-enabled` (`false` on 2026-12-18) and `preauth-free-claim-offers` (`{"fn:4fe75bbc5a674f4f9b356b5c90567da5": {"namespace": "fn", "offerId": "09176f4ff7564bbbb499bbe20bd6348f"}}`): the free offer claimed for the requested game. Without an offer: "lists no free offer for the requested game; claiming nothing". `claim_offer` only looks up `<namespace>:<catalogItemId>` in the flag; `preauth_install::claim` then calls `entitlement::claim_unattended`, whose `order_verify_refresh` takes the purchase-service branch: [Purchase Service Quick Purchase](../../EpicGames/PurchaseService/Purchase/QuickPurchase.md). Sent live with the flag's `fn` offer on an account that owns Fortnite: `200 {"quickPurchaseStatus":"REACHED_PURCHASE_LIMIT","reasonCode":"errors.com.epicgames.ecommerce.orderprocessor.purchase_limit_error"}`, which the launcher counts as `Owned`.
- `outcome`: `queued`, `flagOff`, `notPublic`, `needsSignIn`, `invalidAppId`, `expired`, `failed`, `noSpace`.
- Signed out, build info is read with a client token (`DownloadManager::build_info_access_token` -> `SignedOutAccess::token_for`): with no user access token, or while the operation is still bound to signed-out access (`State::is_bound`), and only for an admitted operation (`State::answers`), the launcher mints a `client_credentials` token of `launcherAppClient2` (`auth::client_token::ClientTokens::get`: [Account Service OAuth Token](../../EpicGames/AccountService/OAuth/Token.md), Basic auth, form `grant_type=client_credentials`, 10 s timeout, cached; log "Minted a client_credentials token", event `Auth.ClientTokenMinted`). Otherwise: "No client token for a signed-out build-info read". After the claim the user token is refreshed ("The game was claimed, but the token refresh after it failed, so build info may answer 403 until the next refresh").
- `autoLaunch`: the game starts when the install ends, unless refused (`pending`, `installEnded`, `refused`, `alreadyRunning`, `agreementUnread`, `launchedUpToDate`, `flagOff`, `expired`, `notOwned`, ...).
- `is_signed_out_install { appId }` and `preauth_skips_welcome` (the first-run welcome is skipped while such an install runs) are read by the frontend. Seen live only as `Install.PreauthClaimNoRequest`.

## Moving a game (0.137)

"Move" in a game's menu (`eglv2_lib::game_move`).

1. `plan_game_move { appId, destination }` returns `GameMovePlan`:

```json
{
  "currentPath": "/home/<user>/Games/Fortnite",
  "targetPath": "/mnt/data/Games/Fortnite",
  "sizeBytes": 72742965926,
  "freeBytes": 493774860288,
  "sameDrive": false,
  "addonCount": 2,
  "problem": null
}
```

_Shape from client._ `problem`: `notInstalled`, `addOn` (add-ons move with their game), `notMovable`, `running`, `busy` (download / update / verify on it), `anotherMove`, `restartNeeded`, `sameFolder`, `insideCurrentFolder`, `folderNotEmpty`, `insideAnotherGame`, `invalidFolder`, `driveUnavailable`, `notWritable`, `notEnoughSpace`, `driveCannotRunPrograms` (Linux: target mount is `noexec`).

2. `move_game { appId, destination }`: on the same volume the folder is renamed (`Move.RenameFellBackToCopy` when that fails), otherwise copied with progress; then the install records (and the Windows uninstall entry, `Move.ArpNotUpdated` on failure) are switched to the new folder and the old copy is retired. Add-ons in the folder move with it. A marker (`MoveMarker { appId, source, target, leftover, attempts }`) lets an interrupted move be finished or rolled back at the next start (`Move.Recovered`, `Install.Move.RecoveryAbandoned`).
3. `game-move-progress-event`: `{ appId, mainGame, status, bytesCopied, totalBytes, targetPath, failure, oldCopyLeft }`. `status`: `copying`, `finishing`, `moved`, `cancelled`, `failed`. `failure`: `notEnoughSpace`, `filesInUse`, `copyFailed`, `recordWriteFailed`, `accessDenied`, `driveCannotRunPrograms`, `restartNeeded`, `linksUnsupported`, `operationStarted`. `oldCopyLeft`: the old folder could not be fully removed (`Move.OldCopyLeft`).
4. `cancel_game_move { appId }` (`Move.CancelRequested`). While a move runs, installs and actions on that folder are refused (`Move.InstallRefused`, `Move.ActionRefused`).

## Folder permissions (0.137)

A game folder that cannot be written (read-only or protected) blocks update, repair, modify, resume and uninstall (`INSTALL_FOLDER_NOT_WRITABLE`, `folder-update-held-event`).

- `describe_game_folder { appId }` returns `GameFolderAccess { folder, refusal, fixPermissionsAvailable, fixElevates }` (`refusal`: `accessDenied`, `readOnlyVolume`).
- `fix_game_folder_permissions { appId, action }` (`action`: `update`, `repair`, `modify`, `resume`, `uninstall`) returns `granted`, `refused` + `reason` (`driveRoot`, `systemFolder`, `networkFolder`, `noInstallRecord`, `linkInPath`), `failed` + `reason` (`toolFailed`, `stillRefused`) or `declined`. On Windows it runs `icacls` elevated ("Windows will ask you to allow "icacls" ... to change this folder's permissions."; "The Windows prompt for the folder fix was declined; nothing changed").

## Uninstall

Seen live on Crosshair V2 (`uninstall_game`, `trigger=user`):

1. Any live download of the app is cancelled (bytes kept for a later resume).
2. The record is rewritten with `complete: false`.
3. The install folder is renamed to `<dir>.egl-uninstalling-<timestamp>` and deleted in the background, so the whole folder goes, including files the manifest does not list (saves or configs a game wrote there).
4. The `EpicGames-<appName>` Add/Remove Programs entry (Windows) and `cache\manifest-summaries\<installationId>.json` are removed.
5. A tombstone `{"installationId":"8CE0EF97CDEE4101095806EB75F3D336","deleted":true,"writtenAt":"..."}` is appended to `installations.jsonl`, and the title goes back to `CanInstall`.

On Linux the dialog offers "Also delete compatibility data" for Proton titles (`get_compat_prefix_size`), see [Linux](../Linux.md#prefix).

Add-ons share their parent's folder, so they are removed file by file instead: the files listed by the add-on's manifest are deleted, except files another installation in the same folder still lists. Uninstalling a base game uninstalls its add-ons first. Ownership token files are removed. Manifest uninstall actions (`uninstallActionPath`) are not run.

## Preloads (0.115)

A pre-purchased game can be downloaded before release. Its Get Asset (v2) element has `isPreloaded`; the manifest is read without decryption keys, for its file and chunk layout only. While someone is signed in the launcher polls the release status ("Preload release status released="); once the game is released and the build info carries `secrets` (the keys), the unlock is queued behind the game's other work (`Download.EncryptionKeysReceived`, `preloads-changed-event`). Product states `Preloaded`, `Preloading` and `CanResumePreload` were added. Not captured live (no owned preload).

## Kept content (0.100+)

When the launcher is uninstalled, the user is asked whether to keep the installed games. After a reinstall the kept games are put back in the library and a one-time notice is shown ("The games and apps you kept when you uninstalled the launcher are back in your library."; `Install.KeptContentRestored`, `get_kept_content_notice`). The marker is removed afterwards.

## Queue and resume

One operation runs at a time; others wait in `download\queue.json` (`{version, operations[]}`, each with `op_id`, `app_id`, `kind`, `priority`, `volume`, `state` `Queued` / `Active` / `Paused`, install parameters). On resume the launcher re-reads the cached manifest (`.resume_manifest.bin`), counts chunks already in `chunk_cache` and reuses `.new` / `.egl-part` temps. Speed limits: `downloadSpeedLimit`, `downloadSpeedLimitGameplay` (while a game runs).

## Install API for games

Games can ask the launcher to install, update, change tags, repair or uninstall through a loopback HTTP API; see [Install API](../InstallApi.md).

## Imported installs

Games found on disk or installed by the old launcher are adopted by the install scan; see [Install Scan and v1 Import](../Library/V1Import.md).
