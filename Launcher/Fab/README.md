# Fab and Unreal Engine content

How the launcher gets Fab content into Unreal projects, engines, DCC apps and the FabLibrary folder, and how it finds, updates and removes it again. Reversed from `0.137.0+gee72a20` (Linux AppImage, symbols); module names are Rust paths in `eglv2_lib`. Web endpoints are in [EpicGames / Web / Fab](../../EpicGames/Web/Fab/README.md), IPC tables in [IPC - Unreal Engine and Fab](../IPC/UnrealFab.md) and [IPC](IPC.md).

## Pages

- [Bridge](Bridge.md): `window.ue` in the `fab-webview`, how a page click becomes a native download
- [Downloads](Downloads.md): UE-format downloads (manifest + chunks), file downloads (`fab-blob`), add to project, code plugins, staging, resume after restart
- [Placements](Placements.md): the placements ledger (`fab/placements.jsonl`), what a placement is, removal
- [Detection](Detection.md): finding Fab content the launcher did not place (`fab_detect_scan`)
- [Updates](Updates.md): update checks for placements and for launcher-installed Fab items
- [Leftovers](Leftovers.md): unfinished FabLibrary downloads and engine plugin folders left after uninstall
- [Local Data](LocalData.md): Fab files under the data dir, previous-launcher imports
- [IPC](IPC.md): commands added in 0.137 with their argument and return shapes

## Pieces

| Module / crate | Role |
| --- | --- |
| `api::fab` (`FabApi`) | Fab web API client: library page, artifact manifest, bulk build versions, listing, file download info |
| `commands::fab` | `fab-webview` lifecycle, navigation gate, locale cookie |
| `commands::fab_egl` | Native side of `window.ue.fab` (`fab_egl_*`), FabLibrary downloads, DCC export, leftovers |
| `commands::fab_ue` | Engines, projects, add to project, code plugin installs (`fab_ue_*`, `*_ue_*`) |
| `commands::fab_content` | Placements and detection IPC (`fab_placements_for_target`, `fab_placement_action`, `fab_detect_scan`, `fab_check_updates`) |
| `fab::ue_download` | Manifest-based UE downloads into a listing folder or straight into a target |
| `fab::ue_project_plugin` | Staged install of a code plugin into a project |
| `fab::placements` + crate `fab-placements` | Placements ledger |
| `fab::detect` | Detection scan, library walk memory, listing metadata |
| `fab::update_check`, `fab::build_confirm`, `fab::build_backfill` | Placement update check and build bookkeeping |
| `download::fab_update`, `download::fab_restore` | Updates of launcher-installed Fab items, restoring interrupted Fab downloads |
| `fab_import`, `fab_migration` | Import of the previous launcher's Fab index, migration of the 0.115 `fab/library.json` |
| `engines::plugins`, `engines::plugin_leftovers`, `engines::entitlement` | Engine plugin rows, plugin folders on uninstall, engine EULA / entitlement gate |
| crates `fab-library`, `fab-blob`, `fab-export`, `fab-dcc-plugins`, `fab-ue-targets` | FabLibrary log, file downloader, DCC export payloads, DCC plugin catalogue, engine / project discovery |

## Targets

A Fab item lands in one of four target kinds (`FabTargetKind`): `project` (a `.uproject` folder), `engine` (an engine install root, for code plugins), `dcc` (a running DCC app reached through its export plugin socket) and `library` (the FabLibrary download folder). Engines and projects come from `fab-ue-targets`: launcher engine installations, custom / source engines (`ue/custom-engines.json`), project locations (`project-locations.json`) and the previous launcher's registrations (`registered_by_egl_v1`). `fab_ue_compatible_targets` ranks them for one listing (`UeTargetDto`: `compat`, `compatBasis` `declared` / `engine`, `hiddenReason` `noBuildForVersion` / `noListingBuilds`, `pluginStatus` `absent` / `elsewhere` / `incomplete`).

Code plugins go only into engines the launcher installed (`no launcher-installed engine at ...; a plugin can only be installed into an engine the launcher installed`) and become child installations of that engine (`parentInstallationId`). Removing an engine plugin is refused while the editor runs (`engines::editor::refuse_while_editor_runs`).

## Linux

The Fab API knows only `Windows` and `Mac`. The Linux build asks for `Windows` builds of UE content (`api::fab::fab_ue_platform`) and checks items it cannot map to a platform by walking the library instead of the bulk endpoint ([Updates](Updates.md)). Removed files go to the desktop trash through `gio trash`, else they are deleted (`no trash available (gio trash failed); deleting permanently`).
