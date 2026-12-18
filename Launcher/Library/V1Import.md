# Install Scan and v1 Import

Added in 0.137. How the launcher finds games installed by the old Epic Games Launcher ("v1") or left on disk, adopts them as its own installs, takes over v1's unfinished downloads, and offers to remove v1 (`eglv2_lib::import_scan`, `eglv2_lib::commands::{import_scan, v1_migration}`, `eglv2_lib::v1_migration`). Sign-in carry-over is separate: [v1 Sign-in Carry-over](../Auth/V1Carryover.md).

## Where v1 data is read

| Platform | Metadata root | Read |
| -------- | ------------- | ---- |
| Windows | `%PROGRAMDATA%\Epic` (`windows_shared_app_data`) | `UnrealEngineLauncher\LauncherInstalled.dat`, `EpicGamesLauncher\...\Manifests\*.item` (`.item`, `.pending.item`, `.returned.item`; intermediate folder not resolved, v1 used `Data\Manifests`), `PendingInstallLocation`, `VaultCache` |
| macOS | system and user domains (`mac_system_domain`, `mac_user_domain`) | same names |
| Linux | `$XDG_DATA_HOME/Epic`, default `~/.local/share/Epic` (`linux_xdg_data`) | same names |

Live (Linux, no v1): `Previous-launcher metadata candidate has neither artifact metadata_source=linux_xdg_data file_path=~/.local/share/Epic` (`ImportScan.MetadataCandidateEmpty`), then `No previous-launcher metadata found in any candidate location` (`ImportScan.MetadataNotFound`). v1 settings (`GameUserSettings.ini`), play history and the cloud save baseline (`CloudCache`) come from v1's `Saved` folder (`%LOCALAPPDATA%\EpicGamesLauncher\Saved` on Windows).

## Install scan

Settings > "Scan for installed games" ("Find them on this device and add them to your library"), also run on first start and later starts.

| IPC / event | Shape |
| ----------- | ----- |
| `start_install_scan { origin }` | `InstallScanStartResult`: `{ kind: "started", snapshot }` or `{ kind: "refused", reason: "alreadyRunning" }` |
| `get_install_scan_state` | `InstallScanSnapshot` |
| `cancel_install_scan`, `install_scan_has_completed`, `install_scan_owed` | |
| `install-scan-progress-event`, `install-scan-completed-event` | snapshot / receipt |

`origin` (`InstallScanOrigin`): `firstRun`, `settings`, `laterLaunch`, `removalPress`.

```json
{
  "status": "running",
  "phase": "resolvingGameDetails",
  "origin": "settings",
  "gamesImported": [
    { "appId": { "namespaceId": "fn", "itemId": "4fe75bbc5a674f4f9b356b5c90567da5", "appName": "Fortnite" }, "title": "Fortnite", "imageUrl": "https://cdn1.epicgames.com/...", "degraded": false }
  ],
  "progress": null,
  "receipt": null
}
```

_Shape from client._ `status`: `idle`, `running`, `completed`, `cancelled`. `phase`: `readingPreviousLauncherData`, `resolvingGameDetails`, `checkingLibrary`, `importingFabContent`. `receipt` (`InstallScanReceipt`): `itemCount`, `gameCount`, `games`, `skippedCount`, `fabItemsImported`, `fabItemsFailed`, `fabImportCompleteness`.

Steps (order inferred from the `import_scan` module and phase names):

