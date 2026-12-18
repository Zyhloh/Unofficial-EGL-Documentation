# DPoP

eglv2 binds its tokens to a device key with OAuth DPoP (RFC 9449). Modules: `eglv2_lib::auth::dpop_nonce`, `dpop_nonce_gate`, `dpop_slot`, `dpop_test_hooks`, `isolated_dpop_key`; token code in `eglv2_lib::auth::token_exchange` (`attach_dpop_proof`, `sign_dpop_proof_guarded`, `harvest_dpop_nonce`); signer crate `crates/dpop`. Checked on 0.115 (Windows) and 0.137 (Linux); proof format, nonce handling and switches are unchanged.

## Key and proof

| | |
|---|---|
| Algorithm | `ES256` |
| Header | `DPoP: <proof JWT>` on token requests to [OAuth/Token](../../EpicGames/AccountService/OAuth/Token.md) |
| Thumbprint | `jkt`, logged on attach (`Attaching DPoP proof to token request jkt=`) |
| Clock | `iat` taken from a trusted clock (`src\auth\trusted_clock.rs`) anchored on server `Date` headers, with outlier screening |

If the signer cannot produce a proof the request goes out without the header (`DPoP enabled but proof unavailable; sending request without DPoP header`).

The key is ECDSA P-256. Windows: a persisted CNG container (`crates\dpop\src\cng.rs`). Linux (0.137): a `ring` `EcdsaKeyPair` (`ECDSA_P256_SHA256_FIXED_SIGNING`) whose PKCS#8 blob is stored base64 in the Secret Service under `com.epicgames.eglv2.dpopv1` (`DPoP ring: generated and persisted fresh PKCS#8 blob`); a stored blob that does not parse is not regenerated automatically (`DPoP ring: from_pkcs8 rejected stored blob (corruption or format drift ... NOT auto-regenerating)`). Signer kinds logged at start: `linux`, `secret_service`, `isolated_store`. With `-isolated-credentials` both platforms use `auth/dpop-key.isolated.pkcs8` ([Token Storage](TokenStorage.md#isolated-credentials)). The proof is built by `crates/dpop/src/jwt.rs`. Session restore waits for the signer before its token request (`session_restore::wait_for_dpop_signer`; sign-in: `Auth.Sisu.DpopKeyWaitTimedOut`).

JWT header:

```json
{"typ":"dpop+jwt","alg":"ES256","jwk":{"kty":"EC","crv":"P-256","x":"<base64url>","y":"<base64url>"}}
```

Claims, in this order:

| Claim | Value |
|---|---|
| `htm` | HTTP method |
| `htu` | Request URL without query or fragment (`htu canonicalization rejected the URL` on failure) |
| `jti` | Random, base64url (OS RNG, thread-local PRNG fallback) |
| `iat` | Integer seconds, corrected by the trusted clock and `-dpop-iat-offset-seconds` |
| `ens` | `true`, only when an option flag is set (logged as `ens=` on attach). Turned off together with nonce handling by LaunchDarkly `dpop-nonce-enabled` (ADR-0066); its meaning is not stated |
| `nonce` | Only after a nonce was harvested |

There is no `ath` claim: proofs go only on token requests, never on resource requests. Covered requests: `POST /account/api/oauth/token` (EG1) and `POST /auth/v1/oauth/token` (EAS), for `authorization_code`, `exchange_code` and `refresh_token`. Live sizes: 535 bytes without a nonce, 624 with one.

## Nonce

The account service may answer `use_dpop_nonce` with a `DPoP-Nonce` response header. Log events: `Auth.Dpop.ProofAttached`, `ProofUnavailable`, `ProofRejected` / `ProofRejectedFirst`, `NonceChallenged`, `NonceCached`, `NonceSeeded`, `NonceEvicted`, `NonceCacheEvicted`, `NonceImplausible`, `NonceHeaderInvalid` (a `DPoP-Nonce` header that is not a usable value, inferred from the name), `NonceNotConverged`, `NonceHarvestSuppressed`, `NonceGateResolved` / `NonceGateChanged` / `NonceGateRemoteChanged`. The launcher stores the nonce and retries with it (`DPoP nonce challenge; retrying with the harvested nonce retries_left=`). A rejected nonce with no replacement is evicted and the request retried nonce-less. Non-convergence and `invalid_dpop_proof` are classified transient so the session is not torn down.

## EOS SDK

After sign-in the same key is handed to the SDK: `EOS_Auth_ConfigureDpop` with `algorithm=ES256` and a sign callback that must return base64url text (`EosClient.Dpop.*`). Done once per session; `EOS_Auth_UnconfigureDpop` on sign-out.

## Switches

| Switch | Effect |
|---|---|
| `-disable-dpop` / `EGL_DISABLE_DPOP` | DPoP off for the run |
| `-disable-dpop-nonce` / `EGL_DISABLE_DPOP_NONCE` | Nonce handling off |
| LaunchDarkly `dpop-nonce-enabled` | Server-side gate for nonce handling |
| `-dpop-iat-offset-seconds`, `-dpop-suppress-nonce-harvest`, `-dpop-seed-bad-nonce` | QA hooks (`App.CommandLine.DpopTestHookActive` / `...Rejected`; arming condition not resolved) |
