# IPC - Games

Install, downloads, launch, cloud saves, install scan, v1 migration.

Args are the keys of the object the frontend passes to `invoke` (camelCase). Wrappers: `bindings-*.js` (`commands.*`).

## Install, update, uninstall

| Command | Args | Purpose |
| --- | --- | --- |
| `install_game` | `appId`, `installPath`, `selectedTags`, `secondaryActions`, `operationId`, `surface` | Start an install (`selectedTags` for selective download, `operationId` correlation, `surface` the UI it came from, 0.137) |
| `modify_install` | `appId`, `newTags` | Change selected components |
| `uninstall_game` | `appId`, `deleteCompatData` | Uninstall; `deleteCompatData` (0.137, Linux) also deletes the game's compatibility prefix ("This can include saved games that aren't backed up to the cloud") |
| `update_game` | `appId` | Update one game |
| `check_for_updates` | `appIds` | Check updates for apps |
| `trigger_update_check` | - | Run the periodic update check now |
| `set_retry_canceled_updates` | `enabled` | Setting: retry canceled updates |
| `get_manifest_info` | `appId`, `selectedTags`, `purpose` | Download / install size for a selection |
| `get_install_path_depth` | `appId`, `selectedTags` | Path depth check for the install folder |
| `prefetch_manifest` | `appId`, `hold` | Prefetch a manifest (`hold` keeps it) |
| `get_selective_download_info` | `appId`, `purpose` | Selective download components |
| `verify_game_files` | `appId` | Verify |
| `cancel_verify` | `appId` | Cancel verify |
| `resume_incomplete_install` | `appId` | Resume an interrupted install in place |
| `open_install_location` | `appId` | Reveal the install folder |
| `create_desktop_shortcut` | `appId`, `title` | Desktop shortcut (typed wrapper since 0.115) |
| `get_install_disk_sizes` | - | On-disk sizes |
| `refresh_install_disk_size` | `appId` | Re-measure one install |
| `get_install_state_health` | - | Installation records health |
| `get_disk_free_space` | `path` | Free space of a path |
| `get_disk_usage` | - | Per-volume usage (removed in 0.115) |
| `check_install_location_writable` | `path` | Writable check |
| `get_build_label` | - | Build label override (staff) |
| `set_build_label` | `label` | Switch build label (staff) |

## Download queue

| Command | Args | Purpose |
| --- | --- | --- |
| `get_downloads` | `paused` | Active + queued rows (`paused` filter) |
| `get_download_queue_state` | - | Queue snapshot |
| `pause_download` | `operationId` | Pause |
| `resume_download` | `operationId` | Resume |
| `cancel_download` | `operationId`, `surface` | Cancel |
| `prioritize_download` | `operationId` | Move to front |
| `deprioritize_download` | `operationId` | Move back |
| `reorder_download` | `operationId`, `targetIndex` | Move to index |
| `get_download_history` | `accountId` | History for an account |
| `archive_download_history` | `accountId`, `entries` | Archive entries |
| `clear_download_history` | `accountId` | Clear |
| `get_install_activity` | `accountId` | Install activity log |

## Launch

| Command | Args | Purpose |
| --- | --- | --- |
| `launch_game` | `appId`, `extraLaunchOptionId`, `source`, `catalogRefresh`, `prereqChoice`, `playOffline` | Launch (see [Game Launch](../Flows/GameLaunch.md)); `source`, `catalogRefresh`, optional extra launch option. 0.137: `prereqChoice` (`download::prereq::PrereqChoice`, the answer to a failed prerequisite: try again / launch anyway) and `playOffline` (launch without the auth hand-off after `LAUNCH_AUTH_UNAVAILABLE`, "Play offline") |
| `get_extra_launch_options` | `appId` | Catalog defined launch options |
| `preview_launch_args` | `appId` | Resolved command line preview |
| `get_game_settings` | `appId` | Per-game settings (args, cloud saves, ...) |
| `set_game_settings` | `appId`, `settings` | Save per-game settings |
| `open_fortnite_logs` | `appId` | Open the Fortnite log folder |
| `cabined_gate_acknowledge` | `appId` | Acknowledge the cabined account warning |
| `prefetch_exchange_code` | - | Warm the launch exchange code |
| `deeplink_take_pending` | - | Take a deep link received before the UI was ready |
| `deeplink_take_pending_uninstall` | - | Same for uninstall links |
| `deeplink_cancel_pending_launch` | `appId` | Cancel a deferred deep link launch |
| `install_proton_runtime` | `appId` | Linux: install Proton for an app |
| `cancel_proton_install` | - | Linux: cancel it |
| `get_linux_install_flavor` | - | Linux: `deb` / `appimage` (removed in 0.115) |

