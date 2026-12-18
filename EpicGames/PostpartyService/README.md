# Hosts

This are some (not all) Hosts that you can access the Postparty Service from

- global-postparty.game-social.epicgames.com
- postparty-gamedev.gs.epicgames.com
- postparty-cdn-prod.game-social.epicgames.com (CDN)
- postparty-cdn-gamedev.gs.epicgames.com (CDN, gamedev)

<br/>

Recommended Hosts:

- global-postparty.game-social.epicgames.com

Added in 0.137. Postparty records game clips (Fortnite / Rocket League) into the [Gallery Service](../GalleryService/README.md). The launcher uses this service to link the Clips account, check the app installation, list stickers and create a test clip (`eglv2_lib::api::postparty_account`, `eglv2_lib::api::postparty_stickers`). The service names itself `postparty-service` in errors. Flow: [Clips](../../Launcher/Social/Clips.md).

Auth: the launcher's own EG1 access token as `Authorization: Bearer`. A `launcherAppClient2` token works for [Installation Status](Account/InstallationStatus.md) but lacks `social:postparty:stickers READ` (2026-12-18).

| Method | Path | Page |
| --- | --- | --- |
| PUT | `/account/status` | [Account Status](Account/AccountStatus.md) |
| GET | `/app_installation/status` | [Installation Status](Account/InstallationStatus.md) |
| POST | `/disconnect` | [Disconnect](Account/Disconnect.md) |
| POST | `/automation/clip` | [Create Test Clip](Account/CreateTestClip.md) |
| GET | `/v2/stickers/list` | [Common Stickers](Stickers/CommonStickers.md) |
| GET | `/v2/stickers/:id/all` | [Custom Stickers](Stickers/CustomStickers.md) |

The four account calls go through `postparty_account::request`: `Client::request(method, url)`, `bearer_auth`, headers `X-Os-Type: other` (the Windows 0.137 build carries the same literal next to the header name, so it sends `other` too) and `X-Client-Version: 1`, a 15 s timeout, no body. Each call site passes an `http::Method` (tag 1 = GET, 2 = POST, 3 = PUT, checked against the jump table of `<http::method::Method as Display>::fmt`, http 1.5). `GET /account/status` answers 405 `errors.com.epicgames.common.method_not_allowed`, which fits. The sticker calls send neither header. Live (2026-12-18, desktop client token): `PUT /account/status` 200, `POST /automation/clip` 403 without the Clips entitlement, `POST /disconnect` 200 then 429 `errors.com.epicgames.common.throttled` within a minute.

The CDN most likely serves reel transition videos and sticker images (inferred: no CDN path is in the binary). `postparty::reels::transition_url` reads `highlights.transitionUrl` from a JSON document and only accepts `https` URLs; files are cached as `<data>/postparty/transitions/<name>.mp4`. `GET https://postparty-cdn-prod.game-social.epicgames.com/highlights/` returns 200 (empty `application/x-directory`), `/highlights` without the slash 403 (S3 `AccessDenied`).
