# Linux

The Linux build of the launcher (first seen with 0.137.0+gee72a20). Same Rust crate `eglv2_lib` and React frontend as Windows; Tauri runs on WebKitGTK instead of WebView2. Windows games run through Proton. Everything below is from the AppImage, its unstripped binary and a live install (Fortnite played through Proton) unless marked inferred.

## AppImage

Built with linuxdeploy on Ubuntu 22.04 (`ThirdPartySoftware-appimage-ubuntu.cdx.json`: "the Ubuntu 22.04 libraries it carries", 91 components).

```
AppRun                                  linuxdeploy script: sources the hooks, execs AppRun.wrapped
AppRun.wrapped
apprun-hooks/linuxdeploy-plugin-gtk.sh        GTK_THEME (Adwaita light/dark from the portal or gsettings), GDK_BACKEND=x11, GTK_*/GIO_*/GDK_PIXBUF_* paths into $APPDIR
apprun-hooks/linuxdeploy-plugin-gstreamer.sh  GST_PLUGIN_* paths into $APPDIR (bundled plugins only)
epic-games-launcher.desktop             -> usr/share/applications/epic-games-launcher.desktop
epic-games-launcher.png, EpicGamesLauncher.png, .DirIcon
usr/bin/EpicGamesLauncher               main binary (ELF x86-64, 263 MB, symbols and DWARF kept)
usr/bin/xdg-open                        shim: strips $APPDIR from the environment and runs the host's xdg-open (the bundled Ubuntu 22.04 xdg-open did nothing on KDE Plasma 6)
usr/lib/epic-games-launcher/libEOSSDK-Linux-Shipping.so   EOS SDK 1.20.4430.0-61418765@LauncherV2
usr/lib/epic-games-launcher/resources/ThirdPartyNotices.txt, ThirdPartySoftware-appimage-ubuntu.cdx.json
usr/lib/libEOSSDK-Linux-Shipping.so     second copy, same version string, different size
usr/lib/libwebkit2gtk-4.1.so.0, x86_64-linux-gnu/webkit2gtk-4.1/{WebKitWebProcess,WebKitNetworkProcess}
usr/lib/libjavascriptcoregtk-4.1.so.0, libsoup-3.0.so.0, gtk-3.0/, gstreamer-1.0/, gdk-pixbuf-2.0/, ...
usr/share/epic-games-launcher/fontconfig/fonts.conf
usr/share/applications/, usr/share/icons/hicolor/{16..256,scalable}/
```

Bundled UI stack: WebKitGTK `webkit2gtk` 2.50.4 (4.1 API), GTK 3.24.33, libsoup 3.0.7, GStreamer 1.20.3, GLib 2.72.4. `get_runtime_versions` returns `{ webview, overlayVersion, overlayOwner }`; on Linux `webview` is the WebKitGTK version (inferred; the mock data shows a WebView2 version).

The desktop entry is `Exec=EpicGamesLauncher %u`, `MimeType=x-scheme-handler/com.epicgames.launcher;`, `StartupWMClass=EpicGamesLauncher`. The data removal dialog names two package kinds, `deb` ("To remove the launcher itself, run:" + `debCommand`) and `appImage` (`appImagePath`), so a `.deb` exists besides the AppImage.

