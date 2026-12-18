# Environments

EGL v2 builds one endpoint table at startup (`<eglv2_lib::config::EndpointUrls>::for_environment`, built from `EnvironmentConfig`). Checked against the Windows `0.115.0+gd6d2ef8` and the Linux `0.137.0+gee72a20` builds. There are two compiled host sets: **prod** and **gamedev**. The `ci` environment uses the gamedev host set (the table builder only branches on "prod or not"); the one exception is the feedback ingest stage (`/prod` vs `/ci`).

## Selecting the environment

| Source (`EnvironmentConfig.source`) | How |
| --- | --- |
| `default` | `prod` |
| `persisted` | `set_environment` (`{ env }`) writes `environment` into `settings/app-settings.json`, then the frontend relaunches. Staff-only UI (Settings > EG Staff) |
| `cliOverride` | `-epicenv=<prod\|production\|gamedev\|game-dev\|ci>` on the command line. `set_environment` fails with `Cannot change environment when CLI override is active` |

`get_environment_config` returns `{ "value": "prod", "source": "default" }`. Valid values (frontend list): `prod`, `gamedev`, `ci`.

Switching environment does not sign out: `auth.json` is keyed by environment (`Switching environment (no sign-out, env-keyed auth.json preserves both sessions)`), and the access token is stored per environment (Windows `auth/access-token-prod.dpapi`, Linux the Secret Service, see [Token Storage](Auth/TokenStorage.md)). Caches also live under `cache/<env>/`.

## Endpoint table

