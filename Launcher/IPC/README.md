# IPC

The React frontend talks to the Rust backend only through Tauri `invoke` (commands) and Tauri events. Commands are generated with tauri-specta: every typed wrapper in `bindings-*.js` looks like

```js
async socialOverlay(e) {
  try { return { status: `ok`, data: await t(`social_overlay`, { action: e }) } }
  catch (e) { if (e instanceof Error) throw e; return { status: `error`, error: e } }
}
```

so a command either resolves `{ status: "ok", data }` or `{ status: "error", error }` where `error` is the serialized `eglv2_lib::error::AppError`: `{ code, message }` plus, depending on the variant, `stage`, `processName`, `spawnCause`, `osErrorCode`, `prereqName`, `prereqExitCode`, `prereqDeclined`. The frontend branches on `code`. Untyped wrappers (`return await t(...)`) return the raw value and throw on error.

Codes (`AppError::error_code`, 0.137): `IO_ERROR`, `NETWORK_ERROR`, `AUTH_ERROR`, `DOWNLOAD_ERROR`, `EOS_ERROR`, `FAB_ERROR`, `SERIALIZATION_ERROR`, `SERVER_ERROR`, `RATE_LIMITED`, `CANCELLED`, `NOT_FOUND`, `NOT_ENTITLED`, `INVALID_INPUT`, `INVALID_STATE`, `CACHE_CORRUPTED`, `ALREADY_INSTALLING`, `ADDON_NOT_READY`, `ARTIFACT_NOT_RELEASED`, `ASSET_UNAVAILABLE`, `COMPONENT_LIST_UNAVAILABLE`, `DOWNLOAD_NOT_PERMITTED`, `IMPORTED_SELECTION_UNAVAILABLE`, `INSTALLATION_NEEDS_REPAIR`, `INSTALL_DRIVE_CORRUPT`, `INSTALL_FOLDER_REMOVED`, `INSTALL_LOCATION_OCCUPIED`, `INSTALL_LOCATION_UNAVAILABLE`, `INSTALL_SELECTION_MATCHED_NOTHING`, `INSTALL_TREE_INCOMPLETE`, `INSUFFICIENT_DISK_SPACE`, `FILES_IN_USE`, `GAME_IN_ACTIVE_OPERATION`, `PARENT_DIRECTORY_MISMATCH`, `PARENT_INSTALL_STARTING`, `PARENT_NOT_INSTALLED`, `PROJECT_UNAVAILABLE`, `ENGINE_EDITOR_RUNNING`, `EULA_DECLINED`, `UPDATE_REQUIRED`, `CLOUD_SAVE_DECISION_REQUIRED`, `CABINED_LAUNCH_BLOCKED`, `CABINED_SURFACE_BLOCKED`, `LAUNCH_AUTH_UNAVAILABLE`, `PREREQ_INSTALL_FAILED`, `PROTON_RUNTIME_MISSING`, `FORTNITE_LINUX_UNAVAILABLE`, `PLATFORM_UNAVAILABLE`, `PARTNER_ACCOUNT_NOT_LINKED`, `PARTNER_AUTH_FAILED`, `PARTNER_CLIENT_ACQUISITION_FAILED`, `PARTNER_CLIENT_MISSING`, `PARTNER_HANDOFF_FAILED`, `PARTNER_INSTALLER_ELEVATION_DECLINED`, `PARTNER_REDEMPTION_FAILED`, `PARTNER_REDEMPTION_REQUIRED`, `SELF_UPDATE_APPLY_BUDGET_EXHAUSTED`, `SELF_UPDATE_INSTALL_FAILED`, `SELF_UPDATE_NOT_PUBLISHED`, `SELF_UPDATE_NOT_WRITABLE`, `SELF_UPDATE_SWITCHED_OFF`, `SELF_UPDATE_UNAVAILABLE`, `SIGN_IN_ALREADY_IN_PROGRESS`, `LOOPBACK_BIND_FAILED`, `LOOPBACK_BIND_NOT_PERMITTED`, `LOOPBACK_PORT_UNAVAILABLE`, `FEEDBACK_REJECTED`, `FEEDBACK_CONTENT_REJECTED`, `FEEDBACK_TOO_LARGE`, `MANUAL_APP_*` (see [Library](Library.md#added-in-0137)).

New codes in 0.137: `DATA_DRIVE_FULL`, `ENGINE_VERSION_NOT_INSTALLED`, `ENGINE_VERSION_UNKNOWN`, `EULA_UNVERIFIED`, `FAB_ANOTHER_BUILD_OFFLINE`, `FAB_EXPORT_ASSET_MISSING`, `FAB_EXPORT_PLUGIN_NOT_INSTALLED`, `FAB_EXPORT_PORT_NOT_LISTENING`, `FAB_EXPORT_TARGET_NOT_RUNNING`, `FILES_STAY_DAMAGED`, `GAME_RUNNING`, `INSTALL_FOLDER_NOT_WRITABLE`, `INSTALL_LOCATION_NOT_RESPONDING`, `LAUNCH_ELEVATION_DECLINED`, `LAUNCH_SPAWN_FAILED`, `LAUNCHER_DATA_REMOVAL_IN_PROGRESS`, `LAUNCHER_DATA_REMOVAL_ISOLATED_DEFAULT_ROOT`, `LAUNCHER_DATA_REMOVAL_REFUSED`, `LAUNCHER_DATA_REMOVED`, `LAUNCHER_DATA_WRITE_FAILED`, `MANUAL_APP_*`, `OWNERSHIP_TOKEN_UNWRITABLE`, `PROCESS_RUNNING_FROM_FOLDER`, `PRODUCT_NOT_AVAILABLE`, `PROJECT_NAME_TAKEN`, `SELF_UPDATE_IDLE_APPLY_HELD`.

The lowercase names earlier pages called error kinds (`io_error`, `not_authenticated`, `user_cancelled`, `auth_failed`, `install_location_unavailable`, `refused_by_state`, `cabined_blocked`, `cloud_save_decision_required`, ...) are telemetry `error_kind` values, not the IPC error. 0.137 adds `ownership_token_unwritable`, `launch_auth_unavailable`, `process_running`, `prereq_failed`, `prereq_held`, `prereq_declined` to that list.

305 commands in total in 0.95: 288 typed wrappers, 16 untyped wrappers and `create_desktop_shortcut` (invoked directly). Launcher 0.115 adds 38 and removes 2 (`get_disk_usage`, `get_linux_install_flavor`); the new ones are listed under "Added in 0.115" on each page. The frontend's name list (`commands.txt`) also contains `callback_error`, `send_error`, `install_fired`, `settled_recheck` and `window_focus`, which are labels, not commands.

0.137 has 376 commands: 345 typed wrappers and 31 untyped (`create_desktop_shortcut` is a typed wrapper now). It adds 40 and removes 5 (`apply_detached_window_chrome`, `get_webview_browser_args`, `get_window_geometry`, `register_webview_label`, `store_set_bounds`); the new ones are listed under "Added in 0.137" on each page. The 0.115 -> 0.137 name diff (+43 / -14) is noisier: `fab_refund_policy` (shell menu key), `no_target` (library focus cancel reason), `ue_projects` (launch source / search context) and `view_mode` (analytics property) are not commands, `postparty` is a command the name list misses (single word), and `before_send`, `build_branch`, `callback_error`, `event_processor`, `network_error`, `queue_overflow`, `ratelimit_backoff`, `sample_rate`, `send_error` were labels that left the frontend. New untyped wrappers: `cancel_game_move`, `get_display_path`, `get_process_memory`, `get_runtime_versions`, `pending_install_drive_prompt`, `pending_permission_prealerts`, `social_avatar_start`, `social_focus_undocked_panel`, `toast_focus_launcher`.

Handlers live in `eglv2_lib::commands::<module>`, except `get_absent_flag_keys` (`eglv2_lib::launchdarkly::ipc`) and `get_experiment_assignments` (`eglv2_lib::experiments`). Every command has a capability permission `allow-<kebab-name>`.

| Page | Area |
| --- | --- |
| [Auth IPC](../Auth/IPC.md) | `auth_*`, `bridge_get_access_token`, `bridge_get_signed_in_user`, `bridge_get_social_user`, `open_account_link`, `open_partner_account_link`, `cabined_gate_acknowledge`, `prefetch_exchange_code` |
| [Library](Library.md) | Library, catalog, collections, playtime, external and partner titles |
| [Games](Games.md) | Install, downloads, launch, cloud saves, install scan, v1 migration |
| [Unreal Engine and Fab](UnrealFab.md) | Engines, tools, projects, Fab native bridge |
| [Store and Fab webviews](StoreFab.md) | Content webviews and bridge commands |
| [Social](Social.md) | Social panel and social bridge |
| [App](App.md) | Settings, environment, self update, windows, EULA, flags, telemetry, launcher data removal, Clips |
| [Events](Events.md) | Backend events, tray / toast / social channels, injected bridge objects |

Names in `js_commands.txt` that are not commands: `account_changed`, `before_send`, `buffer_overflow`, `build_branch`, `cloud_save_retry`, `event_processor`, `failed_url`, `invalid_game_payload`, `item_not_an_object`, `items_not_an_array`, `left_library`, `modal_closed`, `network_error`, `not_an_object`, `queue_overflow`, `quick_launch`, `ratelimit_backoff`, `remove_v1`, `sample_rate`, `unknown_item_id`, `unknown_version`, `user_selected`, `view_changed` (error / analytics codes) and the shell menu keys `account_settings`, `account_balance`, `epic_rewards`, `terms_of_service`, `privacy_policy`, `store_refund_policy`, `fab_refund_policy` (0.137), `publisher_index` (passed to `open_account_link`, see [Deep Links](../DeepLinks.md#external-pages)).
