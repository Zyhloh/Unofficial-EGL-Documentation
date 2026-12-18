## Postparty Service - Account: Create Test Clip

Asks Postparty to put a test clip into the account's gallery (`postparty` action `createTestClip`, shown in the Clips developer settings). Failure log: `asking Postparty for a test clip failed: `.

URL: https://global-postparty.game-social.epicgames.com/automation/clip \
Method: POST \
Auth Required: Yes (Bearer EG1 access token)

## Headers
`X-Os-Type`: `other` (both 0.137 builds) <br/>
`X-Client-Version`: `1` <br/>

No body; the method `POST` is passed by the call site (see [Postparty Service](../README.md)). Not sent live (write).
