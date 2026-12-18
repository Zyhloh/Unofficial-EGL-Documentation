# Fab leftovers

Added in 0.137. Two cleanups use the word "leftover".

## Unfinished FabLibrary downloads

Settings > Downloads shows "Unfinished Fab downloads" (`settings:downloads.fab.leftovers.*`: "Fab downloads that didn't finish. Removing them frees disk space without changing your projects.") with Review / Remove / Remove all.

| Command | Args | Returns |
| --- | --- | --- |
| `fab_list_leftovers` | `sizes` (bool: measure folder sizes) | `FabLeftover[]`: `{ listingUid, title, bytes }` |
| `fab_remove_leftover` | `listingUid` | `null` |

`fab::leftovers::find` reads the FabLibrary log (`fab.jsonl`) and offers each listing record that has a folder on disk but no complete download (`Scanned ... Fab library records for leftovers; ... busy, ... unfinished with a folder on disk`). Listings with a running download are skipped (busy), and unreadable records are not offered (`Could not read a Fab library record; it is not offered as a leftover`). Removal deletes the listing's files under the FabLibrary folder only after checking that the folder is a FabLibrary listing folder (`refusing to clear ...: not a FabLibrary listing folder`), and marks the record unfinished or drops it (`Fab.LeftoverRemoved`, `Fab.LeftoverRemoveRefused`). Projects are not touched. The UI removes items one by one and sums `bytes` for the toast ("Removed # unfinished Fab downloads and freed {size}").

## Engine plugin folders after uninstall (`engines::plugin_leftovers`)

When an engine or engine plugin installation is uninstalled (`uninstall::apply_deletion_plan`), plugin folders under the engine's `Engine/Plugins` (`Marketplace`, `Fab`) that the deletion plan did not cover are looked at:

1. `plugin_roots` finds plugin roots by their `.uplugin` descriptor (`find_descriptor`).
2. `unclaimed_roots` drops roots that another installation still claims, by reading the neighbouring installations' manifests (`Checked the other installations' manifests for the plugin's folders neighbours=...`, `Engines.PluginFolderClaimed`).
3. `removable_root` refuses symlinks / junctions (`Engines.PluginRootIsLink`), roots that resolve outside `Engine/Plugins` (`Plugin root resolves outside Engine/Plugins; not removing it`), and folders holding another plugin's descriptor (`Another plugin's descriptor is inside this folder; keeping it`).
4. The rest is removed (`Engines.PluginFolderRemoved`); otherwise `Install.Uninstall.PluginFolderKept` is logged.

A plugin record whose directory is gone and whose parent engine is not installed is dropped as orphaned (`Engine plugin record is orphaned (directory gone, no installed parent); removing the record only`).