Environment the launcher reads on Linux (names in the binary): `APPDIR`, `APPIMAGE`, `FLATPAK_ID`, `SNAP_USER_DATA`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`, `XDG_CONFIG_HOME`, `XDG_RUNTIME_DIR`, `XDG_ACTIVATION_TOKEN`, `DESKTOP_STARTUP_ID`, `EGL_GDK_BACKEND`, `EGL_LINUX_GL` / `EGLV2_LINUX_GL`, `EGLV2_LINUX_WEBKIT_SKIA_COMPOSITION` (WebKit `WEBKIT_USE_SKIA_FOR_COMPOSITION`, `LIBGL_ALWAYS_SOFTWARE`, `__EGL_VENDOR_LIBRARY_FILENAMES` sit next to them; inferred: GL / compositing switches for the webviews), `EGLV2_FORCE_KEYRING`. The AppImage hook forces `GDK_BACKEND=x11`, yet a live run on a Wayland session logged `Linux shell compositing hole installed (paint + click-through) backend=Wayland` (`Webview.Hole.Installed`).

Child processes (games, Proton, `xdg-open`) get the AppImage's own variables removed first (`child_launch::appimage_env`): `APPDIR`, `ARGV0`, `OWD`, `LD_LIBRARY_PATH`, `GTK_*`, `GDK_*`, `GIO_*`, `GST_*`, `GSETTINGS_SCHEMA_DIR`, `FONTCONFIG_FILE`, `XDG_DATA_DIRS`, `XDG_CONFIG_DIRS`, `PYTHONHOME`, `LOCPATH`, `GCONV_PATH`, `QT_PLUGIN_PATH` (list from one string run next to the scrub code; exact per-variable handling inferred).

## Folders

| What | Path | Windows equivalent |
| ---- | ---- | ------------------ |
| Data dir | `$XDG_DATA_HOME/com.epicgames.eglv2`, default `~/.local/share/com.epicgames.eglv2` (`data root resolved source=environment`, `App.Startup.DataRootResolved`) | `%LOCALAPPDATA%\com.epicgames.eglv2` |
| Art cache | `$XDG_CACHE_HOME/com.epicgames.eglv2`, default `~/.cache/com.epicgames.eglv2` (`images/`, `images/heroes/`, `heroes/`, each with `_index.json`) | `images\`, `heroes\` in the data dir |
| Default install folder | `~/Games` (`defaultInstallDir`) | `C:\Users\<user>\Epic Games` |
| Data removal hand-off | `$XDG_RUNTIME_DIR/com.epicgames.eglv2-data-removal/` (`handoff.json`, `sweep.lock`) | |

Layout of a live data dir: see [Local Data](LocalData.md#linux). WebKitGTK keeps its own stores in the data dir (`CacheStorage/`, `WebKitCache/`, `cookies/`, `databases/`, `localstorage/`, `serviceworkers/`, `mediakeys/`, `deviceidhashsalts/`, `resourcemonitorthrottler/`, `hsts-storage.sqlite`); `auth/` and `storage/` hold sign-in state and are not documented here.

## Builds and platforms

At startup the Linux build resolves its build-platform tiers: `Linux build-platform tiers resolved host_platform=Linux build_platforms=["Linux", "Windows"]` (`App.Startup.BuildPlatformTiersResolved`).

- **Availability probe**: library titles are sent in paced batches to [Batch App Info](../EpicGames/LauncherService/Assets/AppInfo.md) with `platform` = `Linux` (`POST .../launcher/api/public/assets/platform/Linux/label/Live/appInfo`, `Library.Availability.*`, `platform-availability-event`). Live (2026-12-18): 20 owned titles including Fortnite, `200 []`; no Linux builds.
- **Build info, manifests, update checks**: titles without a Linux build use the Windows build. Every [Get Asset (v2)](../EpicGames/LauncherService/Assets/GetAssetV2.md) the Linux launcher sent in a week of logs was `.../assets/v2/platform/Windows/...`. Fortnite on `platform/Linux` answers `404 errors.com.epicgames.launcher.download_info_not_found` (30006). Install records keep `"platform": "Windows"`.
- [Launcher Content Build](../EpicGames/LauncherService/Assets/LauncherContent.md) (partner client installers) answers `404 download_info_not_found` for `platform/Linux`; the EA app / Ubisoft Connect hand-off is a Windows feature.
- [Install API](InstallApi.md) `queryManifestInfo` requests naming `Windows` are answered for the host platform instead (`Install API: queryManifestInfo names a platform other than the host; ignoring it`, `InstallApi.ForeignPlatformIgnored`).
- Prerequisites (`prereqPath`) are not run: `Prerequisite execution skipped on a non-Windows platform` (`Download.PrereqSkippedNonWindows`).

Feature flags that block titles on Linux (Deck relay, values on 2026-12-18):

| Flag | Value | Effect |
| ---- | ----- | ------ |
| `fortnite-linux-unavailable` | `false` | When on, install and launch of Fortnite, its add-ons and UEFN are refused (`fortnite-linux-unavailable-event { appId, action: launch / install }`, "Fortnite is not available on Linux yet"). Off: `Fortnite family launch on Linux allowed: fortnite-linux-unavailable is off` (`Compat.FortniteLinuxAllowed`) |
| `linux-unavailable-apps` | `[]` | List of `namespace:itemId:appName` keys; listed titles show "{{title}} is not available on Linux" (`assets/linux-unavailable-apps.js` parses the list, keeping only three-part keys) |

## Proton

Windows payloads are wrapped in Proton (`eglv2_lib::compat`). `compat::should_wrap` decides per executable; `compat::exe_arch` / `compat::wow64_required` decide `PROTON_USE_WOW64`.

### Runtime

| Item | Value |
| ---- | ----- |
| Built-in pin | `GE-Proton11-14`, `https://github.com/GloriousEggroll/proton-ge-custom/releases/download/GE-Proton11-14/GE-Proton11-14-x86_64.tar.gz` (`compat::runtime::builtin_pin`) |
| CDN pin | [Linux Manifest](../EpicGames/LauncherService/Installer/LinuxManifest.md) `proton_version` / `proton_url` / `proton_sha512` (`fetch_cdn_pin`); cached in `compat/runtime/pin-cache.json` `{ fetched_at_ms, version, url, sha512 }` |
| Override | `EGL_PROTON_PIN` (`override_pin`) |
| Install folder | `<data dir>/compat/runtime/<version>/` (`proton`, `files/`, `protonfixes/`, `toolmanifest.vdf`, `compatibilitytool.vdf`, `version`, ...) |

