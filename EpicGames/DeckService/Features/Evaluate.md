## Deck - Features: Evaluate Features

Evaluates a set of feature flags for one machine and returns their served values. Polled by the launcher (`eglv2_lib::launchdarkly::relay_actor`, `src\launchdarkly\relay_http.rs`) at start and then every `flag-poll-interval-minutes` (15), logged as `flag relay poll ok flags=37` (0.115) / `flag relay poll ok, nothing changed flags=59` (0.137) (`Flags.RelayPolled`).

URL: https://distro-gateway-prod.ol.epicgames.com/deck/v1/features \
Method: POST \
Auth Required: No

## Headers
`Content-Type`: application/json <br/>

## Body

```json
{
  "flags": {
    "presence-mode": "social-overlay",
    "quiet-hours-enabled": true,
    "self-update-mode": "disabled"
  },
  "context": {
    "kind": "multi",
    "machine": {
      "environment": "prod",
      "os": "linux",
      "arch": "x86_64",
      "currentVersion": "0.137.0+gee72a20",
      "releaseChannel": "stable"
    },
    "user": {
      "anonymous": true
    }
  }
}
```

`flags`: Required. Object of flag key to the client's default value <br/>
`context`: `RelayContext` with a `machine` (`RequestAttributes`: `environment` `prod` / `gamedev` / `ci`, `os`, `arch`, `currentVersion`, `releaseChannel` `stable` / `stage` / `canary` / `manual`) and an anonymous `user` <br/>

---

_Example Response_

```json
{
  "presence-mode": "social-overlay",
  "quiet-hours-enabled": false,
  "self-update-mode": "forced"
}
```

One entry per requested key. A key the relay does not know comes back with the default that was sent.

Added in 0.137: `get_absent_flag_keys` lists the registry keys the relay does not know (`relay_http::fetch_absent_keys`). It sends one evaluate request with all 59 registry keys, each with the string default `__eglv2_flag_absent__`. `relay_http::absent_keys` then walks the registry: a key that comes back as exactly that string is absent. The result is the sorted list of absent keys, or nothing (no list) when a registry key is missing from the response or when all 59 come back as the sentinel.

Live probe on 18 December 2026 (61 keys, all with the sentinel, Linux context): 200, 52 keys served, 9 echoed back as absent: `in-place-parallel-giants-enabled`, `v1-demolition-enabled`, `launch-code-wait-seconds`, `game-auto-update-inactivity`, `clips-enabled`, `cloud-saves-background-download`, `download-chunk-connections-max`, `linux-unavailable-apps`, `login-email-gate-enabled`. `telemetry-mixpanel-sample-rate`, removed from the 0.137 registry, is still served.

## Served values

Values served on 13 November 2026 (launcher 0.115) that differ from the client defaults (all 37 registry flags were requested):

| Flag | Client default | Served |
| --- | --- | --- |
| `cloud-saves-enabled` | `false` | `true` |
| `feedback-enabled` | `false` | `true` |
| `whats-new-modal-enabled` | `false` | `true` |
| `in-place-updates-enabled` | `true` | `false` |
| `quiet-hours-enabled` | `true` | `false` |
| `self-update-mode` | `"disabled"` | `"forced"` |
| `self-update-target-version` | `""` | `"0.115.0+gd6d2ef8"` |
| `self-update-cdn-base-urls` | `[]` | `["https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2"]` |
| `self-update-lazy-hold-minutes` | `60` | `1` |
| `dev-build-polling-tiers` | `null` | `{"turbo": 2, "fast": 10}` |

Values cached by launcher 0.137 on Linux (`cache/prod/launchdarkly/relay-flags.json`, `version` 2, 59 flags, written 18 December 2026). "Known" is the result of the sentinel probe; for unknown keys the cached value is the client default.

