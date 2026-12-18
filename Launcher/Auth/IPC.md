# Auth IPC

Tauri commands and events of `eglv2_lib::commands::auth` (`src\commands\auth.rs`) and the bridge commands that hand auth data to webviews. Wrappers live in the frontend's `bindings-*.js`.

## Commands

| Command | Args | Returns | Notes |
|---|---|---|---|
| `auth_get_state` | - | `AuthState` | Polled on startup |
| `auth_has_cached_session` | - | `bool` | A refresh token exists for the current environment |
| `auth_sign_in_browser` | `pageStrings: BrowserPageStrings`, `createAccount: bool`, `signInLink: Channel` | `AuthState` | Browser PKCE flow, see [Sign In](../Flows/SignIn.md). `A browser sign-in is already in progress` if repeated. `signInLink` (0.137) is a `Channel<string>`: the backend sends the full authorize URL once, just before it opens the system browser (the same URL it opens, after the optional `/id/api/logout` wrap, not redacted). The waiting screen keeps it for its Copy link button. A failed send is only logged (`sign-in link not delivered`) |
| `auth_cancel_browser_sign_in` | `source: BrowserSignInCancelSource` | - | Aborts the loopback wait (`Browser sign-in was cancelled`). `source`: `timeout`, `navigated_away`, `unmounted`, ... |
| `auth_force_refresh` | - | - | `auth_force_refresh: dev-triggered token refresh` |
| `auth_sign_out` | - | - | Full sign-out drain |
| `auth_change_account` | - | - | Added in 0.115 ("Switch account", patch notes 0.109): signs the current account out locally so another can sign in (`Auth.ChangeAccount*`). It waits for any token refresh (`Auth.ChangeAccountRefreshBusy`), sends no revoke, and keeps the outgoing account's tokens ([Token Storage](TokenStorage.md#retained-accounts)) |
| `auth_recheck_cabined_mode` | - | - | See [Cabined Mode](CabinedMode.md) |
| `auth_open_parental_consent` | - | - | See [Cabined Mode](CabinedMode.md#parental-consent) |
| `cabined_gate_acknowledge` | `appId` | - | Unblocks a cabined launch |
| `prefetch_exchange_code` | - | - | Warm the launch exchange code, see [Game Launch](../Flows/GameLaunch.md) |
| `open_account_link` | `link` | - | See [Account Links](AccountLinks.md) |
| `open_partner_account_link` | `provider`, `pageStrings` | - | [Id/Link](../../EpicGames/Web/Id/Link.md) |
| `bridge_get_access_token` | - | `string` | EG1 access token for Store / Fab webviews (`ue.launcher.getaccesstoken()`) |
| `bridge_get_signed_in_user` | - | `EpicUser \| null` | `ue.common.getsignedinuser()` in the Store webview |
| `bridge_get_social_user` | - | `SocialUser \| null` | Added in 0.137. `ue.common.getsignedinuser()` in the social overlay (`commands::launcher_bridge`). Returns only `userid`, `displayname` and `accesstoken`, the fields the overlay reads; the `social-bridge` capability does not grant `bridge_get_signed_in_user` (email, country, link types) |

`BrowserPageStrings` (loopback result page): `lang`, `successHeading`, `successBody`, `errorHeading`, `errorBody`. The login screen fills them from `login.successTitle`, `login.successBody`, `login.errorTitle`, `login.errorBody`.

## AuthState

```json
{
  "authenticationStatus": "authenticated",
  "accountId": "94b1569506b04f9f8557af611e8c5e47",
  "displayName": "Player",
  "email": "player@example.com",
  "errorCode": null,
  "cabinedMode": false,
  "quietHoursApply": false,
  "restoreRetrying": false
}
```

`quietHoursApply` (0.115) says whether [Quiet Hours](QuietHours.md) apply to the account; it is `true` when signed out. `restoreRetrying` (0.115) is set while a session restore is retrying; the startup poll keeps waiting for it instead of showing the sign-in screen.

| `authenticationStatus` | Meaning (doc comments in the binary) |
|---|---|
| `restoring` | Session restore is in progress; no result yet |
| `unauthenticated` | No valid session (restore found no credentials, or user signed out) |
| `authenticated` | Valid authenticated session |

`cabinedMode` is `true` on signed-out transitions (fail-closed).

## EpicUser (bridge)

Fields: `accesstoken`, `cabinedmode`, `country`, `displayname`, `email`, `externalauthtypes`, `lastname`, `name`, `offlinemode`, `region`, `userid`. `null` when signed out.

## Events

| Event | Payload |
|---|---|
| `auth-state-changed-event` | `AuthStateChangedPayload` (`authenticationStatus`, `accountId`, verified email for LaunchDarkly `identify()`, `cabinedMode`) |
| `cabined-mode-changed-event` | `{ cabinedMode }` |
| `cabined-launch-blocked-event` | `{ appId, ... }` |
| `access-denied-event` | `AccessDeniedPayload` (internal beta gate; removed in 0.115) |
| `store-auth-injected-event` | Store webview received the bearer |
| `partner-account-link-completed-event` | `{ provider }` |
| `late-browser-sign-in-event` | Added in 0.137. A browser sign-in finished after the login screen stopped waiting for it (inferred from the name; the frontend listens next to `auth-state-changed-event`) |

## Sign-in failure reasons

Telemetry / error codes used by the browser flow: `network_transient`, `too_many_sessions`, `expired_token`, `unknown`, `loopback_port_unavailable`, `loopback_bind_denied`, `loopback_bind_failed`, `sign_in_already_in_progress`, `rate_limited`, `server_error`, `access_restricted`.

Session end causes: `user_cancelled`, `credential_rejected`, `refresh_transient`, `session_cap_reached`, `session_expired`, `unauthorized_after_refresh`, `unauthorized_without_refresh`, `forbidden`, `dpop`, `other`.
