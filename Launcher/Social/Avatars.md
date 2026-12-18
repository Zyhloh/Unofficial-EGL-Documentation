# Social Overlay - Avatars on Toasts

Added in 0.137. The launcher draws avatar "discs" on its own social toasts (chat / friend notifications from `social://notify` and game invites from `social://game-invite-received`). Rust module `eglv2_lib::social::avatars`; the shell side is in `main-*.js`. The overlay's own avatars are separate and use the [Avatar Service](../../EpicGames/AvatarService/README.md) directly.

Current state (2026-12-18): the flag `social-avatars` is served as `{"enabled": false}` and the Avatar Service answers 403 to every account, so toasts show the gradient + initial fallback only.

## Flow

1. The overlay sends a `social/notify` notification ([Bridge](Bridge.md)). Avatar fields the launcher reads (`admission::admit`): `senderId`, `avatarUrls` (`{ accountId: url }`), `avatarUrl`, `avatarTargetId`, `avatarTargetUrl`, plus the overlay's `gradient` / `avatar` or `gradientSource` / `avatarSource` / `gradientTarget` / `avatarTarget`. Overlay `8a25a5dd...` sends `avatarUrls`, `senderId` and the gradient/avatar fields; `avatarUrl`, `avatarTargetId` and `avatarTargetUrl` are not in it. Ids must be 32 hex chars, URLs must be well formed; otherwise the URLs are dropped (`social/notify: invalid id; handled as a legacy notify`, `social/notify: opt-in fields without an id; handled as a legacy notify`).
2. The launcher builds a descriptor and attaches it to the shell event as `avatar`:

   ```json
   {
     "requestId": "94b1569506b04f9f8557af611e8c5e47",
     "layout": "single",
     "discs": [{ "gradient": "pink", "initial": "Z" }]
   }
   ```

   `layout`: `single` (one disc), `two` (source + target), `partial`. `gradient` is one of `amber`, `blue`, `cyan`, `green`, `indigo`, `lime`, `orange`, `pink`, `purple`, `red`, `yellow` (`gradient_for_account_id` picks one from the account id when the overlay gave none). The shell keeps at most 2 characters of `initial` and rejects anything else (`Social.AvatarDescriptorRejected`, the toast keeps its type icon).
3. When the toast is shown the shell calls `social_avatar_start` `{ requestId, toastId }` (`socialAvatarStart`); an unshown or dropped toast sends `toastId: null`.
4. Rust picks a source per disc and loads the image (below).
5. Each finished disc is pushed as `social://avatar-ready` `{ toastId, disc, src }`. `src` must match `img://localhost/avatar/<sha1>` or `http://img.localhost/avatar/<sha1>` (40 hex), otherwise the shell ignores it (`Social.AvatarReadyIgnored`). A ready disc on a two-disc layout replaces that disc's gradient; `partial` layouts are not updated.

## Disc sources

| Source | When |
| --- | --- |
| `overlay` | URL that came with the notification, if `overlayUrls` is on and the machine is in the `overlayUrlsFraction` cohort |
| `lookup` | Avatar from [Friends Assignments](../../EpicGames/AvatarService/Avatars/FriendsAssignments.md) for the sender, if `lookups` is on and the machine is in the `lookupsFraction` cohort |
| `no_source` | Neither applies |
| `switched_off` | `social-avatars` has the feature off |
| `outside_cohort` | Machine not in the rollout cohort |
| `own_account` | The disc is the signed-in account |

Cohorts are per machine: `rollout::in_cohort` hashes the machine login id with the salts `:SocialAvatars.SoUrls` (overlay URLs) and `:SocialAvatars.Ecm` (lookups); the salt-to-feature mapping is inferred.

## Lookups

The Avatar Service endpoint comes from the `social-avatars-backend` flag (`backend::EndpointWatch`):

| Field | Meaning |
| --- | --- |
| `host` | Host name, e.g. `api.epicgames.dev`. Missing: `avatar lookups dormant: no Avatar Service host configured` |
| `deploymentId` | Replaces `{deploymentId}` in the route |
| `assignmentsRoute` | Optional, default `/epic/avatar/v1/{deploymentId}/assignments/friends` |

The resulting URL must be `https` on a host ending in `.epicgames.com`, `.epicgames.net` or `.epicgames.dev`, else `avatar lookups dormant: the configured Avatar Service is not usable`; a usable one logs `avatar lookups active`. Only such hosts get the access token (`backend::may_carry_token`). Ids are cut into chunks of `lookupBatchSize` (default 100, clamped to 1..100) and each chunk is sent as the whole query `accountId=<id>,<id>` (`[String]::join(",")`, `format!("accountId={}")`, `Url::set_query` in `AccountLookups::open_batch`). A redirect answer is ignored (`avatar lookup answered with a redirect; ignored, the token never follows one`). Outcomes: `answered`, `refused` (401/403), `not_found`, `rate_limited` (honours `Retry-After`), `transient`, `invalid_response`, `redirected`, `no_token`. Answers are cached for `answerCacheSecs`; a failure breaker (`breakerThreshold`, `breakerHoldSecs`, `breakerMaxHoldSecs`) stops lookups after repeated failures. The answer is read from `assignments[].accountId` / `assignments[].avatar.url`.

## Images

- Only hosts in `imageAllowlist`, `https`, `.localhost` refused. Request `Accept: image/png, image/jpeg`. Redirects are followed only to allowed hosts.
- `/cdn-cgi/image/` URLs get their options rewritten (`height=<lookupImageHeight>`, format) before download (`image_url::rewrite_format`).
- Limits: `maxImageKiB`, `maxImageSide`, `imageTimeoutSecs`, `maxDownloads`, `maxQueuedDownloads`. The image is decoded and re-encoded (`decode::validate_and_encode`), named by its SHA-1.
- Cache: `memoryImages` in memory, disk cache (`diskCache`, `diskCacheMiB`, `diskCacheMaxAgeHours`, `diskWriteBudgetMiB`) under the launcher data folder. Failures are remembered for `rejectionMemorySecs` / `refusalMemorySecs` / `transientMemorySecs`.

## `social-avatars` flag fields

Read by `AvatarConfig::from_object`. Defaults were not recovered; the served value is only `{"enabled": false}`.

`enabled`, `overlayUrls`, `groupImages`, `diskCache`, `formatRewrite`, `lookups`, `overlayLookups`, `errorTelemetry`, `errorTelemetryRepeatSecs`, `overlayUrlsFraction`, `lookupsFraction`, `lookupImageHeight`, `lookupBatchSize`, `answerCacheSecs`, `lookupRetrySecs`, `lookupTimeoutSecs`, `imageAllowlist`, `maxImageKiB`, `maxImageSide`, `imageTimeoutSecs`, `maxDownloads`, `maxQueuedDownloads`, `memoryImages`, `diskCacheMiB`, `diskCacheMaxAgeHours`, `diskWriteBudgetMiB`, `rejectionMemorySecs`, `refusalMemorySecs`, `transientMemorySecs`, `breakerThreshold`, `breakerHoldSecs`, `breakerMaxHoldSecs`.

`errorTelemetry` sends backend error codes as telemetry. A QA mode emits sample error reports (`report::qa_samples`) built around the placeholder URL `https://qa-telemetry.invalid/epic/avatar/v1/00000000000000000000000000000000/assignments/friends` (`.invalid` never resolves, so nothing is requested; inferred); it needs `-debugtools` on an internal build (`avatar QA telemetry refused: it needs -debugtools on an internal build`).
