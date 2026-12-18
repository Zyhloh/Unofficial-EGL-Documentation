# Token Storage

`eglv2_lib::auth::credential_store` (`src\auth\credential_store.rs`), plus `auth::token_crypto`, `auth::keyring_gate` and `credential_store::retained` in 0.137. Everything is keyed by environment (`prod`, `gamedev`, `ci`). Windows facts below are from 0.115; Linux differences (0.137) are in [Linux](#linux).

Data dir: `%LOCALAPPDATA%\com.epicgames.eglv2` (a `run:roaming_migration` step moves older files from `%APPDATA%\com.epicgames.eglv2`); Linux `~/.local/share/com.epicgames.eglv2`.

## Refresh token: OS keyring

| | |
|---|---|
| Backend | `keyring` crate, Windows Credential Manager (generic credential) |
| Service | `com.epicgames.eglv2.<env>` (format `{}.{}`), e.g. `com.epicgames.eglv2.prod` |
| User | `credentials` |
| Payload | JSON `KeyringPayload`: `refresh_token`, plus optional `access_token`, `via_system_browser`, `written_at_ms`, `issued_at_ms` (5 fields in 0.115; 0.95 had 3) |

Malformed JSON is treated as no entry (`Auth.Credentials.KeyringPayloadCorrupt`). Sign-out deletes the entry; a delete failure is ignored.

A refresh token whose JWT carries `pfsid` (sandbox-scoped, issued by an old EOS login path) is refused on write and deleted on restore (`Auth.Credentials.SandboxTokenRefused`, issue #1623).

## auth.json

Path: `%LOCALAPPDATA%\com.epicgames.eglv2\auth\auth.json`. Map from environment name to `AuthEntry`:

| Field | Notes |
|---|---|
| `refresh_token` | Only on the plaintext fallback (no usable keyring) or a legacy file awaiting migration. 0.137 seals it into `encrypted_tokens` instead and drops the plaintext copy (`Auth.Credentials.LegacyTokenEncrypted`, `Auth.RetainedAccounts.LegacyTokensDropped`) |
| `access_token` | Legacy field |
| `account_info` | `CachedAccountInfo` |
| `via_system_browser` | true for sessions from the browser (SISU) flow |
| `encrypted_tokens` | 0.137: the session sealed with the token key when the OS keyring cannot be used (`EncryptedTokens`, see [Linux](#linux)) |
| `force_login` | 0.137: login requirement set by sign-out, the next sign-in asks for the account's credentials (`Auth.SignOut.LoginRequirementSet`, `The next sign-in asks for the account's credentials`) |
| `signed_out_account` | 0.137: the account that signed out, kept until the next browser sign-in has logged it out of the website (`could not drop the signed-out account after its browser logout`, see [Sign In](../Flows/SignIn.md#browser-sign-in)) |

`CachedAccountInfo` (8 fields in 0.115): `email`, `display_name`, `cached_at_ms`, `via_system_browser`, `country`, `cabined_mode`, `under_18`, `minor_status_read`. The last two are new for [Quiet Hours](QuietHours.md).

On start a refresh token found in `auth.json` is copied to the keyring and cleared from the file (`Auth.Credentials.LegacyTokenMigrated`). `EGLV2_FORCE_KEYRING` forces the keyring path. Writes are atomic (temp file + rename). 0.137: when the keyring is unusable the plaintext copy is sealed instead (`Auth.Credentials.LegacyTokenEncrypted`, `Auth.Credentials.EncryptedFallback`, `Sealed access_token cache into the auth.json fallback`); a keyring that refused access once is not asked again in that run (`keyring_gate`, `Keyring read skipped: access was refused earlier this run`, `Auth.Credentials.KeyringLocked`).

## Access token cache: DPAPI (Windows)

`eglv2_lib::auth::credential_store::access_token_dpapi`. File name `access-token-<env>.dpapi` (format `access-token-{}.dpapi`), next to `auth.json` (directory inferred). Content is `CachedAccessToken` JSON encrypted with `CryptProtectData` (`dwFlags = 0`, i.e. current user; `pOptionalEntropy = NULL`).

`CachedAccessToken` (5 fields): `access_token`, `account_id`, `expires_at_ms`, `refresh_expires_at_ms`, `expires_in`.

Used by session restore as "Lever 2": if the cached token is still valid the launcher skips the token request and the account lookup (`Using cached account_info (skipping account API call)`). Deleted on sign-out (`Auth.Credentials.DpapiDeleted`). Windows only; the Linux build has no DPAPI code.

Windows 0.137 seals sessions with scheme `dpapi` and falls back to the machine-bound local key when DPAPI fails (`DPAPI did not seal the session; using the local key instead`, key name `com.epicgames.eglv2/token-key/v1/local-key`). An [isolated](#isolated-credentials) run uses `.isolated.dpapi` file names for the access token cache and kept accounts.

## Retained accounts

Added in 0.115 for `auth_change_account` (`src\auth\credential_store\retained.rs`, events `Auth.RetainedAccounts.*`). Instead of deleting the outgoing account's tokens, the launcher keeps them (`Auth.ChangeAccountRetained`; `Auth.ChangeAccountTokensNotKept` when there is nothing to keep):

| File | Content |
|---|---|
| `auth\retained-accounts-<env>.json` | Index of kept accounts |
| `auth\retained-<env>-<accountId>.dpapi` | That account's tokens, DPAPI protected |

When a kept account signs in again its entry is removed. No IPC command or frontend code lists or restores kept accounts in 0.115, so there is no switch-back UI yet. 0.137 index entries are `SecretIndexEntry { retained_at_ms, secret }`; on Linux the kept tokens are sealed with the token key (`sealed the outgoing account's tokens scheme=local-key`, `Auth.RetainedAccounts.TokensSealed`) and the index file is `auth/retained-accounts.json`. Sign-out purges kept accounts (`Auth.SignOut.KeptAccountsPurged`, `Forgot the kept accounts`). Neither sign-out nor account change calls a revoke endpoint; the binary references no `/oauth/sessions/kill`.

## Linux

0.137, Linux build. Names only; the files were not read.

| | |
|---|---|
| Refresh token | Secret Service through the `keyring` crate with `zbus-secret-service-keyring-store` (gnome-keyring, KWallet). Same service / user as Windows (`com.epicgames.eglv2.<env>`, `credentials`) and the same `KeyringPayload` |
| Access token cache | Written to the keyring as well (live: `Wrote access_token cache to keychain category=Auth.Credentials.AccessTokenCached`); no `.dpapi` file |
| No Secret Service | Session sealed into `auth.json` (`encrypted_tokens`); the launcher asks the user to `install or unlock a Secret Service provider (e.g. gnome-keyring or KWallet) so the session moves into the OS keyring` |
| DPoP key | Keyring entry `com.epicgames.eglv2.dpopv1`, base64 PKCS#8 ECDSA P-256 key (ring); see [DPoP](DPoP.md) |
| Token key | `token-key.bin` in the `auth` folder next to `auth.json` (`credential_store::write_sealed` passes `<root>/auth`, the folder `auth_file_path` also uses, and `token_crypto::local_key` joins `token-key.bin` onto it; 34 bytes on the test machine), created once (`Created the token key scheme=local-key`, `Auth.TokenCrypto.KeyCreated`). Bound to the machine id (`/etc/machine-id`, `/var/lib/dbus/machine-id`; `the token key is bound to a machine id this machine does not have`, `Auth.TokenCrypto.KeyNotMachineBound`, `Auth.TokenCrypto.KeyReplaced`). The string `com.epicgames.eglv2/token-key/v1/local-key` sits next to it (inferred to be the key derivation context). Blobs carry a nonce (`data is shorter than a nonce`); the cipher is inferred to be AES (crate `aes 0.9.4` is linked), mode not resolved |
| Sealed blob | `EncryptedTokens` JSON: `v`, `scheme` (`local-key` on Linux, `dpapi` on Windows: `a DPAPI blob opens only on Windows`), `data`. No other fields: the deserializer's field visitor only matches these three names |

Keyring access goes through `eglv2_lib::auth::keyring_gate` (`EGLV2_FORCE_KEYRING` forces the keyring path on both platforms); entries are `com.epicgames.eglv2.<env>` (session) and `com.epicgames.eglv2.dpopv1` (DPoP key). Launcher data removal (Settings, 0.117+) lists the stored session and the DPoP key as separate items of its `credential` group (`sessionToken`, `proofOfPossessionKey`) and deletes both.

Files in `~/.local/share/com.epicgames.eglv2/auth` on the test machine: `auth.json`, `retained-accounts.json`, `token-key.bin` (folder mode `0700`, files `0600`).

The Linux build also derives a playtime machine id (`auth::linux_playtime_id`, `machine-id.txt`) and a Linux login id (`auth::login_id::derive_linux_login_id`).

## Isolated credentials

Added in 0.115: `-isolated-credentials` or `EGL_ISOLATED_CREDENTIALS` (any value except `0`, `no`, `off`). For that run the OS keyring and the CNG DPoP key are neither read, written nor cleared. Instead, under the data root:

| File | Content |
|---|---|
| `auth\auth.isolated.json` | The only credential store; the normal `auth.json` is never opened |
| `auth\dpop-key.isolated.pkcs8` | The only DPoP key: an ES256 key as a PKCS#8 document, minted on first use and stored owner-only (`Auth.DpopIsolatedKeyLoaded`) |

0.137: an isolated run opens no sealed session (ADR-0086), and launcher data removal skips the OS stores (`Credential purge skipped: the isolated-credentials switch opens no OS store`).

This lets a second session sign in with another account without touching the user's normal profile. If the write fails the key is regenerated on the next launch.

## In memory

`TokenResponse` (9 fields, see [OAuth/Token](../../EpicGames/AccountService/OAuth/Token.md)) lives in managed Tauri state. Exposed to:

- the shell UI: never the token, only `AuthState` (see [IPC](IPC.md))
- the Store / Fab / social webviews: `bridge_get_access_token`, `bridge_get_signed_in_user` (`EpicUser.accesstoken`)
- the EOS SDK: `EOS_Auth_SetAccessTokenOverride` (see [EOS](EOS.md))
- games: never directly, an exchange code instead (see [Game Launch](../Flows/GameLaunch.md))
