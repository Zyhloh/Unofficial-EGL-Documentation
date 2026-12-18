## Data Router Service - Data Router: Send Data

Analytics + log sink of the launcher (`eglv2_lib::telemetry::sinks::datarouter`). Events are spooled to `telemetry/spool/*.jsonl` and sent in batches; a live session logged `Data Router batch sent status=204 count=12 app_id="LauncherV2"`. Gated by the `telemetry-datarouter-sample-rate`, `telemetry-datarouter-log-levels` and (0.137) `telemetry-datarouter-log-sample-rate` / `telemetry-datarouter-log-staff-force-send-enabled` flags and `-disable-telemetry` / `EGL_DISABLE_TELEMETRY`.

URL: https://datarouter.ol.epicgames.com/datarouter/api/v1/public/data \
Method: POST \
Auth Required: No

## Headers
`Content-Type`: application/json <br/>
`User-Agent`: `<AppID>/<AppVersion> Windows/10.0.<build>`, e.g. `LauncherV2/0.95.1+ge288862 Windows/10.0.<build>` (`Windows/unknown` when the OS version cannot be read). 0.137 builds it in `eglv2_lib::user_agent::telemetry_user_agent` as `<AppID>/<AppVersion> <platform_version_token>`. On Linux the token is `Linux/<kernel release>` (sysinfo `kernel_version`, the `uname -r` string, keeping only `A-Z a-z 0-9 . - _`), e.g. `Linux/6.12.10-arch1-1`; `Linux/unknown` when the release cannot be read or is empty after filtering <br/>

## Query Parameters
`SessionID`: Launcher session id (uuid) <br/>
`AppID`: `LauncherV2` (release builds), `LauncherV2.Dev` (others) <br/>
`AppVersion`: `0.95.1+ge288862` <br/>
`UserID`: Account id, empty when signed out <br/>
`AppEnvironment`: Lowercased environment: `prod`, `gamedev` or `ci` <br/>
`UploadType`: `eteventstream` <br/>

## Body
```json
{
  "Events": [
    {
      "EventName": "Launcher.Log",
      "DateOffset": "+00:00:00.000",
      "event_id": "<eventId>",
      "level": "...",
      "origin": "...",
      "session_time_ms": 1234,
      "sample_rate": 1,
      "schema_version": 4
    }
  ]
}
```

`Events`, `EventName`, `DateOffset` and the snake_case keys are from the binary; values are placeholders. Other events (`Settings.Snapshot`, `Store.PurchaseCompleted`, ...) carry their own props next to the common ones (`wall_ms`, `account_id`, `device_id`, `session_id`, `release_type`, `release_channel`, `launcher_version`). `schema_version` is 4 in 0.95.2.

The `UnrealEngineLauncher{_GD|}.{Release|Dev}` template next to this code is the `AppID` of the EOS sink ([Send Events](../Telemetry/SendEvents.md)), not a Data Router value.

Each spool record has a `dests.dataRouter` entry. Up to 0.115 a subset of events (`App.Opened`, `Auth.*`, `Tab.Visited`, `UpdateCheck.Completed`, `Library.Refreshed`) also got a `dests.mixpanel` copy sent to Mixpanel (`distinctId` = device id, `accountId` null); Mixpanel is removed in 0.137, where the Data Router is the only analytics sink besides the EOS one. The AppID is unchanged in 0.137 (`LauncherV2` for release builds, `LauncherV2.Dev` otherwise, `app_id_for_release_type`; live on Linux: `Data Router batch sent status=204 count=12 app_id="LauncherV2"`). Log rows go through their own gate in 0.137 (`datarouter_logs`, off in the observed session: `datarouter_logs_enabled=false`).

---

_Example Response_

`204 No Content`
