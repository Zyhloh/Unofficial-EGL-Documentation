# Self Update

EGL v2 updates itself with the Tauri updater (signed setup on Windows, AppImage or `.deb` on Linux; minisign public key `C39BFB6A058EE12B`, `installMode: quiet`). Whether and to what version it updates is decided by flags from the [Deck relay](../EpicGames/DeckService/Features/Evaluate.md), with a CDN file as fallback / emergency switch. Code: `eglv2_lib::commands::updater` (submodules `idle_apply`, `local_bundle`, `manifest_url`, `startup_target`, `installer_result`, `active_downloads`), `eglv2_lib::stable_target`, `eglv2_lib::self_update_boot_gate`, `commands::update_swap_splash` (Windows), telemetry `eglv2_lib::telemetry::selfupdate_events`; frontend `features/updates`.

## Inputs

| Input | Source |
| --- | --- |
| `self-update-mode` | Flag: `encouraged` (bottom bar "update and restart"), `forced` (required), `disabled` (default) |
| `self-update-target-version` | Flag: exact version incl. `+g` hash, e.g. `0.95.2+gfa9ad49`. Must differ from the running version; older means roll back |
| `self-update-cdn-base-urls` | Flag: list of CDN bases tried in order |
| `self-update-forced-hold-minutes` / `self-update-lazy-hold-minutes` | Flags: random start delay 0..N minutes (defaults 15 / 60) |
| `self-update-idle-apply-minutes` | Flag, added in 0.137: a downloaded lazy update installs itself after the machine has been idle this long with no launcher window in front (Windows and macOS; 0 = off, clamped to 5..1440). `eglv2_lib::commands::updater::idle_apply`, events `SelfUpdate.Lazy.IdleApply*` |
| Stable target | [Stable Target](#stable-target) file on the CDN |
| Release channel | `stable` (default), `stage`, `canary`, `manual` (opt out). Sent as `releaseChannel` on the LaunchDarkly `machine` context so flag rules target cohorts. `get_release_channel` / `set_release_channel`, event `release-channel-changed-event` |

## Stable target

URL: https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2/stable-target.json \
Method: GET \
Auth Required: No

```json
{
  "version": "0.95.2+gfa9ad49",
  "mode": "encouraged",
  "emergencyOverride": false
}
```

Live on 18 December 2026: `{"version":"0.137.0+gee72a20","mode":"encouraged","emergencyOverride":false}`, while the relay served `self-update-mode` `forced` with the same target version (the flags win; the file only matters with `emergencyOverride` or empty flags). Launcher log: `stable target read emergency_override=false category=SelfUpdate.StableTarget.Read available_version=0.137.0+gee72a20 mode=Encouraged`.

`StableTargetFile`: `version`, `mode` (`encouraged` / `forced` / `disabled`), `emergencyOverride`. 0.137 reads `EGL_STABLE_TARGET_URL` instead of the built-in URL when overrides are enabled and armed (`stable target: EGL_STABLE_TARGET_URL set but refused, overrides not both enabled and armed`). With `emergencyOverride` on it can bring its own CDN base (frontend reads `cdnBaseUrl`) and wins over empty flags. Read at boot (`stable target read emergency_override=false ... mode=Encouraged`), again by `check_for_launcher_update` (the manual "Check now"), exposed by `get_stable_target` and `stable-target-changed-event`. CDN failure keeps the last answer.

## Build info

For each CDN base the frontend builds:

```
{cdnBase}/{urlencode(targetVersion)}/{platformDir}/buildinfo.json
```

`platformDir`: `Windows` (`windows-x86_64`), `macOS` (`macos-aarch64`), `Linux/deb` or `Linux/appimage` (from `get_linux_install_flavor`). In 0.137 the URL list is composed in Rust (`commands::updater::manifest_url::{compose_all, platform_dir}`).

URL: https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2/0.95.2%2Bgfa9ad49/Windows/buildinfo.json \
Method: GET \
Auth Required: No

_Example Response_

```json
{
  "platforms": {
    "windows-x86_64": {
      "url": "https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2/0.95.2%2Bgfa9ad49/Windows/EpicGamesLauncherSetup.exe",
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6..."
    }
  },
  "pub_date": "2026-10-14T14:43:55Z",
  "version": "0.95.2+gfa9ad49",
  "notes": "EGL v0.95.2+gfa9ad49"
}
```

Linux (live, 0.137):

URL: https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2/0.137.0%2Bgee72a20/Linux/appimage/buildinfo.json \
Method: GET \
Auth Required: No

```json
{
  "version": "0.137.0+gee72a20",
  "notes": "EGL v0.137.0+gee72a20",
  "pub_date": "2026-12-16T02:48:03Z",
  "platforms": {
    "linux-x86_64": {
      "url": "https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2/0.137.0%2Bgee72a20/Linux/EpicGamesLauncher-x86_64.AppImage",
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6..."
    }
  }
}
```

`Linux/deb/buildinfo.json` is the same with `.../Linux/EpicGamesLauncher-x86_64.deb`. The AppImage signature's trusted comment names `epic-games-launcher_0.137.0+gee72a20_amd64.AppImage`. The Windows `buildinfo.json` for 0.137 was also published (`pub_date` `2026-12-16T02:48:19Z`).

Standard Tauri updater static JSON. `signature` is a base64 minisign signature over `EpicGamesLauncherSetup-<version>-windows-x86_64.exe`. The Rust side probes each manifest URL in order (`No matching update at this endpoint; trying next`, `Matching update found`).

## Flow

1. Boot: `self_update_boot_gate` waits for a running installer (`Global\EpicLauncherV2InstallerMutex`, marker `self-update-applied.json`, up to a timeout) before claiming the instance. `apply_pending_update_at_startup` installs a bundle that was downloaded earlier if it still matches the target and signature; otherwise it is deleted (`[self-update/startup] ...`). Dev builds and `EGL_DISABLE_SELF_UPDATE` / `-disable-self-update` skip all of this.
2. Flags hydrate (LaunchDarkly), the stable target is read, the frontend store computes a decision (`none`, encouraged, forced).
3. Download after the random hold: `download_update_only` (lazy, `{ targetVersion, manifestUrls, userInitiated, staffPatch }`) or `download_forced_only` (forced). The setup is staged on disk with its metadata (`get_pending_update_info`).
4. Install: `install_pending_update` (`{ expectedFlow }`) runs the setup quietly. During the swap `EpicGamesLauncherUpdate.exe` (copied to `update-splash\EpicGamesLauncherUpdate-<version>.exe`) shows a splash: args `--close-file`, `--ready-file`, `--show-file`, `--timeout-ms 120000`, `--idle-timeout-ms 300000`, `--message`. The launcher then relaunches (`relaunch_installed_app`).
5. `discard_pending_update` drops a stale bundle when the target moves.

Staff tools: `-patch-to-version=<version>` (+ `-patch-lazy`) and the EG Staff pane call `download_and_install_update` / start a lazy staff patch; `-self-update-dev` lets a local build hand off to an installed bundle.

## Windows installer

0.137 (Windows, `EpicGamesLauncherSetup.exe` from `buildinfo.json`, 215 MB). Not NSIS: a Rust installer (`crates/installer-engine`) whose PE is followed by one zstd frame holding a tar of the install folder, then an `EPICPAYLOAD` trailer carrying a PKCS#7 signature.

| Payload file | |
| --- | --- |
| `EpicGamesLauncher.exe` | The launcher. Named like the v1 launcher on purpose, so third-party launchers that look for that process name still recognise it; the installer therefore never identifies the launcher by name alone, only by an image inside the install folder |
| `EOSSDK-Win64-Shipping.dll` | EOS SDK `1.20.4430.0-61418765@LauncherV2` |
| `EpicGamesLauncherUpdate.exe`, `EpicGamesLauncherMigrate.exe` | Update splash and v1 removal |
| `Overlay/Win64/` | Social overlay runtime (CEF, SwiftShader, Vulkan loader) |
| `Engine/`, `xaudio2_9redist.dll`, `resources/ThirdPartyNotices.txt` | |

Settings embedded in the installer:

| Key | Value |
| --- | --- |
| Product | `Epic Games Launcher`, manufacturer `Epic Games, Inc.`, upgrade code `{D0769F44-D459-450F-B084-CAE38062C75B}`, version `0.137.0` |
| Install folder | Per user: `%LOCALAPPDATA%\Epic Games\Launcher` (max path 260) |
| Registry | Uninstall entry (`DisplayName`, `InstallLocation`, `EstimatedSize`) under HKCU, `SOFTWARE\Epic Games\EpicGamesLauncher` (`AppDataPath`, `InstalledVersion`, `INSTALLDIR`) |
| URL protocol | Registers `com.epicgames.launcher` under `HKCU\Classes` (the same scheme the v1 launcher claims; the launcher re-claims it on every start) |
| Data root | Derived from the Tauri identifier `com.epicgames.eglv2`, used to clean up on uninstall |
| Shortcuts | Start menu and desktop, `Epic Games Launcher`; old `EGLv2` shortcuts are removed |
| Running launcher | Closed with `WM_CLOSE`, then terminated after 15 s |
| Window | 1280x720, no decorations (same size as the launcher window) |
| Telemetry | [Data Router](../EpicGames/DataRouterService/DataRouter/SendData.md) `https://datarouter.ol.epicgames.com/datarouter/api/v1/public/data`, app id `EpicLauncherV2InstallerWindows` (`EpicLauncherV2InstallerMac` on macOS), User-Agent `{app_id} AppVersion={app_version}`, 5 s timeout |
| Mutex | `Global\EpicLauncherV2InstallerMutex` |

## Linux

Added with the Linux build (0.137, platform-specific code):

- Flavor: `detect_linux_install_flavor` / `is_dpkg_managed` decide `deb` or `appimage` (a `dpkg` probe, `SelfUpdate.DpkgProbe*`); anything else gets no bundle (`Linux install is neither a .deb nor an AppImage; no update bundle`, `SelfUpdate.LinuxFlavorUnsupported`).
- Package: `.deb` or AppImage only. AppImage: the updater rewrites the running AppImage file (`APPIMAGE` path, `SelfUpdate.AppImagePathUsed`, `SelfUpdate.AppImageRenamed` / `AppImageRenameFailed`, `SelfUpdate.AppImageRelaunchFailed`); `APPDIR` / `APPIMAGE` are checked against the running binary. The restart into the new file goes through `eglv2_lib::child_launch::restart_appimage`.
- deb: installed through `pkexec`, with `zenity --password` / `kdialog` as the password prompt (`Enter your password to install the update:`).
- No `EpicGamesLauncherUpdate.exe` splash and no installer mutex; downloads are staged in the `updater/` folder of the data root (`~/.local/share/com.epicgames.eglv2/updater`), the forced bundle under `updater/forced-bundle`, and reaped after the next start (`[updater-reaper] Removed last session's forced update bundle (#3737)`, `SelfUpdate.ForcedBundleReaped`).

Observed on 16 December 2026: forced update `0.136.1+g832208c` -> `0.137.0+gee72a20` (`SelfUpdate.Completed install_trigger="forced" result="success"`, `SelfUpdate.StageResult stage="confirm" mode="boot"`).

Other 0.137 additions: interrupted bundle downloads resume (`fetch_bundle_resuming`, `SelfUpdate.BundleResumeRefused`), a free-space check before staging (`ensure_staging_has_room_for`), a failed-apply budget (`SelfUpdate.ApplyBudgetExhausted`, `apply_failures_path`), the installer's result file read back on the next start (`installer_result`, Windows), `-patch-to-version` against a local bundle (`local_bundle`), and `begin_self_update_session` (IPC).

## What's new

`fetch_whats_new` (`{ cdnBase, locale }`) reads `{cdnBase}/patch-notes/{locale}.json` (cdnBase must be https and on an allowed host; falls back to `en`). Shown when `whats-new-modal-enabled` is on.

URL: https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2/patch-notes/en.json \
Method: GET \
Auth Required: No

```json
[
  {
    "version": "0.95.2",
    "date": "2026-10-14",
    "changes": [
      {
        "category": "fix",
        "title": "Sign-in",
        "description": "Fixed a bug that caused sign-in to fail after migrating from the old launcher."
      }
    ]
  }
]
```

Categories seen: `fix`, `enhancement`. Since at least 0.117 each change has only `category` and `title` (no `description`):

```json
[
  {
    "version": "0.137.0",
    "date": "2026-12-16",
    "changes": [
      {
        "category": "enhancement",
        "title": "The install dialog now shows the available disk space, in order to help you manage your device's storage."
      }
    ]
  }
]
```

Live on 18 December 2026 the `en` file lists 20 releases, `0.117.0` (2026-11-17) to `0.137.0` (2026-12-16); there are no entries for 0.116 and 0.119. 0.136.1 turned the automatic What's New overlay off (it stays reachable from Settings > About or the version number; `whats-new-modal-enabled` is served `false`).

Behaviour changes in the published notes, 0.117 to 0.137 (paraphrased):

| Version | Changes |
| --- | --- |
| 0.117.0 | Remove launcher data from Settings on every platform; Linux tray icon in every build; repeated repair failures say the PC may be damaging files; late browser sign-in no longer leaves the user signed out |
| 0.118.0 | Default install location for tools; sign-in link offered when the browser does not open; hidden / deprecated add-ons hidden and blocked; Rewards and balance submenu; DLC kept in step with its game; Fab downloads restored after restart |
| 0.120.0 | Downloaded launcher update installs when the computer is idle; Uninstall in Downloads; launcher uninstall lets the user pick what to delete; move a game's folder |
| 0.121.0 | Get started cards in Unreal Engine Projects; a newer update takes over a paused one; download state fixes |
| 0.122.0 | Fab refund policy link; Linux desktop shortcuts for games; Tools split into two tables; pending launcher link kept across a restart before sign-in |
| 0.123.0 | Tag filter suggestions; launches no longer fail when the account service is unreachable |
| 0.124.0 | Install a missing engine from a project; launcher update downloads resume; Try Again / Launch Anyway on prerequisite failure; Linux Wayland Error 71 crash fixed |
| 0.125.0 | Social Panel can be undocked; notification summaries; duplicate launches fixed |
| 0.126.0 | Unknown-engine projects open with any engine; second game copy prevented |
| 0.127.0 | Downloads pause while the launcher's drive is full; verifying a launchable add-on checks the main game; 'Play offline' when sign-in is impossible at launch |
| 0.128.0 | macOS checkout pop-up and Linux tray / notification restore fixes |
| 0.129.0 | Linux: GE-Proton 11 supported, GE-Proton11-14 used |
| 0.130.0 | Install asks only for the game's size in free space; offline launch dialogs remember the choice per game |
| 0.131.0 | Linux: uninstall offers to delete the Proton prefix |
| 0.132.0 | UE installs include templates by default; Fab "files in use" message |
| 0.133.0 | UE 5.9 shown as a release; projects ordered like the editor; cloud saves no longer prompt for an empty folder |
| 0.134.0 | Copy details on installer errors; slow cloud save downloads continue in the background; add / remove apps in the Library from Settings |
| 0.135.0 | 'Uninstalling' state; each UE tool release as its own entry; background cloud save progress |
| 0.136.1 | Downloads show retries; What's New no longer opens automatically; macOS single-instance fix |
| 0.137.0 | Install dialog shows free disk space; scroll while dragging in the queue; older Twinmotion editions in Develop |

## v1 migration

The UE-based launcher ("v1") is detected (`detect_previous_launcher`) and imported on first run:

1. `run_v1_migration`: install scan of v1 item manifests and `LauncherInstalled.dat`, sign-in carry-over (see [V1 Carryover](Auth/V1Carryover.md)), play history (`ImportScan.V1PlayHistoryCarried`), Fab vault import (`fab_migration`), cloud save baselines. Runs once per session (`Previous-launcher migration already ran this session; replaying its report`).
2. `preview_v1_settings_migration` / `run_v1_settings_migration`: carry settings (`[<account>_Portal.SaveSync]` per-game cloud save switches, game settings).
3. Removal (Windows): `v1_uninstall_offer` -> `prepare_v1_removal` -> `run_v1_uninstall` spawns `EpicGamesLauncherMigrate.exe` (args `--close-v1 --relaunch` to close v1; `--v1-uninstall --await-pid <pid> --await-timeout-ms <ms> --result-file <path> --archive-dir <dir> --in-flight-mutex <name>` to remove it), guarded by `Local\com.epicgames.eglv2-v1-removal`. `decline_v1_uninstall` records a decline. The env vars `EGL_V1_UNINSTALL_FOR_REAL` and `EGL_V1_DISPOSAL` touch this path; their exact effect was not traced. 0.137 adds the `v1-demolition-enabled` flag (served `false`): with a `missing` pre-check verdict it removes v1 by hand when its installer is gone instead of `msiexec /x`.
