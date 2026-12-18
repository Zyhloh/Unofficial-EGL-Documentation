# Telemetry

Events and log rows the launcher sends, as seen in its own spool (launcher 0.115, one normal session: start, sign-in, library refresh, update checks, Fortnite launch, a voice party; checked again on the Linux 0.137 build: start, sign-in, library refresh, update check, exit). Sinks, endpoints and sampling flags are in [Architecture](Architecture.md#telemetry). Code: `eglv2_lib::telemetry::{dispatcher, spool, event, sinks, *_events}`.

## Spool

Every event is written to `%LOCALAPPDATA%\com.epicgames.eglv2\telemetry\spool\seg-<wallMs>-<pid>-<seq>.jsonl` (Linux: `~/.local/share/com.epicgames.eglv2/telemetry/spool/`) before it is sent (`spool.lock` guards the folder). Each line is one operation:

```json
{"op": "rec", "id": "<event uuid>", "env": "prod", "wallMs": 1794624367159, "lane": "events", "dests": {"dataRouter": {...}}}
{"op": "ack", "id": "<event uuid>.log", "dest": "dataRouter"}
```

`rec` holds one copy of the event per sink (`dataRouter`, `eosDataRouter`; `mixpanel` up to 0.115, removed in 0.137); `ack` marks a copy as delivered. In the 0.137 session every record had only `dataRouter`. The folder also holds `session-running.marker`, `session-ever-ran.marker` and `in-flight\` (used to report the previous exit as clean or not, `prior_exit`).

Event copy:

```json
{
  "kind": "event",
  "name": "User.AppOpened",
  "eventId": "03a892b5-cb72-40f4-aa3a-4b51b25292e0",
  "distinctId": "$device:<device id>",
  "accountId": null,
  "deviceId": "<device id>",
  "wallMs": 1794624367159,
  "monotonicMs": 45,
  "props": {
    "cold_start_ms": 49,
    "is_first_session": false,
    "open_type": "cold_start",
    "prior_exit": "clean",
    "v1_detected": false,
    "v1_migrated": false,
    "sample_rate": 1.0,
    "schema_version": 6,
    "...": "common props"
  }
}
```

Mixpanel copies (0.115) used the bare device id as `distinctId`. Log rows (`Launcher.Log`, Data Router only) have `kind: "log"` with `level`, `category`, `origin`, `callSite`, `frames`, `metadata`, `envelope`, `sampleRate`.

Common props on every event: `environment`, `event_id`, `launcher_version`, `os`, `release_channel`, `release_type`, `schema_version` (6, unchanged in 0.137), `session_id`, `session_time_ms`, `wall_ms`. Most also carry `device_id`, `account_id` once signed in, and `sample_rate`.

## Events seen

| Event | Sinks | Own props |
| --- | --- | --- |
| `User.AppOpened` | Data Router (Mixpanel up to 0.115) | `cold_start_ms`, `is_first_session`, `open_type`, `prior_exit`, `v1_detected`, `v1_migrated` |
| `User.AppMinimized` | Data Router (Mixpanel up to 0.115) | `target` |
| `User.TabVisited` | Data Router (Mixpanel up to 0.115) | `tab` |
| `User.AuthSignInStarted` | Data Router (Mixpanel up to 0.115) | `create_account`, `method`, `sign_in_attempt_id`, `surface` |
| `User.AuthSignInCompleted` | Data Router (Mixpanel up to 0.115) | `duration_ms`, `is_session_restore`, `method`, `result`, `sign_in_attempt_id`, `surface` |
| `User.AuthSignOut` | Data Router (Mixpanel up to 0.115) | `cause`, `type` |
| `Auth.SignInSurfaceShown` | Data Router (Mixpanel up to 0.115) | `surface` |
| `User.GameLaunchCompleted` | Data Router (Mixpanel up to 0.115) | `app_name`, `item_id`, `namespace_id`, `launch_attempt_id`, `launch_ms`, `blocker_in_flight`, `install_blocker`, `catalog_refresh`, `not_found_kind`, `os_error_code`, `ovt_result`, `ovt_error_kind` |
| `User.GameEnded` | Data Router (Mixpanel up to 0.115) | `app_name`, `item_id`, `namespace_id`, `launch_attempt_id`, `session_duration_ms`, `exit_code`, `early_exit`, `result` |
| `Library.Refreshed` | Data Router (Mixpanel up to 0.115) | `duration_ms`, `forced`, `item_count`, `result`, `trigger` |
| `UpdateCheck.Completed` | Data Router (Mixpanel up to 0.115) | `duration_ms`, `error_code`, `failure_count`, `game_count`, `update_count`, `result`, `trigger` |
| `Library.InstalledSnapshot` | Data Router | `installed_count`, `dlc_count`, `fab_asset_count`, `incomplete_count`, `selective_download_count`, `load_health` |
| `App.Heartbeat` | Data Router | `action`, `app_running`, `app_version`, `library_count`, `location`, `status` (every `telemetry-heartbeat-interval-secs`) |
| `Startup.Completed` | Data Router | `cold_start_ms`, `fmp_ms`, `js_parse_ms`, `react_render_ms`, `landing_view`, `timed_out` |
| `System.Specs` | Data Router | `app_format`, `arch`, `cpu_brand`, `cpu_cores`, `gpu_name`, `gpu_vendor`, `gpu_vram_mb`, `disk_kind`, `disk_free_gb`, `disk_total_gb`, `locale`, `os_version`, `primary_display_resolution` |
| `Settings.Snapshot` | Data Router | `default_install_dir`, `download_speed_limit`, `download_speed_limit_gameplay`, `download_speed_unit`, `enable_notifications`, `language`, `minimize_to_tray`, `perf_preset`, `show_build_badges`, `show_whats_new_on_startup`, `startup_location` |
| `Playtime.Published` | Data Router | `segment_count`, `oldest_segment_age_secs`, `result`, `error_code` |
| `Account.TimezoneReported` | Data Router | `duration_ms`, `result` (the [K3S time zone report](../EpicGames/KWS/Settings/UpdateUser.md)) |
| `eos.social.party-leave` | EOS Data Router | `AccountId`, `RoomName`, `Source`, `DisconnectReason`, `AvgJitterBufferDelaySec`, `AvgRoundTripTimeSec`, `IncomingAvgPacketLossFraction`, `OutgoingAvgPacketLossFraction`, `VoiceChatIncomingActivitySec`, `VoiceChatOutgoingActivitySec`, `VoiceModerationEnabled`, `VoiceModerationEnabledDurationSec` |

Props added by 0.137 (Linux spool):

| Event | New props |
| --- | --- |
| `User.AuthSignInCompleted` | `credential_persisted` |
| `UpdateCheck.Completed` | `auto_started_count`, `skipped_inactive_count` (the `game-auto-update-inactivity` rule) |
| `App.Heartbeat` | `launcher_private_bytes`, `webview_private_bytes`, `webview_process_count` (`telemetry::process_memory`) |
| `System.Specs` | `distro`, `primary_display_scale`, `total_ram_mb` |
| `Settings.Snapshot` | `automatic_downloads_enabled`, `default_install_location` (0.115: `default_install_dir`) |
| `User.AppExited` | `reason`, `session_duration_ms` |
| `UnrealEngine.ProjectsListed` | `count`, `engine_versions`, `location_count`, `recent_count`, `unresolved_engine_count` (new event) |

## Log categories

Log rows carry the tracing `category` of the line that produced them (only levels in `telemetry-datarouter-log-levels`, sampled by `telemetry-datarouter-log-sample-rate`). Category groups worth knowing in 0.137, by count of distinct names in the binary:

| Group | Notes |
| --- | --- |
| `ImportScan.*` | Install scan and v1 import, about 200 names in both 0.115 and 0.137, see [Install Scan and v1 Import](Library/V1Import.md) |
| `V1Uninstall.*` | v1 removal hand-off (`HandoffRecord`, `HelperExit`, `MarkerWrite`, ...); fewer names in 0.137 (46) than in 0.115 (65) |
| `Compat.*` | Proton / compatibility layer on Linux (`Compat.ProtonInstalled`, `ProtonWrapped`, `ProtonHashMismatch`, `ProtonDownloadRecovered`, `UninstallPrefixOutcome`, `EacReadinessChecked`, `FortniteEacWarningHeld`, `LinuxUnavailableAppsFlagInvalid`, pin choice `ProtonCdnPinUsed` / `ProtonBuiltinPinUsed`), see [Linux](Linux.md#proton) |
| `Install.Preauth*` | Added in 0.137: pre-authorized installs and the free claim behind `preauth-free-claim-offers` (`PreauthRequestHandled`, `PreauthClaimed`, `PreauthClaimNoOffer`, `PreauthClaimOffersMalformed`, `PreauthDriveChosen`, `PreauthLaunchArmed`, ...) |
| `Ftue.*` | `Ftue.PreauthCheckFailed` added in 0.137 |
| `Engines.*` | Unreal Engine installs; `Engines.InternalBuildNoClaim` (already in 0.115) |
| `Auth.*` | New 0.137 names: [Sign In](Flows/SignIn.md), [Token Storage](Auth/TokenStorage.md), [DPoP](Auth/DPoP.md); `Auth.Clock.*` for the trusted clock |
| `SelfUpdate.*` | [Self Update](SelfUpdate.md#linux) |
| `Experiments.*`, `App.CommandLine.ExperimentBucket*` | [Experiments](Architecture.md#experiments) |
| `Postparty.*` | Added in 0.137: Clips |

## Full event registry

The binary's event name table (`eglv2_lib::telemetry::event::EventName`, `as_str`) has 107 names in 0.115 and 139 in 0.137; none was removed. Events not in the tables above were not triggered in the captured sessions; their properties are not listed.

| Group | Events |
| --- | --- |
| App | `User.AppOpened`, `User.AppMinimized`, `User.AppRestored`, `User.AppExited`, `Startup.Completed`, `App.Heartbeat`, `System.Specs`, `DeepLink.Activated`, `Notification.QuietTimeToastResolved` |
| Sign-in | `Auth.SignInSurfaceShown`, `User.AuthSignInStarted`, `User.AuthSignInCompleted`, `User.AuthSignOut`, `Account.TimezoneReported` |
| Settings | `Settings.Snapshot`, `Settings.Changed`, `User.SettingsChanged`, `User.SettingsVisited`, `User.SettingsGraphicsSettingsOpened`, `User.SettingsCacheCleared` (0.137) |
| Library | `Library.Loaded`, `Library.Refreshed`, `Library.InstalledSnapshot`, `Library.FilterChanged`, `Library.SortChanged`, `User.LibrarySearchPerformed`, `User.LibraryFilterChanged`, `User.LibrarySortChanged`, `User.LibraryCollectionChanged`, `User.LibraryItemHiddenChanged`, `User.TabVisited` |
| Install | `Game.InstallDialogShown`, `User.GameInstallDialogClosed`, `User.GameInstallRequested`, `User.GameInstallDrivePromptShown` (0.137), `PreauthInstall.RequestHandled` (0.137), `User.GameFolderPermissionFixCompleted` (0.137), `User.GameInstallStarted`, `User.GameUninstallStarted`, `User.GameUninstallCompleted`, `User.GameUpdateStarted`, `User.GameVerifyCompleted`, `User.GameAddonConfigApplied`, `User.GameInstallLocationOpened`, `Game.PrereqCompleted`, `Entitlement.Acquired` |
| Downloads | `Download.Started`, `Download.Ended`, `Download.Paused`, `Download.Resumed`, `Download.QueueReordered`, `Download.QueueRestored`, `User.DownloadsVisited`, `User.DownloadPauseRequested`, `User.DownloadResumeRequested`, `User.InstallResumeRequested` (0.137), `User.DownloadQueueReorderRequested`, `UpdateCheck.Completed` |
| Play | `User.GameLaunchCompleted`, `User.GameEnded`, `User.GameExternalSessionEnded`, `Playtime.Published`, `Playtime.Dropped`, `Partner.Handoff` |
| Cabined | `Cabined.LaunchNoticeShown`, `User.CabinedLaunchNoticeAction`, `Cabined.ContentNoticeShown`, `User.CabinedContentNoticeAction` |
| First run | `Ftue.Shown`, `User.FtueStepCompleted`, `User.FtueCompleted` |
| Cloud saves | `User.CloudSavesSyncCompleted`, `User.CloudSavesConflictResolved`, `User.CloudSavesFolderOpened` |
| Store, EULA | `User.StorePurchaseCompleted`, `User.StorePurchaseLateGranted`, `User.EulaResponded` |
| Unreal Engine, Fab | `User.UnrealEngineEditorLaunched`, `UnrealEngine.EditorExitedEarly` (0.137), `User.UnrealEngineSectionViewed` (0.137), `UnrealEngine.ProjectsListed` (0.137), `User.UnrealEngineProjectsViewChanged` (0.137), `Fab.TargetPickerShown` (0.137), `User.FabPluginRemoved` (0.137), `User.FabListingRemoved` (0.137), `User.UnrealEngineCustomEngineAdded`, `User.UnrealEngineCustomEngineRemoved`, `User.UnrealEnginePluginStateChanged`, `User.UnrealEngineProjectDeleted`, `User.UnrealEngineProjectEngineReassociated`, `User.FabInstallCompleted`, `User.FabExportCompleted` |
| Social | `Social.GameInviteShown`, `Social.GameInviteDropped`, `User.SocialGameInviteResponded`, `User.SocialFriendLinkingRequested`, `User.SocialPanelDockChanged` (0.137), `User.SocialPanelUndockEnded` (0.137), `User.SocialMainWindowClosedUndocked` (0.137) |
| Clips (0.137) | `User.ClipsVisited`, `Clips.AccountLinkCompleted`, `Clips.LibraryLoaded`, `User.ClipFavoriteChanged`, `User.ClipsDeleted`, `User.ClipEdited`, `User.ClipExported`, `User.ClipExportRevealed`, `User.ClipReelCreated`, `Clips.ReelRendered`, `User.ClipViewed`, `User.ClipsLinkOpened` |
| Self update | `SelfUpdate.Completed`, `SelfUpdate.StageResult`, `SelfUpdate.IndicatorShown`, `SelfUpdate.FailureDialogShown`, `User.SelfUpdateIndicatorAction`, `User.SelfUpdateDialogAction` |
| v1 launcher | `V1Migration.Detected`, `V1Migration.StepCompleted`, `ImportScan.Started` (0.137), `ImportScan.Skipped` (0.137), `ImportScan.Completed`, `ImportVerify.Completed`, `V1Removal.OfferChecked`, `V1Removal.CloseChecked`, `V1Removal.Routed` (0.137), `V1Removal.Started`, `V1Removal.Step` (0.137), `V1Removal.Result` (0.137), `V1Removal.Completed`, `V1Removal.Declined` |
| Linux | `Compat.RuntimeInstallEnded`, `Compat.RuntimeUpgradeCompleted` |
| Feedback | `User.FeedbackSubmitted` |

EOS stream (`eosDataRouter`, the v1-parity `eos.social.*` events, sampled by `telemetry-eos-datarouter-sample-rate`). Property names come from the string table next to the event names:

| Event | Props |
| --- | --- |
| `eos.social.error` | `ErrorCode`, `Source` |
| `eos.social.notification-tap-to-message` | `AppState`, `ConversationId`, `ConversationType`, `SenderId`, `Action` |
| `eos.social.externalchatwindow` | `SecondsInState` |
| `eos.social.stt-used` | `Latency`, `MessageId`, `MicrophoneUsed`, `Duration` |
| `eos.social.party-leave` | see the table above |

The spool is capped in size; over the cap the oldest segment is dropped (`telemetry spool over its size cap; dropped the oldest segment`).
