# Fab updates

Two separate checks exist in 0.137. Both compare the installed `buildVersion` of an artifact with the current `Live` build from [Resolve Build Versions](../../EpicGames/Web/Fab/UE/ResolveBuildVersions.md) (added in 0.137), and confirm a difference against the artifact's manifest ([Get Manifest](../../EpicGames/Web/Fab/Artifacts/GetManifest.md)) before reporting it.

## Launcher-installed Fab items (`download::fab_update`)

Covers installation records with `isFab: true` (the only test in `fab_installations_to_check`). Not part of the game update check: a task spawned at startup (`run` setup, code in `download/manager/update_check.rs`) listens for `AuthEvent`s and runs `run_fab_pass_for_sign_in` once per sign-in. With no Fab installations it makes no call (`Fab update check: no Fab installations, so no Fab call and no wait for one`); otherwise it waits `pre_check_delay` (60 s plus a random 0-30 s, `waiting out the startup burst`), then `check_and_auto_update_fab` (one retry on a transport error). A sign-in to another account mid-pass orphans the pass and the new account gets its own:

1. Walk the account's [library](../../EpicGames/Web/Fab/Library/GetLibrary.md), 100 items per page, at most 1000 pages (`Fab library fetched for this sign-in's update check installations=...`).
2. `candidates_for_installations` builds one `{ artifactId, catalogId, sandboxId }` per installation and groups them by platform (`bulk_platform`: `Windows` / `Win64` / `Win32` -> `Windows`, `Mac` / `MacOS` / `macOS` -> `Mac`, anything else has no bulk platform).
3. `resolve_in_batches` (inlined) posts each platform group in batches of 100 items. A server error splits the batch until the failing item is alone, which is marked unknown. The budget is 64 bulk calls per pass (split batches count); after that the remaining items count as failed (`Fab bulk resolve hit its call budget`).
4. `candidates_from_bulk` keeps items whose `buildVersion` differs; `confirmed_update` reads the artifact manifest and drops candidates whose manifest says the installed build is current (`Fab update candidate dropped: the manifest says the installed build is current`).
5. What is left shows as an update in the library (`Fab update available library=...`; `Fab update check complete (once per sign-in) manual_updates=...`). Updating runs the normal install pipeline.

`provenance_backfill` runs alongside it. It links engine plugin installations to their Fab listing (uid from the library item's `url`) so the content view can name them (`Fab provenance backfill wrote ...`, reusing the saved library walk when possible).

## Placements (`fab::update_check`)

Started by `fab_check_updates({ force })` (no frontend caller in 0.137). Items are all [placements](Placements.md) plus engine plugin installations (`placement_items`, `engine_plugin_items`), deduplicated. Results are cached; without `force` a recent answer is served (`Fab.UpdateCheckCacheHit`, `fromCache: true`).

1. Items with a bulk platform go to the bulk endpoint (`answer_from_bulk`), in the same batches of 100 with the same 64-call budget. Only engine plugin items get a platform (`bulk_platform` of the installation's platform, as above); placement items are built without one.
2. Items without a bulk platform (every placement, and engine plugins installed for another platform such as `Linux`, which the API rejects) are answered from a library walk (filter `check_updates::{closure#4}`, 100 items per page, at most 1000 pages): the newest `projectVersions[].buildVersions[]` per artifact (`answer_from_walk`, `latest_by_artifact`; `linuxWalk: true`; `Fab library walk failed; Linux items stay unchecked`).
3. `build_confirm` takes the candidates whose build differs, groups them per artifact, reads the manifest and writes a `buildCheck` amendment with `result` `differs`, `older`, `unavailable` (Fab refused the manifest) or `unrecognised` (`Fab.BuildConfirmDecision`). A refused manifest marks the artifact's placements unavailable.
4. Each placement gets `update` (`FabUpdateStatus`): `updateAvailable` + `latestBuildVersion` + `checkedAt`, `upToDate` + `checkedAt`, or `unknown` + `reason` (`noBuildForPlatform`, `unsupported`, `batchFailed`, `notChecked`, `notInResponse`, `buildUnverified`) with no `checkedAt`.

Returns `FabUpdateCheckSummary`:

```json
{
  "checked": 12,
  "batches": 2,
  "updatesAvailable": 1,
  "unknown": 0,
  "splitBatches": 0,
  "checkedAt": "2026-12-18T09:40:02Z",
  "fromCache": false,
  "linuxWalk": true
}
```

_Shape from the serializer, values inferred._ The five counters are `u32`, `checkedAt` a string or `null`, `fromCache` / `linuxWalk` booleans. If the signed-in account changes mid-check, the result is dropped (`Fab update check orphaned: the signed-in account changed during the fetch`). A check whose request never reached the service is retried once.

`fab_placement_action({ action: { action: "update", placementId } })` only updates engine plugin placements in 0.137 (`updating placement ... is not available yet: only engine plugins update from the content view`); those enqueue an engine plugin update (`Fab engine plugin update enqueued from the content view`).

## Build backfill (`fab::build_backfill`)

Placements recorded without a `buildVersion` (adopted detections, older records) get one when possible (run after sign-in, inferred from `build_backfill::spawn` and the per-sign-in walk messages): from the library walk ids, a sibling build of the same listing, the previous launcher's manifest for that artifact (`V1Source`, `fab::detect::v1::read_artifact_manifest`), or by comparing the files on disk with a candidate manifest's file list (`fab::artifact_match`, `tried_on_disk`). Skipped when the ledger is unreadable (`build backfill skipped, the placements ledger is unreadable`).
