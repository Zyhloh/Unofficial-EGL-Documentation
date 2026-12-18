# EOS Login

The launcher runs the EOS SDK on a dedicated `eos-worker` thread for the social overlay, party and voice, and signs the SDK in with the same Epic account after every launcher sign-in.

| Build | SDK |
| --- | --- |
| 0.115 Windows | `EOSSDK-Win64-Shipping.dll`, `1.19.4230.0-57929184@LauncherV2` |
| 0.137 Linux | `libEOSSDK-Linux-Shipping.so`, `1.20.4430.0-61418765@LauncherV2` (Rust bindings `crates/eossdk/1.20.4430.0-61418765`) |

Modules (0.137): `eglv2_lib::eos::lifecycle` (`start_init`, `spawn_listener`, `drain_listener`, `shutdown`, `sync_locale`), `eos::manager` (`EosManager`, `eos_thread_main`), `eos::worker` (`run_loop`, `dispatch`; every SDK call is an op sent to the worker, `EosClient.OpDispatched` / `EosClient.OpTimedOut`), `eos::auth_listener` (login, token push, sign-out teardown), `eos::config`, `eos::credentials`, `eos::party_leave_analytics`. The SDK's own route list is unchanged between the two SDK versions, see [EOS Auth Service](../../EpicGames/EOSAuthService/README.md).

## Platform

`EOS_Platform_Create` with the values in [Clients](Clients.md#eos-platform-config) (`Creating EOS platform step=3/4 product_id= sandbox_id= deployment_id= flags= rtc_enabled=`). `-disable-social-panel` adds `EOS_PF_DISABLE_OVERLAY`.

## Login sequence

1. Launcher session is installed (`AuthEvent::LoggedIn`, handled by `auth_listener::handle_logged_in`). An empty access token aborts (`cannot run EOS_Auth_Login`).
2. DPoP: `EOS_Auth_ConfigureDpop` once per session, `algorithm=ES256`, sign callback backed by the launcher key ([DPoP](DPoP.md)).
3. Mint an exchange code with the launcher's EG1 token (`auth_listener::mint_eos_exchange_code`): `GET /account/api/oauth/exchange?consumingClientId=34a02cf8f4414e29b15921876da36f9a` ([OAuth/Exchange](../../EpicGames/AccountService/OAuth/Exchange.md)). Log: `Minting SISU exchange code for EOS_Auth_Login account_id=... credential=exchange_code consuming_client_id=...`.
4. `EOS_Auth_Login` with `EOS_LCT_ExchangeCode` (`auth_listener::eos_login_via_exchange_code`), the code as `Token`, plus scope flags (`EosManager::auth_login dispatching ... credential=exchange_code exchange_code_len= scopes=`). The SDK redeems it itself, see [EOS Epic Token](../../EpicGames/EOSAuthService/OAuth/EpicToken.md).
5. A `Continuance` result is treated as an error (`UnexpectedContinuance`).
6. Session starters run after login: `sdk_token`, `analytics_bearer`, `connectivity`, `voice_party`, `overlay_registration`, `idle_detector`, `party_leave_analytics` (`src\auth\session_lifetime.rs`).

Network failures are retried with backoff (`EosClient.Login.RetryScheduled`, `EosClient.Login.Recovered`); opening the social panel can nudge a retry, rate limited (`Panel-open nudge deferred to the rate limit: the last EOS login attempt was too recent`). A new sign-in or a sign-out cancels a pending retry. If the SDK reports `NotLoggedIn` on its own, the listener logs back in (`relogin_after_status_change`).

## Token override

The SDK can ask for a fresher token: `EOS_Auth_AddNotifyAccessTokenOverrideRequested`. The launcher answers with `EOS_Auth_SetAccessTokenOverride` using its current EG1 access token (`Re-pushing EG1 access token to SDK (override-requested)`, `EOS access-token override requested; pinging refresh signal`, `EosClient.TokenPush.*`; 0.137 adds `TokenPush.SdkLoggedOut` and `TokenPush.LoginStatusUnknown`). Both functions are not part of the public EOS SDK headers.

## Sign-out

`EOS_Auth_Logout`, `EOS_Auth_UnconfigureDpop`, notifications cleared (`ClearAuthNotifications`). Stage `overlay_and_sdk` of the sign-out drain (`auth_listener::run_signout_teardown`, `EosClient.SignOut.TeardownStarted`). On exit `ensure_eos_shut_down_before_exit` stops the worker (`EosClient.Worker.Stopping`, `EosClient.Worker.DrainComplete`).

## Not used

No `EOS_Connect_*` import. The Connect token endpoints in [EOSAuthService](../../EpicGames/EOSAuthService/README.md) are SDK-internal. Epic Connect (the `wss://connect.epicgames.dev` socket) is a separate client started at sign-in (`Epic Connect shared client connect() requested (eager, at sign-in)`), see [Connect](../Social/Connect.md).