## Cloud saves

| Command | Args | Purpose |
| --- | --- | --- |
| `cloud_save_state` | `appId` | Sync state of an app |
| `cloud_save_sync_now` | `appId` | Sync now |
| `cloud_save_resolve` | `appId`, `questionId`, `choice` | Answer a conflict question (`questionId`, `choice`) |
| `cloud_save_probe` | `appId` | Debug probe (list, sign, read manifests) |
| `cloud_save_debug_upload` | `appId` | Debug upload |
| `cloud_save_open_folder` | `appId` | Open the local save folder |
| `set_cloud_save_enabled` | `appId`, `enabled` | Per-game toggle |

## Install scan and v1 migration

| Command | Args | Purpose |
| --- | --- | --- |
| `start_install_scan` | `origin` | Scan disks for existing installs (`origin`) |
| `get_install_scan_state` | - | Scan state |
| `cancel_install_scan` | - | Cancel |
| `install_scan_has_completed` | - | Completed flag |
| `detect_previous_launcher` | - | Is the UE-based launcher installed |
| `run_v1_migration` | - | Import v1 installs, sign-in and settings (see [Self Update](../SelfUpdate.md#v1-migration)) |
| `preview_v1_settings_migration` | - | Preview which v1 settings will be applied |
| `run_v1_settings_migration` | - | Apply v1 settings |
| `v1_uninstall_offer` | `surface` | Should the v1 removal offer be shown on `surface` |
| `prepare_v1_removal` | - | Close v1 and prepare its removal |
| `run_v1_uninstall` | `surface` | Run v1 removal via `EpicGamesLauncherMigrate.exe` |
| `decline_v1_uninstall` | `exitRoute` | User declined (`exitRoute`) |
| `reveal_previous_launcher` | - | Reveal v1 install folder |

## Added in 0.115

| Command | Args | Purpose |
| --- | --- | --- |
| `cancel_app_downloads` | `appId`, `surface` | Cancel every queued or running operation of one app (used when no `operationId` is known) |
| `deeplink_launch_held` | `appId` | Read / consume a launch that a deep link held until its install finished (`Download.AutoLaunchHold*`) |
| `deeplink_take_pending_install` | - | Take a deep-link install that arrived before the UI was ready (`DeepLink.PendingInstallTaken`) |
| `get_kept_content_notice` | - | `bool`: show "the games and apps you kept when you uninstalled the launcher are back in your library" |
| `dismiss_kept_content_notice` | - | Mark that notice as seen |
| `dismiss_v1_out_of_tries` | - | Record that the user saw "every v1 launcher removal try is used up" |
| `download_debug` | `request` = `{ action: "get", rows }` or `{ action: "revealManifest", appId }` | Download debug rows; internal (Epic staff) accounts only |
| `get_incomplete_install_trees` | - | `IncompleteInstallTrees { resumable, waiting, ... }`: unfinished installs that can be resumed or are waiting |
| `get_preloads` | - | Preload states (`preloads-changed-event`); see [Install and Update](../Flows/InstallAndUpdate.md) |
| `install_scan_owed` | - | `bool`: an install import scan is owed for a later launch |
| `listen_disk_space` | `action` (`start` / `stop`), `onReading` (channel) | Stream free-space readings to the UI (replaces `get_disk_usage`) |
| `resolve_sd_selection` | `appId`, `requested` (component ids or `null`) | Resolve a selective-download component selection with its rules (required / default components); `mode` was dropped in 0.137 |
| `run_install_check` | `locale`, `consentVersion` | Staff "install data check": looks for broken install records / manifests, returns `{ status, findings, gamesToRepair, referenceCode, uploadError }`, optionally uploads a report |

Removed in 0.115: `get_disk_usage`, `get_linux_install_flavor`.

## Added in 0.137

| Command | Args | Purpose |
| --- | --- | --- |
| `plan_game_move` | `appId`, `destination` | `GameMovePlan { currentPath, targetPath, sizeBytes, freeBytes, sameDrive, addonCount, problem }` (`commands::game_move`). `problem`: `notInstalled`, `addOn`, `notMovable`, `running`, `busy`, `anotherMove`, `restartNeeded`, `sameFolder`, `insideCurrentFolder`, `folderNotEmpty`, `insideAnotherGame`, `invalidFolder`, `notWritable`, `notEnoughSpace`, `driveCannotRunPrograms`. Add-ons move with their game |
| `move_game` | `appId`, `destination` | Move an installed game to another folder ("Move" in the game menu). Progress on `game-move-progress-event`: `status` (`copying` / `finishing` / `moved` / `cancelled` / `failed`), `bytesCopied`, `totalBytes`, `failure` (`filesInUse` / `copyFailed` / `recordWriteFailed` / `accessDenied`), `oldCopyLeft` |
| `cancel_game_move` | `appId` | Untyped. Cancel a running move (`Install.Move.CancelRequested`) |
| `describe_game_folder` | `appId` | `GameFolderAccess` (`commands::folder_access`): the install folder and why the launcher cannot write it (`refusal`) |
| `fix_game_folder_permissions` | `appId`, `action` | Try to make a read-only / protected install folder writable for `action` (`FolderFixAction`: `update`, `repair`, `modify`, `resume`, `uninstall`). On Windows it runs `icacls` elevated. Returns `FolderFixOutcome { result: granted / refused / failed, reason }`, `reason`: `driveRoot`, `systemFolder`, `networkFolder`, `noInstallRecord`, `linkInPath`, `toolFailed`, `stillRefused` |
| `pending_install_drive_prompt` | - | Untyped. The open install-drive prompt or `null` (`preauth_drive::InstallDrivePrompt`), the same payload as `install-drive-prompt-event`: the default drive is short of space for an install the launcher was asked to start, and other drives are offered (`kind` `picker`, or no drive fits / no permission) |
| `answer_install_drive_prompt` | `promptId`, `root` | Pick a drive root for that prompt (`null` = not now) |
| `is_signed_out_install` | `appId` | `bool`: the download was started signed out from an installer request ("preauth" install); the downloads page then shows its name from the catalog cache |
| `preauth_skips_welcome` | - | `bool`: an installer request is pending, so first run skips the welcome screen (`Ftue.PreauthCheckFailed`) |
| `get_remembered_launch_choices` | `appId` | `RememberedLaunchChoices { playAnyway, playOffline }` (`settings::game_settings`, stored in per-game settings as `rememberedLaunchChoices`) |
| `set_remembered_launch_choice` | `appId`, `choice` (`playAnyway` / `playOffline`), `remembered` | Remember ("don't ask again") or forget a launch dialog answer; the game settings reset clears both |
| `cloud_save_stop_download` | `appId` | Stop the background cloud save download that runs before launch (`cloud-save-download-event`; paused on network / disk space) |
| `get_compat_prefix_size` | `appId` | `number \| null`: bytes of the game's compatibility (Proton) prefix, shown in the uninstall dialog next to `deleteCompatData` (`commands::compat`, Linux) |
| `get_fortnite_eac_readiness` | - | `FortniteEacCheck[]` (`compat::eac_readiness`): Linux Easy Anti-Cheat setup checks for Fortnite that fail (values and conditions in [Linux](../Linux.md#fortnite-anti-cheat-readiness)); drives the "Additional setup required" dialog (also pushed as `fortnite-eac-warning-event`) |
| `acknowledge_fortnite_eac_warning` | - | Record "Continue anyway" on that dialog, then replay the install / launch |
