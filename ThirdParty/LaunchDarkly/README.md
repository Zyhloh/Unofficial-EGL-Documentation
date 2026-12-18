> Used by launcher 0.95 only. Since 0.115 flags come from Epic's relay, [Deck Evaluate Features](../../EpicGames/DeckService/Features/Evaluate.md). Not used by 0.137: the C++ SDK (`LDClientSDK_*`) is still linked into both 0.137 builds (Windows: LaunchDarkly C++ client SDK 3.11.1) but nothing calls `LDClientSDK_New`, there is no `mob-` key, and `mobile.launchdarkly.com` and the `/meval` path are gone; `clientsdk`, `clientstream` and `events.launchdarkly.com` remain only in the shell CSP.

# Hosts

This are some (not all) Hosts that you can access the LaunchDarkly from

- clientstream.launchdarkly.com (streaming, `/meval`)
- clientsdk.launchdarkly.com (polling, `/msdk/evalx`)
- mobile.launchdarkly.com (events, `/mobile`)
- events.launchdarkly.com (only in the shell CSP, no caller found)

<br/>

Mobile keys (one per `-epicenv`, picked from a relative lookup table indexed by the environment):

- prod: `mob-756bbe9a...`
- gamedev: `mob-a3ca5f1c...`
- ci: `mob-a2836a0b...`

<br/>

Recommended Hosts:

- clientstream.launchdarkly.com
