# External Library Sources

Games from other stores, and apps added by hand, shown in the library (`eglv2_lib::external_library`). IPC: `get_external_library`, `get_external_source_states`, `set_external_source_enabled { source, enabled }`, `start_external_discovery { source }`, `launch_external_game { id }`, `hide_external_item { id }`, `unhide_external_item { id }`, `get_external_game_metadata { source, title }`. Changes are announced with the payload-free `external-library-updated-event`; the frontend then re-reads `get_external_library`.

## Sources

| Source | Discovery | Network |
| ------ | --------- | ------- |
| `steam` | Local: Steam install root, `steamapps/libraryfolders.vdf`, then each folder's app manifests | None. Launch hands off to `steam://rungameid/<id>` |
| `xbox` | Local: installed packages via the Windows package manager, `AppxManifest.xml` / `MicrosoftGame.config`, Xbox game roots, older titles recognised through Gaming Services (`legacy_recognition`) | None. Launch through `shell:AppsFolder\<AUMID>`. Windows only |
| `manual` | Added in 0.137. Files the user picks (`add_manual_application`) | None. Started directly |

Results are stored in `external-library.json`. A background rescan runs on an interval (`externalRescanIntervalMinutes` setting, `externalSourcesEnabled` per source). Entries on drives that are temporarily unreachable are retained (`ExternalLibrary.UnreachableEntriesRetained`).

Types (0.137): `ExternalGame { id: { source, storeId }, title, installDir, sizeOnDisk, availability, coverArtUrl, coverArtSourcePath }`, `availability` `notInstalled`, `launchable`, `unreachable`; `ExternalSourceState { source, enabled, discovering, lastOutcome }`, `lastOutcome` `{ kind: completed, gameCount, storePresent }` or `{ kind: failed, reason }` (`permissionDenied`, `recordsUnreadable`, `internal`). Steam cover art comes from Steam's own cache (`appcache/librarycache/<appId>/.../library_capsule.jpg`, `ExternalLibrary.SteamCoverArtResolved`), Xbox tiles from the package. Known non-game Steam app ids (e.g. `228980`, Steamworks Common Redistributables) are dropped (`ExternalLibrary.SteamManifestDiscarded`). A re-scan whose store records did not change is skipped (`ExternalLibrary.BackgroundRescanUnchanged`).

### Steam on Linux

Roots probed under the home folder, deduplicated by resolved path (`Skipping Steam root that resolves to an already-probed path candidate=~/.steam/root resolved=~/.local/share/Steam`):

```
.local/share/Steam
.steam/steam
.steam/root
.steam/debian-installation
.var/app/com.valvesoftware.Steam/.local/share/Steam      Flatpak
.var/app/com.valvesoftware.Steam/.steam/steam
.var/app/com.valvesoftware.Steam/.steam/root
steam/common/.local/share/Steam                         Snap, relative to the snap folder (base from SNAP_USER_DATA, inferred)
steam/common/.steam/steam
steam/common/.steam/root
```

Live: one root, 12 games found. Launch hands off to `steam://rungameid/<id>` (through the host `xdg-open`, inferred from the AppImage shim).

## Manual applications (0.137)

Settings > "Add an app" ("Add an app on this device to your library. Epic Games launches it but doesn't manage or update it."; `eglv2_lib::external_library::manual`).

| IPC | Args |
| --- | ---- |
| `add_manual_application` | `path` (from a file picker, filter "Applications") |
| `remove_manual_application` | `id` ("Nothing on your device is deleted") |

Rejected picks: `notAnApplication`, `notExecutable`, `unreadable`, `isTheLauncher`, `installedByEpic` (a file inside a game the launcher installed). Entries are per account, `settings/account/<accountId>/manual-applications.json`:

```json
{
  "version": 1,
  "entries": [
    { "id": "<manual store id>", "path": "/home/<user>/Applications/Example.AppImage", "title": "Example", "addedAt": "2026-12-18T12:00:00Z" }
  ]
}
```

_Shape from client (`StoredRecord`, `StoredEntryRef`); `path` is stored as native path bytes when it is not valid UTF-8 (`RawPath`)._ The id is derived from the path (`manual::identity::manual_store_id`). Availability: `launchable`, `notInstalled` ("File not found") or `unreachable` ("Can't reach file", drive or share offline). Icons are extracted to a cache (`manual::icon::IconCache`, PNG). Launch errors: `notFound`, `needsElevation`, `startFailed`, `notExecutable`, `notAnApplication`, `unreadable`. Playtime is not tracked for manual apps ("Activity isn't tracked for apps you add").

## Metadata

`get_external_game_metadata` looks titles up on IGDB (`https://api.igdb.com/v4/games`, `Client-ID` + `Authorization: Bearer` headers) with an app token minted from Twitch (`https://id.twitch.tv/oauth...`, client credentials from build-time `EGL_IGDB_CLIENT_ID` / `EGL_IGDB_CLIENT_SECRET`). Fields read: `name`, `summary`, `first_release_date`, `genres`, `involved_companies` (`IgdbGame`, `IgdbGenre`, `IgdbCompany`, `IgdbInvolvedCompany`). Results are cached in `igdb-metadata-cache.json`.

## Partner titles

EA app and Ubisoft Connect titles (`ea_app`, `ubisoft_connect`) are not external sources: they are Epic library items whose catalog attributes name a partner provider and go through the partner flow (`get_partner_titles`, `begin_partner_client_acquisition`, ...). The partner client installers come from the [Launcher Content Build](../../EpicGames/LauncherService/Assets/LauncherContent.md).
