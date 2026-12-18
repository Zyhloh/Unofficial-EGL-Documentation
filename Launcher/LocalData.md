# Local Data

Tauri app identifier `com.epicgames.eglv2`. Data dir `%LOCALAPPDATA%\com.epicgames.eglv2` on Windows (older files are moved from `%APPDATA%\com.epicgames.eglv2` by the `run:roaming_migration` startup step), `~/.local/share/com.epicgames.eglv2` on Linux (see [Linux](#linux)). Layout below is from a live install of 0.95.1 plus file names in the exe; account ids shown as `<accountId>`, environment as `<env>`. Files added by 0.137 are marked; their folder is confirmed on a live Linux install unless noted.

```
%LOCALAPPDATA%\com.epicgames.eglv2\
  EBWebView\                         WebView2 user data folder (shared by all webviews, guarded by a lockfile)
  auth\
    auth.json                        per-environment session info
    access-token-<env>.dpapi         DPAPI encrypted access token cache
    retained-accounts-<env>.json     accounts kept by auth_change_account (0.115)
    retained-<env>-<accountId>.dpapi kept account's tokens
  cache\
    disk-size-cache.json
    manifest-summaries\<hash>.json
    social-overlay-bindings.json
    <env>\
      account\<accountId>\           per-account caches: library-cache.json, collections-cache.json,
                                     collection-items-<collectionId>.json, playtime-cache.json,
                                     engines-cache.json, platform-availability-cache.json
      catalog-cache.json
      engines-cache.json
      tools-cache.json
      product-art-cache.json
      product-mapping-cache.json
      sd-cache.json                  selective download metadata
      store-tags-cache.json
      launchdarkly\relay-flags.json   last flag values from the Deck relay (0.115)
      launchdarkly\flags.json         last LaunchDarkly SDK values (up to 0.95)
  compat\                            Linux only (0.137), see Linux below
  device.json                        { device_id, login_id }
  download\
    queue.json
    activity.json                    entries gained `seeded` (0.137)
    resume-at-launch.json            { version, accountId, operations } interrupted operations to resume at the next start (0.137)
    preauth-admitted.json            { version, admitted: [{ appId, operationId }] } signed-out installs admitted (0.137)
    preauth-install.json             the installer's game request and how it was handled (0.137, path from preauth_install::request_path)
  feedback\history-<env>.json
  heroes\_index.json, <sha1>.jpg     detail page heroes
  images\_index.json, <md5>.jpg      cover cache (served as http://img.localhost/<md5>)
  images\heroes\_index.json, _meta.json
  installations.jsonl                append-only installation records
  installations.jsonl.prev           previous copy
  last-version.txt                   last launched version, e.g. 0.95.1+ge288862
  logs\EpicGamesLauncher_<YYYY-MM-DD_HH-MM-SS>.log
  settings\
    app-settings.json                global settings (get_settings / patch_settings)
    chat-settings.json
    game-settings.json               per-game settings (launch args, cloud saves toggle)
    ui-preferences.json
    window-geometry.json
    account\<accountId>\library-settings.json
    account\<accountId>\app-settings.json        autoUpdate, socialDockState, socialPanelWidth
    account\<accountId>\manual-applications.json { version, entries: [{ id, path, title, addedAt }] } apps added by hand (0.137)
  telemetry\
    session-ever-ran.marker
    spool\seg-<ms>-<pid>-<n>.jsonl, spool.lock
  shortcut-icons\<hash>.png          desktop shortcut icons (0.137)
  telemetry\in-flight\               (0.137)
  ue\custom-engines.json
  updater\                           (0.137)
  update-splash\EpicGamesLauncherUpdate-<version>.exe, close
```

Confirmed on disk: `download\pending-uninstalls.json`, `recently-played.json`, `last-played.json`, `playtime\journal.json`, `feedback\history-prod.json`, `settings\voice-settings.json`. Other names in the exe that live under the data dir (exact folder not confirmed): `playtime-cache.json`, `project-state.json`, `in-place-update.json`, `self-update-applied.json`, `stable-target.json`, `fab-settings.json`, `ld-overrides.json` / `ld-overrides.jsonc`, `api.json` (see [Install API](InstallApi.md)), `cloud-saves\` (confirmed directly under the data dir, see [Cloud Saves](Flows/CloudSaves.md#local-state)), `listings_v1.db` (Fab vault index), `fab.jsonl`, `ue-gates-cache.json`, `platform-availability-cache.json`, `voice-settings.json`, per-account `app-settings.json`.

Added in 0.137 (names in the binary; folder not confirmed unless shown above): `import-scan\` (in the data dir per the log: `v1-items\`; also `imported.json`, `pending-verify.json`, `v1-take-over.json`) (see [V1 Import](Library/V1Import.md)), `v1-uninstall.json`, `v1-uninstall-result.json`, `v1-offer-reported.json`, `v1-demolition-steps.json`, `v1-play-history.json`, `kept-by-uninstall.json`, `settle.json`, `install-check\report.json`, `deep-link\pending-page-link.json`, `install-attribution.json`, `machine-id.txt`, `download\game-moves\` (move markers; data dir + `download` + `game-moves`, `game_move::markers_dir`), `cloud-saves\pending.json`.

Refresh tokens are not on disk; see [Token Storage](Auth/TokenStorage.md) (Credential Manager service `com.epicgames.eglv2.<env>`).

## app-settings.json

Keys of a live file:

| Key | Notes |
| --- | --- |
| `defaultInstallDir` | Default `C:\Users\<user>\Epic Games` |
| `minimizeToTray`, `startOnBoot` | |
| `enableNotifications`, `suppressNotificationsWhileGaming` | |
| `maxConcurrentDownloads`, `downloadSpeedLimit`, `downloadSpeedLimitGameplay`, `downloadSpeedUnit` | |
| `downloadMemoryLimitMb` | Added by 0.115. "Allowed RAM during downloads" before chunks spill to disk; default 2048 |
| `updateGamesWhilePlaying` | Added by 0.115. "Download updates while a game is running": downloads at the active speed limit, needs space for a temporary copy of the changed files, applies when the game closes; the game can't be started again until the update is done |
| `inPlaceEngineUpdates` | Added by 0.115. "Update Unreal Engine in place": patches engine files directly, uses less disk space, but the install may not work until the update finishes |
| `verifyFilesOnDrive` | Added by 0.115, `verifyFilesOnInstall` is gone. "Verify files on the drive itself": reads each written file back from the drive instead of memory to catch failing storage (the uncached read-back that 0.95 did under `verifyFilesOnInstall`) |
| `downloadScheduleEnabled`, `downloadScheduleStartMinute`, `downloadScheduleEndMinute`, `automaticDownloadsEnabled`, `autoLaunchOnDownloadComplete`, `retryCanceledUpdates`, `verifyFilesOnInstall`, `verifyAllFilesOnUpdate` | |
| `locale`, `defaultMainTab`, `lastVisitedTab` | |
| `updaterEndpoint` | Self-update endpoint override (null) |
| `environment` | Persisted environment, see [Environments](Environments.md) |
| `releaseChannel` | `stable` / `stage` / `canary` / `manual` |
| `showBuildBadges`, `showPerformanceOverlay`, `developerModeEnabled`, `enableDeveloperShortcuts`, `devBuildPollingTier` (`devBuildPollingTierChoice` in 0.115), `verboseLogs`, `showLogConsole`, `showDownloadDebugInfo`, `cpuRendering`, `fabStyleOverrides` | Staff / developer (the last four added by 0.115) |
| `hideSocialPanel`, `socialOverlayUrl` | Social panel; the URL only applies with `-debugtools` |
| `egsZeroTrust` | Staff: load the EGS v2 store behind Cloudflare Access |
| `performanceProfile` | `{ preset, customOverrides }` |
| `showWhatsNewOnStartup`, `lastWhatsNewVersionShown`, `ftueSeen`, `v1Migrated` | |
| `externalSourcesEnabled`, `externalRescanIntervalMinutes` | Steam / Xbox import |
| `idleTimeoutMinutes` | Presence idle |
| `topBar`, `topBarHintSeen`, `topBarHintRippleCount` | Top bar layout |
| `cloudSavesEnabled` | |
| `toolsInstallDir` | Added by 0.137. Install folder for tools (null = default) |
| `startOnBootDisabledInOs`, `startOnBootPortalUncertain` | Added by 0.137. Autostart switched off outside the launcher / Linux background portal answer unknown |
| `preferredCdnOrigin` | Added by 0.137. Pinned CDN for downloads (null = automatic) |
| `autoUpdateInactiveTitles` | Added by 0.137. Auto-update titles not played for a while (paired with the `game-auto-update-inactivity` flag) |

## installations.jsonl

First line is a header, then one JSON object per write. The newest line for an `installationId` wins; an install in progress is written with `complete: false` and `pendingVersion` / `pendingTags`, then again with `complete: true` and `version` / `tags`. Deleted installs are tombstones `{installationId, writtenAt, deleted}`. The file is compacted at startup and from time to time (`installations.jsonl.prev` is the previous copy); the header's `entries` is the count at the last compaction, appends do not update it. A completed line appended by another program while the launcher is closed is adopted on the next start like the launcher's own: the game shows as installed, launches from that folder and is included in update checks.

```json
{"version":1,"writtenAt":"2026-10-14T22:52:11Z","entries":7}
{"installationId":"7C7D6290F7A428E71E3826B60AEEE13D","complete":true,"dir":"D:\\Fortnite","platform":"Windows","namespace":"fn","itemId":"d75daf91c89b49ecb110b69a7bd68996","artifactId":"afdb5a85efcc45d8ae8e406e2121d81c","version":"1.1","tags":[""],"parentInstallationId":"1061D9CB32B3BAC1ACADBB5DD155FFB3","launchCommand":"","launchExecutable":"","writtenAt":"2026-10-14T15:22:55Z"}
```

Base game entries also carry `componentSelection` (`sdMetaHash`, `selected` and `known` component ids, `governedTags`), `dependencyConfig`, `sidecar` (`revision`), and `launchCommand` / `launchExecutable` from the manifest. Other fields of the record: `mainArtifactId`, `isFab`, `prereqSha1Hash`, `lastPrereqSucceededSha1Hash`. The manifest of each installation is `<dir>\.egstore\<installationId>.manifest`. New installs get a random 128-bit id (32 upper-case hex characters, not a UUID: `8CE0EF97CDEE4101095806EB75F3D336` for a fresh Crosshair V2 install); the same item installed again gets a new one. Installs imported from the old launcher keep its installation GUID.

## Download state

`download\queue.json`: `{ "version": 1, "operations": [] }`, see [Install and Update](Flows/InstallAndUpdate.md#queue-and-resume). `download\activity.json`: per account a list of `{ key: "<namespace>:<itemId>:<appName>", kind: "installed", at: <ms> }`. `cache\disk-size-cache.json`: `{ entries: [{ app_id: { namespaceId, itemId, appName }, bytes, measured_at_ms }] }`.

## game-settings.json

```json
{
  "games": {},
  "addons": {
    "fn:4fe75bbc5a674f4f9b356b5c90567da5:Fortnite": {
      "fn:1e8bda5cfbb641b9a9aea8bd62285f73:Fortnite_Studio": false,
      "fn:d75daf91c89b49ecb110b69a7bd68996:afdb5a85efcc45d8ae8e406e2121d81c": true
    }
  },
  "cloudSaves": {}
}
```

`games` holds per-game settings (`autoUpdate`, `priorityDownload`, `additionalCommandsEnabled`, launch args, `cloudSaves`, `showNotifications`); `addons` is the [Manage add-ons](Library/Addons.md#add-on-toggles) opt-in map. 0.137 adds `pendingShortcuts` (desktop shortcuts owed), `rememberedLaunchChoices` (per game `{ playAnyway, playOffline }`, see [Game Launch](Flows/GameLaunch.md#remembered-launch-choices)) and `quixelBridgeOptOutsCleared`.

## Other locations

| Path | What |
| --- | --- |
| `%PROGRAMDATA%\Epic\UnrealEngineLauncher\LauncherInstalled.dat` | v1 install list, read by the install scan and Fab UE targets |
| `%PROGRAMDATA%\Epic\EpicGamesLauncher\Data\Manifests\*.item` | v1 item manifests, read by the install scan (`.item`, `.pending.item`, `.returned.item`) |
| `%LOCALAPPDATA%\EpicGamesLauncher\Saved\...` | v1 data, read by the v1 migration (settings, cloud save baseline) |
| `SOFTWARE\Classes\com.epicgames.launcher` (hive not resolved) | URL protocol registration, see [Deep Links](DeepLinks.md) |
| `SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{D0769F44-D459-450F-B084-CAE38062C75B}` | Uninstall entry the launcher checks for "installed copy" |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\EpicGames-<appName>` | Written for every installed game: `DisplayName`, `InstallLocation`, `Publisher` (catalog developer), `DisplayIcon` (`<launchExe>,0`), `EpicAppId` (`<namespace>:<itemId>:<appName>`), `EstimatedSize` (KB), `NoModify` and `NoRepair` `1`, `UninstallString` = `"<launcher exe>" "com.epicgames.launcher://apps/<namespace>:<itemId>:<appName>?action=uninstall"` |
| Mutex `Global\EpicLauncherV2InstallerMutex` | Held by the installer (`EpicGamesLauncherSetup.exe`) while it runs, including a self update |
| Mutex `Local\com.epicgames.eglv2-v1-removal` | v1 removal in flight |

The v1 paths are reconstructed from string pieces (`ProgramData`, `UnrealEngineLauncher`, `LauncherInstalled.dat`, `EpicGamesLauncher`, `Data`, `Manifests`); exact joining is inferred.

## Linux

0.137 Linux build, live install. Data dir `$XDG_DATA_HOME/com.epicgames.eglv2` (default `~/.local/share/com.epicgames.eglv2`), art cache `$XDG_CACHE_HOME/com.epicgames.eglv2` (default `~/.cache/com.epicgames.eglv2`). Names only; `auth/` and `storage/` are sign-in state and were not read.

```
~/.local/share/com.epicgames.eglv2/
  auth/, storage/                    sign-in state
  cache/
    disk-size-cache.json
    manifest-summaries/<installationId>.json
    prod/
      account/<accountId>/           library-cache.json, collections-cache.json, collection-items-<id>.json,
                                     playtime-cache.json, engines-cache.json, platform-availability-cache.json
      catalog-cache.json, product-art-cache.json, product-mapping-cache.json, sd-cache.json,
      store-tags-cache.json, tools-cache.json
      launchdarkly/relay-flags.json
  compat/
    runtime/pin-cache.json           { fetched_at_ms, version, url, sha512 } CDN Proton pin
    runtime/GE-Proton11-14/          Proton runtime
    compatdata/<appName>/            pfx/, pfx.lock, config_info, tracked_files, version
  device.json
  download/queue.json, activity.json
  fab/placements.jsonl (+ .prev, .tmp), detect-cache/library-walk.json, listing-meta/
  installations.jsonl, installations.jsonl.prev
  last-played.json, recently-played.json, last-version.txt
  logs/EpicGamesLauncher_<YYYY-MM-DD_HH-MM-SS>.log
  playtime/journal.json
  settings/app-settings.json, game-settings.json, window-geometry.json
  settings/account/<accountId>/app-settings.json
  shortcut-icons/<hash>.png
  telemetry/session-ever-ran.marker, in-flight/, spool/seg-<ms>-<pid>-<n>.jsonl, spool/spool.lock
  ue/custom-engines.json
  updater/
  CacheStorage/, WebKitCache/, cookies/, databases/, localstorage/, serviceworkers/,
  mediakeys/, deviceidhashsalts/, resourcemonitorthrottler/, hsts-storage.sqlite   WebKitGTK stores
~/.cache/com.epicgames.eglv2/
  images/_index.json, images/<md5>.jpg
  images/heroes/_index.json, images/heroes/<sha1>.jpg
  heroes/<sha1>.jpg
```

Fab files under `fab/` are described in [Fab Local Data](Fab/LocalData.md).

`api.json` ([Install API](InstallApi.md)) is written to the data dir while the launcher runs. Install records keep `"platform": "Windows"` for Proton titles and Unix paths in `dir` (`/home/<user>/Games/Fortnite`).

| Windows | Linux |
| ------- | ----- |
| `%LOCALAPPDATA%\com.epicgames.eglv2\` | `~/.local/share/com.epicgames.eglv2/` |
| `images\`, `heroes\` in the data dir | `~/.cache/com.epicgames.eglv2/` |
| `EBWebView\` (WebView2) | WebKitGTK stores in the data dir (list above) |
| Credential Manager `com.epicgames.eglv2.<env>` | System keyring (`auth::keyring_gate`, `EGLV2_FORCE_KEYRING`; backend not confirmed, see [Token Storage](Auth/TokenStorage.md)) |
| `C:\Users\<user>\Epic Games` default install folder | `~/Games` |
| ARP entry `EpicGames-<appName>` | none |
| v1 data under `%PROGRAMDATA%\Epic` | `$XDG_DATA_HOME/Epic` (`~/.local/share/Epic`, candidate `linux_xdg_data`; see [V1 Import](Library/V1Import.md)) |
| | `compat/` Proton runtimes and prefixes |
| | `$XDG_RUNTIME_DIR/com.epicgames.eglv2-data-removal/` (`handoff.json`, `sweep.lock`) |

## Remove launcher data (0.137)

Settings > "Remove launcher data" ("Signs you out and resets the launcher to a first run"; `eglv2_lib::data_removal`). The launcher stays installed.

1. `get_launcher_data_removal_preview` returns `LauncherDataRemovalPreview`:

```json
{
  "refusals": [],
  "removed": [
    { "kind": { "kind": "dataRoot" }, "path": "/home/<user>/.local/share/com.epicgames.eglv2", "entryName": null },
    { "kind": { "kind": "credential", "credential": { "kind": "sessionToken", "environment": "prod" } }, "path": null, "entryName": "com.epicgames.eglv2.prod" }
  ],
  "kept": [],
  "content": [
    { "kind": "game", "title": "Fortnite", "path": "/home/<user>/Games/Fortnite", "sizeBytes": 98765432100 }
  ],
  "packageRemoval": null
}
```

_Shape from client (frontend mock data, Linux paths substituted)._

| Field | Values |
| ----- | ------ |
| `removed[].kind.kind` | `dataRoot`, `artCaches`, `browserData`, `appPreferences`, `fabLibrary`, `autostartEntry`, `credential` (`sessionToken` + `environment`, `proofOfPossessionKey`) |
| `kept[].reason` | `isolatedRun`, `outsideDataRoot` |
| `content[].kind` | `game`, `app`, `engine`, `fabLibrary`, `compatPrefix`, `orphanCompatPrefix` |
| `refusals[]` | `gameRunning`, `editorRunning`, `savesSyncing` (with `appId`, `title`), `isolatedOnDefaultRoot`, `sweepRunning` |
| `packageRemoval` | `deb` (`debCommand`), `appImage` (`appImagePath`), else null |

2. `remove_launcher_data { deleteContent, surface }` ("Remove and exit"; "Also delete my games, apps and other content listed below"). Errors `LAUNCHER_DATA_REMOVAL_REFUSED`, `LAUNCHER_DATA_REMOVAL_ISOLATED_DEFAULT_ROOT`, `LAUNCHER_DATA_REMOVAL_IN_PROGRESS`.
3. The launcher signs out, stops its work, writes a hand-off (`handoff.json`: `version`, `parentPid`, `dataRoot`, `artCacheRoot`, `extraRoots`, `home`, `defaultInstallDir`, `toolsInstallDir`, `keptUnderRoot`, `choice` (`keep` / `delete` + `keptDirs`), `isolated`, `savedStateDir`, `preferencesPlist`, `bundleId`) and exits; a sweep deletes the paths after the parent is gone and records `SweepResult` (`version`, `left`, `abandoned`, `parentOutlivedWait`). Kept games can be adopted again by the [install scan](Library/V1Import.md) (inferred).

Paths are confined: nothing outside the data root, the art cache and the listed content is removed (`data_removal::confine`, `LauncherData.ConfinementRefused`; reasons `no_parent`, `ancestor_of_data_root`, `default_install_dir`, `tools_install_dir`, `outside_allowed`, `unresolvable`). A launcher started with isolated credentials only removes its own data folder.

