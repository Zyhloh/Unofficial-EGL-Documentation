# IPC - App

Settings, environment, self update, windows, EULA, flags, telemetry, launcher data removal, Clips.

Args are the keys of the object the frontend passes to `invoke` (camelCase). Wrappers: `bindings-*.js` (`commands.*`).

## Settings and environment

| Command | Args | Purpose |
| --- | --- | --- |
| `get_settings` | - | `settings/app-settings.json` |
| `patch_settings` | `patch` | Partial update |
| `get_environment_config` | - | `{ value, source }`, see [Environments](../Environments.md) |
| `set_environment` | `env` | Persist `prod` / `gamedev` / `ci` (relaunch follows) |
| `get_top_bar` | - | Top bar layout |
| `get_staff_eligibility` | - | Epic staff check |
| `set_minimize_to_tray` | `enabled` | Setting |
| `set_backend_locale` | `locale` | Locale for tray / backend strings |
| `get_launch_locale` | - | Locale from command line / OS |
| `clear_caches` | - | Clear caches |
| `get_cache_size` | - | Cache size |
| `open_logs_folder` | - | Open `logs` |
| `open_third_party_notices` | - | Open `ThirdPartyNotices.txt` |
| `open_windows_graphics_settings` | - | `ms-settings:display-advancedgraphics` |
| `open_url` | `url` | Open in the system browser |
| `open_account_link` | `link` | Open an account page, see [Deep Links](../DeepLinks.md#external-pages) |
| `get_platform_capabilities` | - | `{ platform, supportsPerfMonitor, supportsLogConsole, supportsDesktopShortcut, buildPlatforms, osLabel, cpuRenderingAtStart, trayAvailable, totalMemoryMb, defaultGamesInstallDir, defaultToolsInstallDir }` (0.137 field set) |
| `get_eos_sdk_version` | - | EOS SDK version string |

## Self update

| Command | Args | Purpose |
| --- | --- | --- |
| `get_release_channel` | - | `stable` / `stage` / `canary` / `manual` |
| `set_release_channel` | `channel` | Change channel |
| `get_stable_target` | - | `stable-target.json` answer |
| `check_for_launcher_update` | - | Manual check (re-reads the stable target) |
| `download_update_only` | `targetVersion`, `cdnBaseUrls`, `userInitiated`, `staffPatch`, `run` | Lazy download of `targetVersion` from `cdnBaseUrls` |
| `download_forced_only` | `targetVersion`, `cdnBaseUrls`, `userInitiated`, `run` | Forced download |
| `download_and_install_update` | `targetVersion`, `cdnBaseUrls` | Staff patch-to-version |
| `install_pending_update` | `expectedFlow` | Install the staged bundle (`expectedFlow`) |
| `discard_pending_update` | `target`, `run` | Delete the staged bundle |
| `get_pending_update_info` | - | Staged bundle metadata |
| `apply_pending_update_at_startup` | `expectedTargetVersion`, `expectedCdnBaseUrls` | Apply at boot if it still matches |
| `get_self_update_dev_override` | - | `-self-update-dev` state |
| `take_launch_patch_version` | - | `-patch-to-version` value, once |
| `relaunch_installed_app` | - | Relaunch after install |
| `fetch_whats_new` | `cdnBase`, `locale` | Patch notes `{cdnBase}/patch-notes/{locale}.json` |
| `get_build_branch` | - | Build branch string |
| `get_applabel` | - | `-applabel` |

## Window, tray, shell

| Command | Args | Purpose |
| --- | --- | --- |
| `quit_app` | - | Quit |
| `relaunch` | - | Relaunch |
| `raise_shell` | - | Bring the shell to front |
| `is_tray_available` | - | Tray present |
| `update_tray_menu` | `games`, `authenticated` | Recent games + auth state for the tray menu |
| `get_window_geometry` | `label`, `minWidth`, `minHeight` | Saved geometry of a detached window (removed in 0.137) |
| `set_window_snap_bounds` | `bounds` | Snap layout bounds |
| `apply_detached_window_chrome` | `label` | Rounded corners / snap styles for a detached window (removed in 0.137) |
| `get_webview_browser_args` | - | WebView2 browser arguments for JS created webviews (removed in 0.137) |
| `register_webview_label` | `label` | Label a JS created webview for the perf monitor (removed in 0.137) |
| `set_layout` | `contentHole`, `socialHole`, `interactive`, `devicePixelRatio`, `cssViewportWidth`, `cssViewportHeight` | Content / social hole rects for the shell |
| `toast_harden_window` | - | Make `toast-window` non-activating |
| `toast_reposition` | `width`, `height` | Resize / move the toast window |
| `get_startup_info` | - | Startup timings |
| `record_frontend_startup_phase` | `phase`, `ms` | Phases: `html-loaded`, `js-parse`, `react-render`, `react-commit`, `fmp`, `landing-content`, `auth-restore-complete`, `library-data-loaded`, `first-grid-render` |
| `perf_monitor_set` | `enabled` | Perf overlay on / off |
| `perf_monitor_get_history` | - | Perf samples |

## EULA, flags, telemetry, feedback

| Command | Args | Purpose |
| --- | --- | --- |
| `accept_eula` | `promptId` | Accept the prompt from `eula-prompt-event` ([Accept](../../EpicGames/EulaTrackingService/Agreements/AcceptAgreement.md)) |
| `dismiss_eula` | `promptId` | Decline it |
| `get_feature_flags` | - | Current LaunchDarkly flag values |
| `get_flag_overrides` | - | Local `ld-overrides.json(c)` values |
| `log_emit` | `level`, `category`, `message`, `metadataJson`, `callSite` | Frontend log line into the Rust log / telemetry |
| `submit_feedback` | `input` | Send a feedback report |
| `get_feedback_history` | - | Sent reports |
| `debug_sentry_log` | `message` | Sentry debug line |
| `debug_sentry_test_mode` | - | `-sentry-test` mode |
| `debug_sentry_trigger_ipc_error` | - | Test IPC error |
| `mock_reset` | - | Mock backend reset (mock builds) |

## Added in 0.115

| Command | Args | Purpose |
| --- | --- | --- |
| `begin_self_update_session` | - | Open a self-update session (`SelfUpdate.SessionBegun`) |
| `set_self_update_target` | `run`, `wanted` | Acknowledge the self-update download target of a run |
| `get_self_update_disabled` | - | `bool`: self-update is disabled (developer override / `EGL_DISABLE_SELF_UPDATE`) |
| `check_local_update_bundle` | `buildinfoPath` | Validate a local self-update bundle; only on a developer-eligible launcher |
| `patch_to_local_bundle` | `buildinfoPath`, `expectedVersion`, `lazy`, `run` | Self-update to a local bundle ("patch-to-tag"); staged bundles are re-checked against their signature at startup; manual channel and developer-eligible launcher only |
| `get_launcher_path` | - | Path of the running `EpicGamesLauncher.exe` (Settings > About) |
| `get_os_do_not_disturb` | - | `bool`: Windows Do Not Disturb, used to mute toasts (`os-do-not-disturb-changed-event`) |
| `get_ui_preferences` | `key` | Read one key of `settings\ui-preferences.json` |
| `set_ui_preferences` | `key`, `preferences` | Write one key of `settings\ui-preferences.json` |
| `set_network_reachable` | `reachable` | The frontend's offline detector reports reachability (`Launch.NetworkReachabilityChanged`) |
| `shell_reclaim_focus` | - | Give keyboard focus back to the main shell webview |
| `clear_feedback_history` | - | Clear the local feedback history (`feedback\history-<env>.json`) |

## Added in 0.137

| Command | Args | Purpose |
| --- | --- | --- |
| `open_shell_window` | `label`, `route`, `title`, `size` (`{ width, height }`), `minSize` | Create a detached shell window (`commands::shell_window`) at a frontend route, e.g. the pop-out downloads window and `toast-window`; replaces `get_window_geometry` / `apply_detached_window_chrome` (`ShellWindowOpened`, `ShellWindowAlreadyOpen`) |
| `toast_focus_launcher` | - | Untyped. A toast click brings the main window to front (`commands::toast`) |
| `get_process_memory` | - | Untyped. `{ launcherPrivateBytes, webviewPrivateBytes, webviewProcessCount }` (`telemetry::process_memory`); sampled at most every 292.5 s for the heartbeat event, `null`s on failure (`App.HeartbeatMemoryFailed`) |
| `get_runtime_versions` | - | Untyped. `{ webview, overlayVersion, overlayOwner }` (`commands::system::RuntimeVersions`), shown in Settings > EG Staff |
| `get_display_path` | `path` | Untyped. `string`: how to show a path to the user. The frontend only asks for paths under `/run/` and shows the path itself if the answer is empty (`App.DisplayPathLookupFailed` if the call fails). `portal_path::resolve_display_path` maps XDG document portal paths back to the host path: only when running in Flatpak, for paths under `/run/flatpak/doc/` or `$XDG_RUNTIME_DIR/doc/` of the form `<root><docId>/<name>[/rest]` (no `.` / `..` parts). It reads the `user.document-portal.host-path` xattr of `<root><docId>/<name>` and returns that host path plus `/rest` (keeps a trailing `/`). Anything else, or a missing / unreadable / empty / non-UTF-8 / relative xattr, returns the input unchanged (`no host path for <path> (<reason>), showing it as held`) |
| `get_experiment_assignments` | - | `HashMap<string, ExperimentAssignment>` (`eglv2_lib::experiments`); changes arrive as `experiment-assignments-changed-event`. No frontend caller in this build. Buckets can be forced from the command line (`App.CommandLine` `ExperimentBucketForced` / `Rejected` / `NotArmed`) |
| `get_absent_flag_keys` | - | `string[] \| null` (`launchdarkly::ipc`): keys missing from the served flag set (inferred from the name and the viewer marking them absent; `null` when unknown); Settings > EG Staff flag viewer (`Settings.Staff.FlagViewerPresenceChecked`) |
| `get_launcher_data_removal_preview` | - | `LauncherDataRemovalPreview { refusals, removed, kept, content, packageRemoval }` (`commands::data_removal`): what Settings > About > "Remove launcher data" deletes (`removed`: `dataRoot`, `credential` entries such as the `com.epicgames.eglv2.<env>` session token), keeps, and which installed games / apps (`content`, with `sizeBytes`) could go too. Re-polled every 2 s while `refusals` is not empty |
| `remove_launcher_data` | `deleteContent`, `surface` | Sign out and reset the launcher to a first run, optionally deleting the listed content; the launcher exits after. Errors: `LAUNCHER_DATA_REMOVAL_REFUSED`, `LAUNCHER_DATA_REMOVAL_IN_PROGRESS`, `LAUNCHER_DATA_REMOVAL_ISOLATED_DEFAULT_ROOT`, `LAUNCHER_DATA_REMOVED`. On Linux the autostart entry is removed through the background portal (`data_removal::autostart::remove_through_portal`) |
| `postparty` | `action` | Clips (`commands::postparty`, Gallery / postparty services). `action` is a tagged `PostpartyAction { kind, ... }`, `kind`: `status`, `visitStarted`, `visitEnded`, `onboarding`, `reportViewed`, `listClips`, `getClip`, `updateClip`, `deleteClip`, `deleteClips`, `saveEdit`, `listStickers`, `exportClip`, `cancelVideoJob`, `revealExport`, `createReel`, `renderReel`, `reelFile`, `playIsland`, `linkAccount`, `linkStatus`, `unlink`, `createTestClip` (staff). Returns a `PostpartyReply` tagged by `kind` (e.g. `linkState`, `unlinked`, `auth`, `reelCreated`). Progress arrives on the untyped events `postparty-video-progress` (`jobId`) and `postparty-thumbnail-ready` (`clipId`). Gated by the `clips-enabled` flag on release builds; never offered on Linux; when off the backend refuses every action |

Removed in 0.137: `apply_detached_window_chrome`, `get_webview_browser_args`, `get_window_geometry`, `register_webview_label`.
