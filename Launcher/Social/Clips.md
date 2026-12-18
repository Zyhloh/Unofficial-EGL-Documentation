# Clips (Postparty)

Added in 0.137. The Clips page (`ClipsPage-*.js`, query keys in `clipsQueryKeys-*.js`, ban banner in `clipsBanNotice-*.js`, auth hook `usePostpartyAuth-*.js`) shows the game clips Postparty recorded for the account, lets the user favorite, trim, sticker, export and delete them, and builds highlight reels. All network traffic is in Rust (`eglv2_lib::commands::postparty`, `eglv2_lib::postparty::*`, `eglv2_lib::api::postparty_gallery`, `postparty_account`, `postparty_stickers`); the page only calls the IPC command `postparty`.

Services: [Gallery Service](../../EpicGames/GalleryService/README.md) (clips), [Postparty Service](../../EpicGames/PostpartyService/README.md) (link, installation, stickers, test clip, CDN).

## Gate

- Flag `clips-enabled` (`postparty::gate::clips_enabled_now`), served `false` on 2026-12-18. Off: every `postparty` call is refused (`Clips is off on this build; refused a postparty call`, `Clips is not offered on this build`).
- Signed in, with a launcher token for the session. `launcher_verdict` caches per session whether the Gallery accepted the token: a 403 gives `the Gallery refused the launcher's token (...); Clips is refused for this launcher session`, a 401 after a failed refresh `the Gallery refused an expired launcher token (the refresh failed); the next status asks again`.
- A Postparty ban (`isEntitlementBanned` from [Account Status](../../EpicGames/PostpartyService/Account/AccountStatus.md)) turns Clips off for the session and the page shows the ban notice.
- Live (2026-12-18, desktop client token): linking an account without the Clips entitlement answers 200 with `isEulaAccepted: false`, and [Create Test Clip](../../EpicGames/PostpartyService/Account/CreateTestClip.md) then answers 403 `missing_or_inactive_entitlement`. The launcher has no call that accepts a Clips EULA or grants the entitlement, so such an account can link but gets no clips. The terms behind `isEulaAccepted` are the EULA tracking agreement `postparty` ("Epic Games Postparty End User License Agreement", version 2, revision 8, `status: INACTIVE`, `hasResponse: false` for that account; [Get Agreement](../../EpicGames/EulaTrackingService/Agreements/GetAgreement.md) 200). Neither the 0.137 binary nor its frontend references this key. Accepting it (204, Get Agreement then 204 with no body) did not flip `isEulaAccepted` and did not unlock the test clip, so the Postparty flag and entitlement come from somewhere else (inferred: onboarding in Postparty's own app).

## IPC

`postparty` `{ action }` (`bindings-*.js`; returns `{ status: "ok", data }` or `{ status: "error", error }`). `action.kind` and the reply `kind`:

| `action.kind` | Fields | Reply `kind` | Backend |
| --- | --- | --- | --- |
| `status` | | `auth` `{ state }` | none (token verdict) |
| `onboarding` | | `onboarding` `{ info: { platforms: [{ kind, displayName }] } }` | linked consoles from the account's external auths (`xbox`, `playStation`, `nintendo`) |
| `visitStarted` / `visitEnded` | `id` (end) | `visit` | telemetry only |
| `linkStatus` | | `linkStatus` | [Installation Status](../../EpicGames/PostpartyService/Account/InstallationStatus.md) |
| `linkAccount` | `trigger` | `link` | [Account Status](../../EpicGames/PostpartyService/Account/AccountStatus.md) |
| `unlink` | | `unlink` | [Disconnect](../../EpicGames/PostpartyService/Account/Disconnect.md) |
| `createTestClip` | | `testClip` | [Create Test Clip](../../EpicGames/PostpartyService/Account/CreateTestClip.md) |
| `listClips` | `cursor`, `filter` | `clips` `{ result }` | [List Media](../../EpicGames/GalleryService/Media/ListMedia.md) |
| `getClip` | `originId` | `clip` | [Get Media](../../EpicGames/GalleryService/Media/GetMedia.md) |
| `updateClip` | `originId`, `favorite`, `viewed`, `removeExpiration`, `meta` | `update` | [Update Media](../../EpicGames/GalleryService/Media/UpdateMedia.md) |
| `reportViewed` | `originId`, `meta` | `reported` | [Update Media](../../EpicGames/GalleryService/Media/UpdateMedia.md) (`viewed`) |
| `deleteClip` | `originId`, `editIds`, `reelIds`, `meta` | `delete` | [Delete Media](../../EpicGames/GalleryService/Media/DeleteMedia.md) per id |
| `deleteClips` | `groups: [{ originId, editIds, reelIds }]` | `deleteMany` | [Batch Delete](../../EpicGames/GalleryService/Media/BatchDelete.md) |
| `saveEdit` | `originId`, `startMs`, `endMs`, `annotations`, `meta` | `edit` | [Save Revision](../../EpicGames/GalleryService/Media/SaveRevision.md) |
| `listStickers` | `originId`, `gameName` | `stickers` | [Common](../../EpicGames/PostpartyService/Stickers/CommonStickers.md) + [Custom Stickers](../../EpicGames/PostpartyService/Stickers/CustomStickers.md) |
| `exportClip` | `id`, `destPath`, `jobId` | `export` | media download (+ local render) |
| `cancelVideoJob` | `jobId` | `cancelled` `{ found }` | local |
| `revealExport` | `path` | `revealed` | opens the file manager |
| `createReel` | `entryIds` | `reelCreated` | [Create Composite](../../EpicGames/GalleryService/Media/CreateComposite.md) |
| `renderReel` | `reelId`, `jobId` | `reel` | media + transition downloads, local render |
| `reelFile` | `reelId` | `reelFile` `{ url }` | local cache |
| `playIsland` | `code` | `island` `{ played }` | launches Fortnite with the clip's island code, or opens the island page |

Reply kinds are from `PostpartyReply` and the shell's mock layer (`usePostpartyAuth-*.js`); kinds shortened in the binary (`visit`, `revealed`, `link`, `testClip`, `linkStatus`, `unlink`) are inferred. Failures carry `{ kind: "failed", reason }`; a gallery reason is `forbidden` or `unavailable` (`GalleryFailure`).

`auth.state.kind` (`PostpartyAuthState`): signed in with `accountId`, refused, unavailable, signed out (exact tags abbreviated in the binary).

## Clip model (`ClipDto`)

What `listClips` returns to the shell per clip, built from the Gallery entry (`clips::entry_dto`): `id`, `kind` (`simple` / `composite`), `subEntryIds`, `originId`, `createdAt`, `gameName`, `productId`, `gamePlatform`, `eventType`, `state` (`processing` / `ready`), `uploadStatus` (`initialized`, `queued`, `processing`, `pendingModeration`, `blocked`, `completed`, `error`, `unknown`), `thumbnailUrl`, `videoUrl`, `durationMs`, `originDurationMs`, `width`, `height`, `trimStartMs`, `trimEndMs`, `annotations`, `stickersIntact`, `viewed`, `favorite`, `expiresAt`, `islandCode`, `localThumbnailUrl`. A page is `{ clips, nextCursor, mediaExpiresAt }`. Annotations sent back to the shell: `resourceId`, `width`, `height`, `zOrder`, `rotationDegrees`, `startMs`, `endMs`.

## Media

- Video and thumbnails are served to the page through the `clips://` URI scheme (`postparty::media_protocol`), with `Range: bytes=` support and `Cache-Control: no-cache`. Files live under `<data>/postparty/` (account-owned, cleared on sign-out or account change: `cache_files::clear_account_media`), reels under `postparty/reels/` (`<id>.mp4`, plain copy `.plain.mp4`), transitions under `postparty/transitions/`.
- Signed media URLs expire; `mediaExpiresAt` tells the page when to ask again, and `getClip` refreshes one (`fresh_clip`).
- Export downloads over `https` only (redirects included) and writes to `destPath`; progress is pushed as `postparty-video-progress` `{ jobId, phase: "download" | "render", fraction }`. Locally drawn thumbnails arrive as `postparty-thumbnail-ready` `{ clipId, url }`.
- Linux: `postparty::video::{probe, still, render}` are empty stubs in the Linux build, so sticker renders, reel renders and local thumbnails are unavailable there (the shell has an `unsupported` export result); plain downloads still work (inferred from the stub bodies).

## Telemetry

`postparty::clip_events` reports views, favorites, edits, exports, reveals, deletes, reel creation and reel rendering; `postparty::visit` reports page visits, library loads and link attempts (`LinkTrigger`). Event names follow the `Postparty.*` / `Clips.*` pattern in the shell logs (e.g. `Clips.MockAnswered`, `Postparty.ExportStickersUndrawable`, `Postparty.MediaDataDirUnavailable`).

## Mocks

Developer settings can mock Clips (`mock-` id prefix): failing lists, ban, consoles, stickers, video failures, latency, a ready reel (`mock-reel-ready`) or a failing one (`mock-reel-fails`). Mock answers never leave the shell.