| Flag | Client default (0.137) | Served | Known |
| --- | --- | --- | --- |
| `clips-enabled` (0.137) | `false` | `false` | no |
| `cloud-saves-background-download` (0.137) | `false` | `false` | no |
| `cloud-saves-enabled` | `false` | `true` | yes |
| `dev-build-polling-tiers` | `null` | `{"fast":10,"turbo":2}` | yes |
| `develop-news-enabled` | `false` | `false` | yes |
| `developer-mode` | `false` | `false` | yes |
| `download-chunk-connections` (0.137) | `0` | `false` | yes |
| `download-chunk-connections-max` (0.137) | `0` | `0` | no |
| `dpop-nonce-enabled` | `true` | `true` | yes |
| `exp-download-adaptive-concurrency` (0.137) | `null` | experiment `download-adaptive-concurrency` rev 5, running, 100%: control 50, adaptive 50 | yes |
| `exp-download-chunk-connections` (0.137) | `null` | experiment `download-chunk-connections` rev 6, running, 100%: control 50, pool 50 | yes |
| `exp-download-repair-local-reuse` (0.137) | `null` | experiment `download-repair-local-reuse` rev 5, running, 100%: control 50, on 50 | yes |
| `exp-download-reuse-hash` (0.137) | `null` | experiment `download-reuse-hash` rev 5, running, 100%: control 50, on 50 | yes |
| `exp-download-slot-release` (0.137) | `null` | experiment `download-slot-release` rev 5, running, 100%: control 50, on 50 | yes |
| `exp-h2-ping-wake-rebuild` (0.137) | `null` | experiment `h2-ping-wake-rebuild` rev 6, running, 100%: control 50, on 50 | yes |
| `feedback-enabled` | `false` | `true` | yes |
| `feedback-ingest-url` | `""` | `""` | yes |
| `flag-poll-interval-minutes` | `15` | `15` | yes |
| `fortnite-linux-unavailable` | `true` | `false` | yes |
| `game-auto-update-inactivity` (0.137) | `null` | `null` | no |
| `game-invites-legacy` | `true` | `true` | yes |
| `game-invites-party-ping` | `true` | `true` | yes |
| `game-invites-weblink` | `false` | `false` | yes |
| `game-update-check-at-launch-enabled` | `true` | `true` | yes |
| `game-update-check-exit-spread-minutes` | `5` | `5` | yes |
| `game-update-check-interval` | `20` | `20` | yes |
| `game-update-check-jitter` | `1.5` | `1.5` | yes |
| `game-update-check-retry-enabled` | `true` | `true` | yes |
| `in-place-parallel-giants-enabled` (0.137) | `true` | `true` | no |
| `in-place-updates-enabled` | `true` | `true` | yes |
| `install-disk-profile-enabled` | `true` | `true` | yes |
| `launch-code-wait-seconds` (0.137) | `30` | `30` | no |
| `linux-unavailable-apps` | `[]` (backend only) | `[]` | no |
| `partner-ea-uri-scheme` | `"auto"` | `"auto"` | yes |
| `pc-bang-namespaces` (0.137) | `[]` | `["fn"]` | yes |
| `preauth-free-claim-offers` (0.137) | `{}` | `{"fn:4fe75bbc5a674f4f9b356b5c90567da5":{"namespace":"fn","offerId":"09176f4ff7564bbbb499bbe20bd6348f"}}` | yes |
| `preauth-install-enabled` (0.137) | `false` | `false` | yes |
| `preloads-enabled` | `false` | `false` | yes |
| `presence-mode` | `"social-overlay"` | `"social-overlay"` | yes |
| `quiet-hours-enabled` | `true` | `false` | yes |
| `self-update-cdn-base-urls` | `[]` | `["https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2"]` | yes |
| `self-update-forced-hold-minutes` | `15` | `15` | yes |
| `self-update-idle-apply-minutes` (0.137) | `0` | `60` | yes |
| `self-update-lazy-hold-minutes` | `60` | `1` | yes |
| `self-update-mode` | `"disabled"` | `"forced"` | yes |
| `self-update-target-version` | `""` | `"0.137.0+gee72a20"` | yes |
| `social-avatars` (0.137) | `{"enabled":false}` | `{"enabled":false}` | yes |
| `social-avatars-backend` (0.137) | `{}` | `{"deploymentId":"9c9906b240c74a92a6b9100d6e4ccbd0","host":"api.epicgames.dev"}` | yes |
| `social-panel` | `true` | `true` | yes |
| `staff-cdn-mirrors` (0.137) | `[]` | see below | yes |
| `telemetry-datarouter-log-levels` | `["event","info","warn","error","fatal"]` | `["event","info","warn","error","fatal"]` | yes |
| `telemetry-datarouter-log-sample-rate` | `0.05` | `0.05` | yes |
| `telemetry-datarouter-log-staff-force-send-enabled` (0.137) | `true` | `true` | yes |
| `telemetry-datarouter-sample-rate` | `1` | `1` | yes |
| `telemetry-eos-datarouter-sample-rate` | `1` | `1` | yes |
| `telemetry-heartbeat-interval-secs` | `300` | `300` | yes |
| `telemetry-sentry-sample-rate` | `1` | `1` | yes |
| `v1-demolition-enabled` (0.137) | `false` | `false` | no |
| `whats-new-modal-enabled` | `false` | `false` | yes |

`download-chunk-connections` is a number in the registry but the relay serves `false`. `staff-cdn-mirrors` is served as `[{"label": "Fastly", "origin": "https://egdownload.fastly-edge.com"}, {"label": "Akamai", "origin": "https://epicgames-download1.akamaized.net"}, {"label": "CloudFront", "origin": "https://egs-cloudfront-chunks.epicgamescdn.com"}, {"label": "Google", "origin": "https://google.epicgamescdn.com"}]`.

Compared with 13 November (0.115): `whats-new-modal-enabled` went back to `false`, `in-place-updates-enabled` to `true`, `fortnite-linux-unavailable` is now served `false`, `self-update-target-version` moved to `0.137.0+gee72a20`.

Experiment values (`exp-*`) are configs, not plain values; the launcher buckets itself, see [Architecture](../../../Launcher/Architecture.md#experiments). Full shape:

```json
{
  "allocation": 100,
  "name": "download-slot-release",
  "revision": 5,
  "salt": "1",
  "schemaVersion": 1,
  "status": "running",
  "unit": "device",
  "variants": [
    {"name": "control", "weight": 50},
    {"name": "on", "weight": 50}
  ]
}
```

Errors:

| Request | Response |
| --- | --- |
| No `flags` | 400 `{"message":"flags is a required parameter.","correlationId":"..."}` |
| `GET` | 404 `{"message":"Route GET:/api/v1 not found","error":"Not Found","statusCode":404}` |
| `flags` as an array or string | 200, but the relay spreads it into an index-keyed object (`{"0":"presence-mode"}`), so the client must send an object |