1. **Stage A** (`stage_a`): read v1's install list and `.item` manifests, stranded copies and the in-flight ones; keep importable records; infer add-on parents by install location.
2. **Identity** (`identity`): find the binary manifest in each game folder, fold add-ons into their parent, resolve tags and versions; records without an identity are skipped (`ImportScan.AggregateEntryWithoutIdentity`).
3. **Ownership** (`ownership`): check each candidate against the cached [library](../Flows/Library.md) (`LibraryOwnershipIndex`); what happens to unowned titles is inferred (skipped).
4. **Catalog** (`enrich`): titles and art from [Catalog Bulk Items](../../EpicGames/CatalogService/Catalog/BulkItems.md) in batches.
5. **Import** (`import`): write `installations.jsonl` records (v1's installation GUID kept), adopt the manifest into `<dir>/.egstore`, link duplicates to their import. New record fields used by imports: `resumesV1Components`, `resumesAsRepair`.
6. **Fab** (`importingFabContent`): v1 vault cache into the Fab library.
7. Marker `import-scan/imported.json` (`ImportMarker`: `version`, `completedAt`, `gamesImported`, `lastScanStartedAt`, `recoveryRules`, `v1RecordsDiscovered`, `installationsTakenOver`).

A later start only scans again when v1 wrote something new (`The previous launcher wrote nothing the import would take since the last scan`, `ImportScan.LaterLaunchImportNotOwed`).

### Deferred verify

Imported installs are not hashed during the scan. Each gets a deferred presence check queued in `import-scan/pending-verify.json` (`QueueFile { version, entries }`, entry `PendingVerify { appId, installationGuid, addOn, scanId }`): the files the manifest lists must exist (`presence::check_presence`), one drive at a time. A failing install is demoted to incomplete (resume / repair) or quarantined (`ImportVerify.DemotionFailed`, `ImportVerify.QuarantineFailed`, `ImportVerify.FileMissing`). Seen live as `ImportVerify.Attached` on every start.

### v1 items archive

After import, v1's `.item` files are archived under `<data dir>/import-scan/v1-items/` (`v1_disposal::V1ItemArchive`, `ImportScan.FileArchived`) so a later scan does not import them twice; returned items are disposed (`ImportScan.ReturnedRecordDisposed`).

## Take-over of v1 downloads

v1 operations that were in flight when v2 imported the game are resumed by v2 (`import_scan::v1_take_over`). The owed list is `import-scan/v1-take-over.json`:

```json
{
  "version": 1,
  "accountId": "94b1569506b04f9f8557af611e8c5e47",
  "games": [
    { "appId": { "namespaceId": "fn", "itemId": "4fe75bbc5a674f4f9b356b5c90567da5", "appName": "Fortnite" }, "installLocation": "C:\\Program Files\\Epic Games\\Fortnite" }
  ]
}
```

_Shape from client (`OwedResumes`, `OwedResume`)._ Resumed after sign-in (`ImportScan.V1TakeOverResumed`, `V1TakeOverNotReady`, `V1TakeOverNothingToResume`). The resume reads v1's selected components (`download::archived_v1_install_components`).

## Play history

v1's recently played list per account is carried into `recently-played.json` / `last-played.json` (`import_scan::v1_play_history`, `play-history-carried-event`); lists of other accounts are kept in `v1-play-history.json` (`KeptFile { version, accounts }`) until that account signs in.

## Removing v1

After a completed scan the launcher offers to remove the old launcher (`import_scan::v1_uninstall`; not offered when no scan has completed: `ImportScan.V1Uninstall.NotOffered`).

| IPC | Args |
| --- | ---- |
| `prepare_v1_removal` | Checks readiness: `ready`, `downloadInProgress`, `gameRunning` (`title`, `appName`), `v1NotClosed` (`process`) |
| `run_v1_uninstall` | `surface`. Returns `V1RemovalPressResult { outcome, keptToProtectGames, triesLeft, importedNoGames }` |
| `decline_v1_uninstall` | `exitRoute`: `notNow`, `dismissed` |
| `dismiss_v1_out_of_tries`, `reveal_previous_launcher` | |

Offer state (`V1UninstallOfferState`): `style`, `lastResult`, `v1NotClosed`, `keptToProtectGames`, `elevationDeclined`, `previousLauncherGone`, `outOfTries`, `importedNoGames`. Removal styles: `elevatedUninstaller` (v1's MSI, result with `msiErrorClass`, `msiErrorCode`, `msiEventIds`, `win32Error`), `trash`, `demolition` (only with the `v1-demolition-enabled` flag, `false` on 2026-12-18; dev switches `EGL_V1_DISPOSAL`, `EGL_V1_UNINSTALL_FOR_REAL`). Outcomes: `pending`, `removed`, `removedPendingRestart`, `notInstalled`, `declinedOffer`, `refused`, `failed`. State files: `v1-uninstall.json` (`UninstallMarker`: `attemptedAt`, `target`, `result`, `attempts`, `attemptsForgiven`, `v1RunningRefunds`, `workerRefusalRefunds`, `surface`, `attemptId`, `outOfTriesTold`, `v1Version`, `removalStyle`, `handedOff`, ...), `v1-uninstall-result.json` (`HandoffResult`), `v1-offer-reported.json`, `v1-demolition-steps.json`.

## v1 settings

| IPC | Returns |
| --- | ------- |
| `detect_previous_launcher` | `V1Presence { installed, metadataRoot }` |
| `run_v1_migration` | `V1MigrationReport { signIn, settings }` |
| `preview_v1_settings_migration`, `run_v1_settings_migration` | `V1SettingsMigrationReport` (per setting `V1SettingEntry` with a `V1SettingStatus`) |

v1's cloud save switches and baselines are imported too ([Cloud Saves](../Flows/CloudSaves.md#v1-import)).
