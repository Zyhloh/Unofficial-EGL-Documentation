# Fab and Unreal Engine IPC added in 0.137

Commands added in 0.137 for Fab content and Unreal Engine. The other `fab_*` / `*_ue_*` commands are in [IPC - Unreal Engine and Fab](../IPC/UnrealFab.md). Args are the keys of the object passed to `invoke`. Wrappers are in `bindings-*.js` (`commands.*`).

| Command | Args | Returns | Purpose |
| --- | --- | --- | --- |
| `fab_placements_for_target` | `target`: `{ kind: project / engine / library / dcc, path, engineInstallationId }` (`engineInstallationId` string or `null`) | `FabTargetContent` | [Placements](Placements.md#reading) and detected items for one target. No frontend caller |
| `fab_placement_action` | `action`: `{ action: update / remove, placementId }`, `{ action: adoptDetected / revealDetected, detectedId }` or `{ action: describeDetected, target }` | `null` | [Remove](Placements.md#removal), [update](Updates.md#placements-fabupdate_check), adopt / reveal / describe a [detected item](Detection.md#actions). No frontend caller |
| `fab_detect_scan` | `action`: `start` / `ensure` / `cancel` / `status` | `FabDetectSnapshot` | [Detection](Detection.md#command). No frontend caller |
| `fab_check_updates` | `force` (bool) | `FabUpdateCheckSummary` | [Placement update check](Updates.md#placements-fabupdate_check). No frontend caller |
| `fab_list_leftovers` | `sizes` (bool) | `[{ listingUid, title, bytes }]` | Unfinished FabLibrary downloads ([Leftovers](Leftovers.md)); Settings > Downloads |
| `fab_remove_leftover` | `listingUid` | `null` | Delete one of them |
| `list_ue_launch_engines` | - | `[{ path, identity, version, custom }]` (`UeLaunchEngineDto`) | Engines that can open a project, for the projects "Open with" dialog (`projects.openWith.title`); the first entry is preselected |

`fab_placement_action`, `fab_placements_for_target`, `fab_detect_scan`, `fab_check_updates` live in `commands::fab_content`; the leftover commands in `commands::fab_egl`; `list_ue_launch_engines` in `commands::fab_ue`.

`fab_refund_policy` and `ue_projects`, listed as new commands by the 0.115 -> 0.137 diff, are not commands: `fab_refund_policy` is an `open_account_link` key ([Refund Policy](../../EpicGames/Web/Fab/Pages/RefundPolicy.md)) and `ue_projects` is the launch source / search context string of the projects page (`startLaunch("ue_projects")`). The projects list is still `list_ue_projects`.

## Events

| Event | Payload | When |
| --- | --- | --- |
| `fab://add-to-project` | `{ listingUid, compatibility, distributionMethod }` | Open the target picker for a stashed UE listing ([Downloads](Downloads.md)) |
| `fab://download-display` | `{ appId, source, title, imageUrl, listingUid }` | Label a Fab row in the download manager |
| `fab://listing-described` | string (key of the described listing; that it is the listing uid is inferred) | Added in 0.137. Once per listing whose title / thumbnail `describeDetected` resolved (`ListingMetaStore::remember`) |
| `custom-engines-updated-event`, `ue-projects-measured-event`, `ue-gates-updated-event` | - | Engine / project lists changed |
