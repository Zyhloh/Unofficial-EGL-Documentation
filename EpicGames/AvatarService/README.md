# Hosts

This are some (not all) Hosts that you can access the Avatar Service from

- api.epicgames.dev (base path `/epic/avatar`)
- avatars-service-prod.social.live.on.epicgames.com (used by the social overlay before November 2026)

<br/>

Recommended Hosts:

- api.epicgames.dev

The social overlay shows Fortnite outfit avatars for the signed-in account, friends, party members and group chat members. Every route takes the avatars deployment id; the overlay uses `9c9906b240c74a92a6b9100d6e4ccbd0` (`EPIC_AVATARS_FN_DEPLOYMENT_ID`, unchanged in overlay build `8a25a5dd...`). Requests carry the account's EG1 access token (the overlay's "elevated" token) and `X-Epic-Agent: epic-social`; an EOS token from `/epic/oauth/v2/token` is rejected with 401. The service names itself `avatar-service-v2-api` in errors.

Avatar image URLs contain `{}` where the client puts the wanted height in pixels, e.g. `.../cdn-cgi/image/height=64,format=png/v1/item/...`.

## Status (2026-12-18)

`assignments/*` and `accounts/:accountId/settings` return 403 for every account and OAuth client tested (`launcherAppClient2` and `egs-desktop` EG1 tokens, accounts that own Fortnite); `avatar/fallback` still returns 200:

```json
{
  "errorCode": "403",
  "errorMessage": "Account is not entitled to access this deployment",
  "intent": "prod",
  "messageVars": [],
  "numericErrorCode": -1,
  "originatingService": "avatar-service-v2-api"
}
```

The same routes returned avatars in November 2026, so the deployment is now gated server-side. The launcher's own flags agree: `social-avatars` is served as `{"enabled": false}` and `social-avatars-backend` as `{"deploymentId": "9c9906b240c74a92a6b9100d6e4ccbd0", "host": "api.epicgames.dev"}`.

## Callers

- Social overlay: own settings, friends / party / group assignments. Build `8a25a5dd...` chunks friend lookups at 40 ids, retries `failedAccountIds` once after 2 s, sends `Accept-Language: ""`, and no longer calls [Fallback Avatar](Avatars/Fallback.md).
- Launcher (added in 0.137): `eglv2_lib::social::avatars` calls [Friends Assignments](Avatars/FriendsAssignments.md) natively to put avatars on social toasts. Host, deployment and route come from the `social-avatars-backend` flag; lookups only run while `social-avatars` enables them. See [Social Avatars](../../Launcher/Social/Avatars.md).

- [Avatar Settings](Avatars/Settings.md)
- [Fallback Avatar](Avatars/Fallback.md)
- [Friends Assignments](Avatars/FriendsAssignments.md)
- [Party Assignments](Avatars/PartyAssignments.md)
- [Group Assignments](Avatars/GroupAssignments.md)
