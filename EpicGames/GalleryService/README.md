# Hosts

This are some (not all) Hosts that you can access the Gallery Service from

- gallery-service-prod.social.live.on.epicgames.com
- gallery-service-gamedev.social.dev.on.epicgames.com

<br/>

Recommended Hosts:

- gallery-service-prod.social.live.on.epicgames.com

Added in 0.137. Stores the account's Postparty clips (game recordings) that the launcher's Clips page lists, edits and deletes (`eglv2_lib::api::postparty_gallery`, `src/api/postparty_gallery.rs`). Every route is under `/api/v1/postparty/gallery/:accountId/media`. The service names itself `gallery-api-prod` in errors. Flow: [Clips](../../Launcher/Social/Clips.md). Linking and stickers are on the [Postparty Service](../PostpartyService/README.md).

Auth: the launcher's own EG1 access token as `Authorization: Bearer` (`launcher_token`). A token of the launcher's desktop client (`c85f4c6238b04d3399bc0080e83b83fd`) is accepted (200, 2026-12-18); a `launcherAppClient2` token gets 403 `social:gallery:media:postparty READ`; the launcher treats a 403 as "the Gallery refused the launcher's token" and turns Clips off for the session. A wrong path returns 404 `errors.com.epicgames.not_found`.

| Method | Path | Page |
| --- | --- | --- |
| GET | `/api/v1/postparty/gallery/:accountId/media/` | [List Media](Media/ListMedia.md) |
| GET | `/api/v1/postparty/gallery/:accountId/media/:mediaId` | [Get Media](Media/GetMedia.md) |
| PATCH | `/api/v1/postparty/gallery/:accountId/media/:mediaId` | [Update Media](Media/UpdateMedia.md) |
| DELETE | `/api/v1/postparty/gallery/:accountId/media/:mediaId` | [Delete Media](Media/DeleteMedia.md) |
| POST | `/api/v1/postparty/gallery/:accountId/media/batchDelete` | [Batch Delete](Media/BatchDelete.md) |
| POST | `/api/v1/postparty/gallery/:accountId/media/` | [Create Composite](Media/CreateComposite.md) |
| POST | `/api/v1/postparty/gallery/:accountId/media/:mediaId/clientSideRevision` | [Save Revision](Media/SaveRevision.md) |
