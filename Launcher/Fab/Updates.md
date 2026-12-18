# Fab updates

Two separate checks exist in 0.137. Both compare the installed `buildVersion` of an artifact with the current `Live` build from [Resolve Build Versions](../../EpicGames/Web/Fab/UE/ResolveBuildVersions.md) (added in 0.137), and confirm a difference against the artifact's manifest ([Get Manifest](../../EpicGames/Web/Fab/Artifacts/GetManifest.md)) before reporting it.

## Launcher-installed Fab items (`download::fab_update`)

Covers installation records with Fab content (engine plugins, `isFab` installs). Runs once per sign-in after a short delay (`pre_check_delay`); that it rides on the game update check is inferred:

1. Walk the account's [library](../../EpicGames/Web/Fab/Library/GetLibrary.md) (`Fab library fetched for this sign-in's update check installations=...`).
2. `candidates_for_installations` builds one `{ artifactId, catalogId, sandboxId }` per installation and groups them by platform (`bulk_platform`).
3. `resolve_in_batches` posts the batches. A 500 splits the batch until the failing item is alone, which is marked unknown; there is a call budget.
4. `candidates_from_bulk` keeps items whose `buildVersion` differs; `confirmed_update` reads the artifact manifest and drops candidates whose manifest says the installed build is current (`Fab update candidate dropped: the manifest says the installed build is current`).
5. What is left shows as an update in the library (`Fab update available library=...`; `Fab update check complete (once per sign-in) manual_updates=...`). Updating runs the normal install pipeline.

`provenance_backfill` runs alongside it. It links engine plugin installations to their Fab listing (uid from the library item's `url`) so the content view can name them (`Fab provenance backfill wrote ...`, reusing the saved library walk when possible).

## Placements (`fab::update_check`)

Started by `fab_check_updates({ force })` (no frontend caller in 0.137). Items are all [placements](Placements.md) plus engine plugin installations (`placement_items`, `engine_plugin_items`), deduplicated. Results are cached; without `force` a recent answer is served (`Fab.UpdateCheckCacheHit`, `fromCache: true`).

1. Items with a Windows / Mac platform go to the bulk endpoint (`answer_from_bulk`).
2. Items the bulk endpoint cannot take are answered from a library walk (that this means items with no Windows / Mac mapping, i.e. the Linux case, is inferred; the API rejects `Linux`): the newest `projectVersions[].buildVersions[]` per artifact (`answer_from_walk`, `latest_by_artifact`; `linuxWalk: true`; `Fab library walk failed; Linux items stay unchecked`).
3. `build_confirm` takes the candidates whose build differs, groups them per artifact, reads the manifest and writes a `buildCheck` amendment with `result` `differs`, `older`, `unavailable` (Fab refused the manifest) or `unrecognised` (`Fab.BuildConfirmDecision`). A refused manifest marks the artifact's placements unavailable.
4. Each placement gets `update` (`FabUpdateStatus`): `updateAvailable` + `latestBuildVersion`, `upToDate`, or `unknown` + `reason` (`noBuildForPlatform`, `unsupported`, `batchFailed`, `notChecked`, `notInResponse`, `buildUnverified`).

Returns `FabUpdateCheckSummary`:

```json
{
  "checked": 12,
  "batches": 2,
  "updatesAvailable": 1,
  "unknown": 0,
  "splitBatches": 0,
  "checkedAt": 1797607151000,
  "fromCache": false,
  "linuxWalk": true
}
```

_Shape from the serializer, values inferred._ If the signed-in account changes mid-check, the result is dropped (`Fab update check orphaned: the signed-in account changed during the fetch`). A check whose request never reached the service is retried once.

`fab_placement_action({ action: { action: "update", placementId } })` only updates engine plugin placements in 0.137 (`updating placement ... is not available yet: only engine plugins update from the content view`); those enqueue an engine plugin update (`Fab engine plugin update enqueued from the content view`).

## Build backfill (`fab::build_backfill`)

Placements recorded without a `buildVersion` (adopted detections, older records) get one when possible (run after sign-in, inferred from `build_backfill::spawn` and the per-sign-in walk messages): from the library walk ids, a sibling build of the same listing, the previous launcher's manifest for that artifact (`V1Source`, `fab::detect::v1::read_artifact_manifest`), or by comparing the files on disk with a candidate manifest's file list (`fab::artifact_match`, `tried_on_disk`). Skipped when the ledger is unreadable (`build backfill skipped, the placements ledger is unreadable`).