The newer pin wins: the linux-manifest still pins `GE-Proton10-34` (it is the old launcher's Proton script manifest), so the launcher logs `EGLv1's Proton pin is older than the built-in one; keeping the built-in cdn=GE-Proton10-34` (`Compat.ProtonCdnPinOlder`). Pin and redirect URLs are validated (`validate_pin_source`, `validate_redirect_url`, https only). The tarball is checked against `sha512`, unpacked, and the runtime root located inside it (`acquire::verify_sha512`, `extract`, `locate_runtime_root`); free space is checked first (`preflight_disk`).

Flow seen live (first Fortnite launch on a clean install):

1. `launch_game` refused: `Proton launch refused: no runtime installed` (`Compat.LaunchRefusedNoRuntime`, error `PROTON_RUNTIME_MISSING`); `proton-runtime-required-event`, the "One-time setup" dialog ("To play Windows games on Linux, we need to install a few extra components.").
2. `install_proton_runtime { appId }`: `Acquiring Proton runtime` (`Compat.ProtonAcquiring`), download from GitHub (redirected to `release-assets.githubusercontent.com`, 598,620,532 bytes), `proton-install-progress-event` phases `downloading`, `verifying`, `extracting`; `cancel_proton_install` stops it.
3. `Proton runtime installed` (`Compat.ProtonInstalled`, about 13 s after the download started), then the launch is replayed.
4. Later launches: `Proton launch: resolved runtime stale=false` (`Compat.RuntimeResolved`); a newer pin is installed in the background (`spawn_background_upgrade`, inferred from the name).

### Prefix

One prefix per game: `<data dir>/compat/compatdata/<appName>/pfx` (Fortnite: `compat/compatdata/Fortnite/`, with `pfx/`, `pfx.lock`, `config_info`, `tracked_files`, `version` = `11.0-100`). The folder is the `appName` of the app's `AppId` as is (`compat::compat_data_dir`, joined with `safe_join`; a name that is not a single path component or holds `/` or `\` fails with "Expected a single game directory name"); launch (`CompatProfile::new`), `get_compat_prefix_size` and uninstall (`prefix::after_uninstall`) take the `appName` straight from the `AppId` they are given, with no parent lookup on the way, so a prefix is never shared with a base game by these paths. A prefix path through a symbolic link (the folder or its `pfx`) is refused ("Game prefix path contains a symbolic link"). An existing prefix counts only if it is a real directory with at least one entry (`compat::prefix::existing_prefix`). `get_compat_prefix_size { appId }` sizes it for the uninstall dialog, which offers "Also delete compatibility data" ("This can include saved games that aren't backed up to the cloud."); an uninstall without it keeps the prefix (`Compat.UninstallPrefixAbsent` / `UninstallPrefixDeleteFailed`). Launcher data removal lists prefixes as content (`compatPrefix`, `orphanCompatPrefix`).

### Wrapped launch

```
Wrapping a Windows payload for Proton proton=~/.local/share/com.epicgames.eglv2/compat/runtime/GE-Proton11-14/proton prefix=~/.local/share/com.epicgames.eglv2/compat/compatdata/Fortnite/pfx first_run=false wow64=false
```

The game runs as `<runtime>/proton waitforexitandrun <exe> <args>`. Variables named next to the wrap code: `STEAM_COMPAT_DATA_PATH`, `STEAM_COMPAT_INSTALL_PATH`, `STEAM_COMPAT_CLIENT_INSTALL_PATH`, `PROTON_USE_WOW64`, `VKD3D_CONFIG` (`descriptor_heap` / `no_descriptor_heap`); and a set it treats as user debug switches: `STEAM_COMPAT_PROTON_LOG`, `PROTON_LOG_DIR`, `PROTON_DUMP_DEBUG_COMMANDS`, `PROTON_VERB`, `STEAM_LINUX_RUNTIME_LOG`, `STEAM_LINUX_RUNTIME_VERBOSE`, `PRESSURE_VESSEL_VERBOSE`, `WINEPREFIX`, `WINEESYNC`, `WINEFSYNC` (which are set, passed through or removed is inferred, not confirmed).

Paths handed to the game are converted to Wine drive `Z:` (`compat::to_wine_z_path`): `-eglv2apipath="Z:\home\<user>\.local\share\com.epicgames.eglv2\api.json"`. Full launch line: [Game Launch](Flows/GameLaunch.md#linux).

### Fortnite anti-cheat readiness

Fortnite's Easy Anti-Cheat needs a particular kernel / firmware setup on Linux. Before installing or launching a Fortnite-family item the launcher checks the host (`compat::eac_readiness`, `Compat.EacReadinessChecked`, about 10 ms) and, when a check fails, shows "Additional setup required" with a link to the EAC setup guide for Linux; "Continue anyway" calls `acknowledge_fortnite_eac_warning` (`Compat.EacWarningAcknowledged`) and the user presses Play / Install again.

| IPC / event | Shape |
| ----------- | ----- |
| `get_fortnite_eac_readiness` | List of failed checks |
| `fortnite-eac-warning-event` | `{ appId, action, failed }` (`action` `launch` / `install`) |
| `acknowledge_fortnite_eac_warning` | Continue anyway |

Checks (`FortniteEacCheck`, in list order; `compat::eac_readiness::collect` reads the host, `evaluate` decides). A check is listed as failed when any of its conditions is true; a condition whose file cannot be read counts as unknown and never fails.

| Check | Fails when |
| ----- | ---------- |
| `secureBoot` | `/sys/firmware/efi` is missing, or the `SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c` efivar's value byte is not 1 |
| `setupMode` | The `SetupMode-8be4df61-...` efivar's value byte is 1 (only on EFI systems) |
| `tpm2` | No TPM device under `/sys/class/tpm` |
| `tpmPcr` | The TPM device has no `pcr-*/0` file |
| `lockdown` | The bracketed mode in `/sys/kernel/security/lockdown` is not `integrity`; or `lockdown` is not in `/sys/kernel/security/lsm`; or `/proc/cmdline` has no `lockdown=integrity` |
| `bpfLsm` | `bpf` is not in `/sys/kernel/security/lsm` |
| `moduleSignatures` | A `/proc/modules` line has `E` in its last `(...)` flags, or `/proc/sys/kernel/tainted` has bit 13 (unsigned module) |
| `kexecEnabled` | `/proc/sys/kernel/kexec_load_disabled` is not `1`, or `/proc/cmdline` has no `sysctl.kernel.kexec_load_disabled=1` |
| `btf` | `/sys/kernel/btf/vmlinux` is missing |
| `iommuDisabled` | No ACPI table named `DMAR` / `IVRS` (plus optional digits) under `/sys/firmware/acpi/tables`, or `/sys/kernel/iommu_groups` exists but has no groups |
| `iommuPassthrough` | IOMMU groups exist but none has a `type` starting with `DMA` (all identity), or `/proc/cmdline` has no `iommu.passthrough=0` |

Fortnite's spawned `FortniteBootstrapper.exe` is recognised as an EAC bootstrapper (`The spawned executable is an Easy Anti-Cheat bootstrapper for FortniteClient-Win64-Shipping.exe; its exit code is not the game's`, `Launch.AntiCheatBootstrapper`); the session then ends as `result=unobservable`. `open_fortnite_logs { appId }` opens the game's log folder.

## Deep links and single instance

- The binary does not register the URL scheme itself (no `x-scheme-handler` / `.desktop` / `xdg-mime` strings). The scheme comes from the desktop entry's `MimeType` once the AppImage is integrated (the test machine's distro AppImage tool wrote `~/.local/share/applications/epic-games-launcher.desktop` with `Exec=<appimage> %u`) or from the `.deb` (inferred).
- A second start hands its link to the running launcher over the D-Bus session bus, with the `XDG_ACTIVATION_TOKEN` for focus: `single_instance: no running launcher took this launch's activation token, starting (org.freedesktop.DBus.Error.ServiceUnknown: ...)` (`App.Startup.SingleInstanceNote`) when none is running.
- Links that arrive before sign-in finishes are buffered (`App not session-ready; buffering deep-link activation in the TTL inbox`, `DeepLink.ActivationBuffered` / `BufferedActivationDrained`). Silent or launch links keep the window in the tray (`App.Startup.StartHiddenLinkActivation`).
- Running-game hand-off: a launch link for a game that is still running focuses it ("Deep-link launch: game still running; focusing window (no second instance)"); the binary also has the pipe messaging of [Game Launch](Flows/GameLaunch.md#named-pipe) (`DeepLink.MessagedRunningGame`, `PipeIoFailed`) and `DeepLink.LaunchAwaitingExit`; whether these run on Linux was not observed.
- A refused deep-link action reports the IPC error code, e.g. `PROTON_RUNTIME_MISSING` (`DeepLink.ActionRefused`).

Link syntax: [Deep Links](DeepLinks.md).

## Other Linux specifics

- **Autostart**: XDG autostart desktop entries, the background portal (`org.freedesktop.portal.Background`) under Flatpak, legacy entries migrated (`eglv2_lib::autostart_migration`, `background_portal`, `App.Startup.AutostartReconciled`). Settings `startOnBootDisabledInOs`, `startOnBootPortalUncertain`.
- **Steam library import**: Steam roots on Linux, see [External Sources](Library/ExternalSources.md#steam-on-linux). Xbox is Windows only.
- **Game folder permissions**: the "Fix permissions" flow runs `icacls` elevated on Windows; on Linux a folder that cannot be written is refused, and a move target on a `noexec` mount is refused as `driveCannotRunPrograms` (`game_move::mount_is_noexec`).
- **Display paths**: `get_display_path { path }` turns XDG document portal paths (`/run/flatpak/doc/...`, `$XDG_RUNTIME_DIR/doc/...`) into the host path from the `user.document-portal.host-path` xattr, only under Flatpak; any other path comes back unchanged. See [App IPC](IPC/App.md).
- **Storage class**: drives are classed from sysfs (`download::storage_class::linux_impl`: bus, rotational, mount type), e.g. `Detected storage class volume=dev:0:57 storage_class=nvme`, and that picks verify concurrency and the resume checkpoint mode; see [Install and Update](Flows/InstallAndUpdate.md#download-engine-0137).
- **Self-update**: the AppImage is relaunched after an update (`child_launch::restart_appimage`); the data dir has an `updater/` folder (empty on the test machine). See [Self Update](SelfUpdate.md).
