## LaunchDarkly - Mobile: Poll Flag Evaluations

> Used by launcher 0.95 only. Since 0.115 flags come from Epic's relay, [Deck Evaluate Features](../../../EpicGames/DeckService/Features/Evaluate.md). Not used by 0.137: the C++ SDK (`LDClientSDK_*`) is still linked into both 0.137 builds (Windows: LaunchDarkly C++ client SDK 3.11.1) but nothing calls `LDClientSDK_New`, there is no `mob-` key, and `mobile.launchdarkly.com` and the `/meval` path are gone; `clientsdk`, `clientstream` and `events.launchdarkly.com` remain only in the shell CSP.

Polling counterpart of [Stream Flag Evaluations](StreamEval.md). Present as the SDK default polling endpoint (`/msdk/evalx/contexts`, and `/msdk/evalx/context` for the REPORT variant); the launcher does not call `LDClientConfigBuilder_DataSource_MethodPoll`, so this build does not use it.

URL: https://clientsdk.launchdarkly.com/msdk/evalx/contexts/:context \
Method: GET \
Auth Required: Yes (mobile key)

## Headers
`Authorization`: raw mobile key (per environment, see [Stream Flag Evaluations](StreamEval.md#client-config)) <br/>
`User-Agent`: `CPPClient/3.11.1` <br/>
`X-LaunchDarkly-Tags`: `application-version/<launcher version>` <br/>

## Path Parameters
`context`: base64url of the context JSON (see [Stream Flag Evaluations](StreamEval.md#context)) <br/>

---

Response: flag key -> evaluation map (LaunchDarkly client-side protocol, not visible in the exe).