Keys are the names accepted by `-baseurl.<key>=<url>` (see [Overrides](#overrides)).

| Key | Prod | Gamedev / CI | Used for |
| --- | --- | --- | --- |
| `library_service` | https://distro-gateway-prod.ol.epicgames.com (0.112+; `library-service.live.use1a.on.epicgames.com` before, no `library-service*` host left in 0.137) | https://distro-gateway-private-gamedev.ol.epicgames.net (0.112+; confirmed in the 0.115 binary, which has no separate CI table: CI uses the gamedev hosts) | [Library Service](../EpicGames/LibraryService): items, collections, tags, playtime, state token |
| `artifact_delivery` | https://artifact-delivery-service-public-prod.ol.epicgames.com | https://artifact-delivery-public-service-gamedev.aeee.dev.use1a.on.epicgames.com | Signed chunk URLs, [Download URLs](../EpicGames/ArtifactDeliveryService/Delivery/DownloadUrls.md) (0.115+) |
| `k3s_service` | https://api.kws.ol.epicgames.com | https://epic-settings-gamedev-api.kws.ol.epicgames.com | Time zone report at sign-in, [Update User](../EpicGames/KWS/Settings/UpdateUser.md) (0.115+) |
| `catalog_service` | https://catalog-public-service-prod06.ol.epicgames.com | https://catalogv2-public-service-gamedev.ol.epicgames.net | [Catalog Service](../EpicGames/CatalogService) |
| `account_service` | https://account-public-service-prod03.ol.epicgames.com | https://account-public-service-common-gamedev.ol.epicgames.net | [Account Service](../EpicGames/AccountService): OAuth, account info |
| `website` | https://www.epicgames.com | https://epicgames-gamedev.ol.epicgames.net | `/id/login`, `/id/register`, `/id/exchange`, `/id/link`, `/store`, `/account/parental-controls` ([Sign In](Flows/SignIn.md)) |
| `launcher_service` | https://launcher-public-service-prod06.ol.epicgames.com | https://distro-gateway-private-gamedev.ol.epicgames.net (0.137: `for_environment` reuses the `library_service` gamedev string for this key; the old gamedev host `launcher-public-service-gamedev.aeee.dev.use1a.on.epicgames.com` is gone) | [Launcher Service](../EpicGames/LauncherService): `/launcher/api/public/assets/v2` |
| `store` | https://store.epicgames.com | https://store.epicgames-gamedev.ol.epicgames.net | `store-webview` content |
| `checkout` | https://launcher.store.epicgames.com/purchase | https://launcher.store.epicgames-gamedev.ol.epicgames.net/purchase | `checkout-overlay` ([Purchase](Flows/Purchase.md)) |
| `fab` | https://www.fab.com | https://www.fab-public.cceb.dev.use1a.on.epicgames.com | `fab-webview` content (`/plugins/egl`) |
| `fab_api` | https://www.fab.com | https://fab.cceb.dev.use1a.on.epicgames.com | [Fab](../EpicGames/Web/Fab) library + artifact manifests |
| `order_processor` | https://orderprocessor-public-service-ecomprod01.ol.epicgames.com | https://orderprocessor-public-service-gamedev.ol.epicgames.net | [Order Processor](../EpicGames/OrderProcessorService): quick purchase |
| `purchase_service` | https://purchase-service-prod-public.cdce.live.use1a.on.epicgames.com/purchase | https://purchase-service-gamedev.fdef.dev.use1a.on.epicgames.com/purchase | Added in 0.137: quick purchase through the purchase service (`eglv2_lib::api::purchase::purchase_service_quick_purchase`), used by the pre-authorized free claim; see [Purchase Service](../EpicGames/PurchaseService/README.md) |
| `entitlement` | https://entitlement-public-service-prod08.ol.epicgames.com | https://entitlement-public-service-gamedev.ol.epicgames.net | [Entitlement Service](../EpicGames/EntitlementService) |
| `eula_tracking` | https://eulatracking-public-service-prod06.ol.epicgames.com | https://eulatracking-public-service-gamedev.ol.epicgames.net | [EULA Tracking](../EpicGames/EulaTrackingService) |
| `epic_dev` | https://api.epicgames.dev | https://api-gamedev.ol.epicgames.net | [EOS auth](../EpicGames/EOSAuthService) `/auth/v1/oauth/token`, [telemetry](../EpicGames/DataRouterService/Telemetry/SendEvents.md) `/telemetry/data`, social overlay `/overlay-override/v1/launcher-eglv2.html` |
| `connect_ws` | wss://connect.epicgames.dev | wss://connect-gamedev.ol.epicgames.net | [Epic Connect](Social/Connect.md) websocket |
| `presence_service` | https://presence-public-service-prod.ol.epicgames.com | https://presence-public-service-gamedev.ol.epicgames.net | [Presence Service](../EpicGames/PresenceService) |
| `feedback_ingest` | https://77m13yhhad.execute-api.us-east-1.amazonaws.com/prod | https://qv4w0ux1dl.execute-api.us-east-1.amazonaws.com/ci | Feedback reports, [Request Slot](../EpicGames/FeedbackService/Reports/RequestSlot.md) `POST /api/v2/reports` (`submit_feedback`). Also overridable by `EGL_FEEDBACK_INGEST_HOST` and the `feedback-ingest-url` flag |
| `e3s_service` | https://e3s-prod.social.live.on.epicgames.com | https://e3s-gamedev.social.dev.on.epicgames.com | [Resolve Coordinates](../EpicGames/E3SService/Coordinates/Resolve.md) `/api/v1/coordinates`, [Join Session](../EpicGames/E3SService/Session/Join.md) `/api/v1/session/join` (game-invite weblinks, `src\api\e3s.rs`) |
| `data_storage` | https://datastorage-public-service-liveegs.live.use1a.on.epicgames.com | https://datastorage-public-service-gamedev.ol.epicgames.net | [Data Storage](../EpicGames/DataStorageService): cloud saves |
| `partner_integration` | https://partnerintegration-public-service-prod.ol.epicgames.com | https://partnerintegration-public-service-gamedev.ol.epicgames.net | [Partner Integration](../EpicGames/PartnerIntegrationService) (base path `/partnerintegration`) |
| `ecommerce_integration` | https://ecommerceintegration-public-service-ecomprod02.ol.epicgames.com | https://ecommerceintegration-public-service-gamedev.ol.epicgames.net | [Ecommerce Integration](../EpicGames/EcommerceIntegrationService) (base path `/ecommerceintegration`) |
| (fixed) | https://datarouter.ol.epicgames.com | same | [Data Router](../EpicGames/DataRouterService) `/datarouter/api/v1/public/data`. Not overridable, no gamedev variant |
| (no key) | https://gallery-service-prod.social.live.on.epicgames.com | https://gallery-service-gamedev.social.dev.on.epicgames.com | Added in 0.137: Clips gallery (`src/api/postparty_gallery.rs`), [Gallery Service](../EpicGames/GalleryService) |
| (no key) | https://global-postparty.game-social.epicgames.com | https://postparty-gamedev.gs.epicgames.com | Added in 0.137: Clips / postparty account (`src/api/postparty_account.rs`), [Postparty Service](../EpicGames/PostpartyService) |
| (no key) | https://postparty-cdn-prod.game-social.epicgames.com | https://postparty-cdn-gamedev.gs.epicgames.com | Added in 0.137: Clips media CDN |

The gallery and two postparty rows are picked per environment like the others, but no override key is looked up for them: `for_environment` (`src/config.rs:694-696`) selects them with the prod/gamedev switch only and makes no override lookup, so `-baseurl` cannot change them. The website path list in the same table gained `/id/api/logout` in 0.137 (browser sign-in after a sign-out, see [Sign In](Flows/SignIn.md#browser-sign-in)).

0.115: `fab` could not be overridden with `-baseurl` (missing from the override key list). 0.137 looks the `fab` key up like the others.

## Hosts outside the table

Hardcoded in the exe, same in every environment:

| Host | Used for |
| --- | --- |
| https://content-download-egs.distro.on.epicgames.com/Builds/EGLv2 | [Self Update](SelfUpdate.md): `stable-target.json` (0.137: overridable by `EGL_STABLE_TARGET_URL` when overrides are enabled and armed), `<version>/<platform>/buildinfo.json`, `patch-notes/<locale>.json`, partner client installers |
| https://content-download-egs-gamedev.aeee.dev.use1a.on.epicgames.com | Gamedev counterpart (CSP allow-list) |
| https://fortnite-app-service.eeef.live.use1a.on.epicgames.com | [Fortnite App Service](../EpicGames/FortniteAppService): `/api/v1/apps` |
| https://store-content.ak.epicgames.com | [Store Content](../EpicGames/StoreContentService): product pages + product mapping |
| https://store.epicgames.com/graphql | [Store GraphQL](../EpicGamesStore/GraphQL/GetMediaRef.md) (trailer media refs) |
| https://launcher-public-service-prod06.ol.epicgames.com/launcher/api/installer/download/linux-manifest.txt | Linux installer manifest. Live (18 December 2026): `303` to `https://epicgames-download1.akamaized.net/Builds/UnrealEngineLauncher/Installers/Linux/linux-manifest-Prod-20.3.3.txt`, a `key=value` file with `proton_version` (`GE-Proton10-34`), `proton_url`, `proton_sha512`, `script_url` (`.../installer/download/install_linux.sh`), `script_sha512`, `egl_installer_url` (`.../installer/download/EpicGamesLauncherInstaller.exe`), `egl_installer_sha512` |
| https://api.igdb.com/v4/games, https://id.twitch.tv/oauth2/token | [IGDB](../ThirdParty/IGDB) metadata for external (Steam / Xbox) games |
| https://quixel-megascans-static.s3.us-west-2.amazonaws.com/fab/manifest/prod/plugins_v1.json | Fab DCC plugin manifest |
| https://o10593.ingest.us.sentry.io | [Sentry](../ThirdParty/Sentry) |
| https://api.mixpanel.com | Mixpanel `/track?ip=0` (`telemetry::sinks::mixpanel`). Removed in 0.137: no sink, no CSP entry |
| https://distro-gateway-prod.ol.epicgames.com/deck/v1/features (gamedev `distro-gateway-private-gamedev.ol.epicgames.net`, ci `distro-gateway-private-ci.ol.epicgames.net`) | Feature flag relay used since 0.115, [Deck](../EpicGames/DeckService/Features/Evaluate.md) |
| https://clientsdk.launchdarkly.com, https://clientstream.launchdarkly.com, https://mobile.launchdarkly.com, https://events.launchdarkly.com | [LaunchDarkly](../ThirdParty/LaunchDarkly) mobile SDK, used up to 0.95 (feature flags, see [Architecture](Architecture.md#feature-flags)); 0.115 keeps the hosts only in the CSP. Mobile key per environment (0.95): prod `mob-756bbe9a...`, gamedev `mob-a3ca5f1c...`, ci `mob-a2836a0b...`. 0.137: `mobile.launchdarkly.com` is gone, the other three are only in the shell CSP, no mobile key |
| https://epicgamesinc.cloudflareaccess.com | Staff only: "EGS Zero Trust" store sign-in (`eglv2_lib::commands::egs_zero_trust`) |
| https://github.com/GloriousEggroll/proton-ge-custom/releases/download/GE-Proton11-14/GE-Proton11-14-x86_64.tar.gz | Linux: built-in Proton pin of 0.137 (`install_proton_runtime`; 0.115 pinned `GE-Proton10-34/GE-Proton10-34.tar.gz`). A `linux-manifest.txt` pin older than the built-in one is not used (inferred from `Compat.ProtonCdnPinUsed`, `Compat.ProtonCdnPinOlder`, `Compat.ProtonBuiltinPinUsed`); `EGL_PROTON_PIN` overrides (`Compat.ProtonPinOverridden`). See [Linux](Linux.md#proton) |
| https://media-cdn.epicgames.com | CSP `connect-src` only (store media) |

The social overlay web app has its own host list, see [Social Overview](Social/Overview.md).

## HTTP client

| Client | User-Agent |
| --- | --- |
| Rust API client (`eglv2_lib::api::client`, also FN deployment, launcher services) | `EpicGamesLauncherV2/0.95.1+ge288862 (windows)` |
| Store GraphQL / store content | `EpicGamesLauncher/2 (+https://store.epicgames.com)` |
| `social` webview | `EpicGamesLauncher/0.95.1+ge288862 (windows)` |
| Other webviews (`store-webview`, `fab-webview`, `checkout-overlay`, ...) | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/<N>.0.0.0 Safari/537.36 Edg/<N>.0.0.0 EpicGamesLauncher/0.95.1+ge288862` where `<N>` is the WebView2 major version (fallback `130` when unknown or below 67) |
| Data Router sink | `<AppID>/<AppVersion> Windows/10.0.<build>` (e.g. `LauncherV2/0.95.1+ge288862 Windows/10.0.<build>`, `Windows/unknown` when the OS version cannot be read). The Linux OS token was not resolved |
| Linux webviews (0.137, WebKitGTK) | `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Safari/605.1.15 ` followed by the launcher token (the trailing `EpicGamesLauncher/<version>` is inferred from the trailing space and the Windows format) |

The `EpicGamesLauncher/<ver>` token is how Store / Fab pages detect "launcher mode". The Rust client prefix `EpicGamesLauncherV2/` is still in 0.137; the OS suffix on Linux is assembled at runtime (not resolved). The store bridge advertises `clientversion` `19.0.0` to the store (`bridge_get_client_version`), not the real version.

Common headers sent by the API client:

| Header | Value |
| --- | --- |
| `Authorization` | `Bearer <EG1 access token>` (see [Token Storage](Auth/TokenStorage.md)) |
| `DPoP` | DPoP proof when enabled, see [DPoP](Auth/DPoP.md) |
| `X-Epic-Correlation-ID` | Per-request correlation id (logged as `correlation_id`) |
| `Accept-Language` | UI locale (store content, Fab library) |

Retry policy (`src\api\client.rs`): 5xx retried with backoff except on non-idempotent requests, 401 triggers one token refresh then retry, 429 honours `retry-after`, transport errors retried while attempts remain.

## Overrides

| Mechanism | Effect |
| --- | --- |
| `-debugtools` / `-debugtoolsaccess` | Arms the overrides below and webview devtools |
| `-baseurl.<key>=<url>` | Replaces one table entry. Needs `-debugtools`. URL must be https/wss (http/ws only to loopback), no credentials, query or fragment |
| `-social-overlay-url=<url>` | Replaces the overlay page. Needs `-debugtools`; must be an absolute https URL on `*.epicgames.dev` / `*.ol.epicgames.net` or loopback. Same rule for the `socialOverlayUrl` setting |
| `-overrideepicapp=`, `-overrideepicenv=` | Passed through to games (`OverrideEpicApp` / `OverrideEpicEnv`), alphanumeric, `-`, `_` only |
| `EGL_MOCK_SERVICES_URL`, `-mock-services` | Mock backend, only in builds compiled with the feature |

Environment variables read by the exe: `EGL_SENTRY_DSN`, `EGL_EOS_CLIENT_ID`, `EGL_EOS_CLIENT_SECRET`, `EGL_EOS_ENCRYPTION_KEY`, `EGL_EOS_PRODUCT_ID`, `EGL_EOS_SANDBOX_ID`, `EGL_EOS_DEPLOYMENT_ID`, `EGL_EOS_BACKEND_ENVIRONMENT`, `EGL_IGDB_CLIENT_ID`, `EGL_IGDB_CLIENT_SECRET`, `EGL_SISU_CLIENT_ID`, `EGL_SISU_CLIENT_SECRET`, `EGL_SISU_SCOPES`, `EGL_SISU_REDIRECT_HOST`, `EGL_SISU_REDIRECT_PORT`, `EGL_SISU_REDIRECT_PATH`, `EGL_SISU_BROWSER_SINK`, `EGL_LD_OVERRIDES`, `EGL_DEBUG_TOOLS`, `EGL_SIMULATE_CABINED`, `EGL_MOCK_SERVICES_URL`, `EGL_DESTRUCTIVE_UPDATES`, `EGL_UPDATE_STREAM_THRESHOLD`, `EGL_PROTON_PIN`, `EGL_FEEDBACK_INGEST_HOST`, `EGL_DISABLE_DPOP`, `EGL_DISABLE_DPOP_NONCE`, `EGL_DISABLE_LD`, `EGL_DISABLE_SENTRY`, `EGL_DISABLE_SELF_UPDATE`, `EGL_DISABLE_SOCIAL_PANEL`, `EGL_SOCIAL_OVERLAY_URL`, `EGL_DISABLE_TELEMETRY`, `EGL_DISABLE_PLAYTIME_REPORTING`, `EGL_DISABLE_STORE_PREWARM`, `EGL_ENABLE_TRACKING_PREVENTION`, `EGL_IMAGE_FETCH_CONNECTIONS`, `EGL_IMAGE_CDN_RESIZE`, `EGL_STORAGE_PROBE_PATHS`, `EGL_TEST_HARNESS_PORT`, `EGL_WEBVIEW2_REMOTE_DEBUGGING_PORT`, `EGL_FORCE_NAV_PROBE`, `EGL_OVERLAY_ADAPTER`, `EGL_OVERLAY_SWAP`, `EGL_GDK_BACKEND`, `EGL_STARTUP_BENCH_OUT`, `EGL_STARTUP_BENCH_UNTIL`, `EGL_STARTUP_BENCH_TIMEOUT_MS`, `EGL_INSTALL_API_INSECURE`, `EGL_V1_DISPOSAL`, `EGL_V1_UNINSTALL_FOR_REAL`, `EGL_URL_PROTOCOL_RECLAIM`, `EGLV2_FORCE_KEYRING`, `EGLV2_LOCALE`, `RUST_LOG`. Added in 0.137: `EGL_STABLE_TARGET_URL` (replaces the stable target URL; refused unless overrides are enabled and armed), `EGL_EXPERIMENT_BUCKET` (force A/B buckets, see [Architecture](Architecture.md#experiments)), `EGL_DOWNLOAD_TRANSPORT`, `EGL_DOWNLOAD_CONNECTIONS`, `EGL_DOWNLOAD_INFLIGHT`, `EGL_DOWNLOAD_PERMIT_RELEASE`, `EGL_UPDATE_REUSE_HASH`, `EGL_GIANT_SLOTS`, `EGL_TEMP_GATE_NO_SKIP` (local counterparts of the download experiment flags, inferred from the names), `EGLV2_LINUX_WEBKIT_SKIA_COMPOSITION` (sets `WEBKIT_USE_SKIA_FOR_COMPOSITION`). Added in 0.115: `EGL_ISOLATED_CREDENTIALS` (see [Token Storage](Auth/TokenStorage.md#isolated-credentials)), `EGL_HDD_PROFILE`, `EGL_HDD_GATHER`, `EGL_HDD_DRAINS`, `EGL_HDD_POST`, `EGL_HDD_CHECKPOINT` (install disk profile tuning, next to the `install-disk-profile-enabled` flag), `EGL_TEST_BOOT_ID`, `EGL_LINUX_GL` / `EGLV2_LINUX_GL` (Linux rendering). Several of the `EGL_EOS_*` / `EGL_IGDB_*` / `EGL_SISU_*` names look like build-time inputs (inferred from their grouping with `EGL_SENTRY_DSN`).

Command-line flags (parsed in `eglv2_lib::command_line`): `-debugtools`, `-debuglogging`, `-epicenv=`, `-applabel=`, `-baseurl.<key>=`, `-social-overlay-url=`, `-overrideepicapp=`, `-overrideepicenv=`, `-disable-dpop`, `-disable-dpop-nonce`, `-dpop-iat-offset-seconds=`, `-dpop-suppress-nonce-harvest`, `-dpop-seed-bad-nonce`, `-disable-ld`, `-ld-overrides`, `-disable-telemetry`, `-disable-social-panel`, `-disable-self-update`, `-self-update-dev`, `-patch-to-version=`, `-patch-lazy`, `-simulate-cabined`, `-sentry-test=<panic|js-error|unhandled-rejection|ipc-error>`, `-isolated-credentials`, `-simulate-public-build`, `-qa`, `-eosverbose`, `-installer-session-id=<uuid v4>`, `-mock-services`. Both `-x` and `--x` spellings are accepted. New in 0.137: `-experiment-bucket <experiment>:<bucket>` (needs `-debugtools`; `A/B experiment buckets forced for this run`), `-browser-exit-relaunch`. New in 0.115: `-isolated-credentials` (separate credential and DPoP key files, see [Token Storage](Auth/TokenStorage.md#isolated-credentials)); `-simulate-public-build` (follow release-build rules for this run, so staff tools and the override file need developer eligibility; only takes access away, not persisted); `-qa` (QA profile: turns on `-disable-self-update`, `-ld-overrides` and `-disable-telemetry`).

## What changed from the UE-based launcher

| Area | v1 (UE launcher) | v2 |
| --- | --- | --- |
| Library | `/library/api/public/items` | `/library/api/public/v2/items`, collections, tags and `stateToken` on `distro-gateway-prod.ol.epicgames.com` (0.112+; `library-service.live.use1a.on.epicgames.com` before), see [Library](Flows/Library.md) |
| Catalog gamedev | `catalog-public-service-gamedev` | `catalogv2-public-service-gamedev.ol.epicgames.net` |
| New `*.on.epicgames.com` hosts | - | `datastorage-public-service-liveegs.live.use1a`, `fortnite-app-service.eeef.live.use1a`, `e3s-prod.social.live`, `content-download-egs.distro`, `selective-download-egs.distro`, `library-service-gamedev.aeee.dev.use1a`, `launcher-public-service-gamedev.aeee.dev.use1a`, `www.fab-public.cceb.dev.use1a` |
| EOS | Launcher was not an EOS client | Full EOS SDK client (`api.epicgames.dev` token, `wss://connect.epicgames.dev`, EOS overlay for social) |
| Self update | BuildPatch from launcher assets | Tauri updater: `buildinfo.json` + signed NSIS setup (Windows) or AppImage / deb (Linux) on `content-download-egs.distro.on.epicgames.com/Builds/EGLv2`, gated by flags from the Deck relay |
| Telemetry | Data Router | Data Router (`AppID=LauncherV2`), EOS telemetry (`api.epicgames.dev/telemetry/data`), Sentry. Mixpanel up to 0.115 |
| Feedback | - | AWS API Gateway [`/api/v2/reports`](../EpicGames/FeedbackService/Reports/RequestSlot.md) |
