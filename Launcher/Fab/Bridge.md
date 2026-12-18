# Fab bridge (`window.ue`)

`fab-bridge.js` is compiled into the binary (`commands::fab::read_fab_bridge_script`, `include_str!`) and injected as an initialization script into the `fab-webview` only; no URL serves it. It runs in the top frame only (its own guard, because wry drops `for_main_frame_only` on Windows). The [EGL Plugin](../../EpicGames/Web/Fab/Pages/EglPlugin.md) page sees the `EpicGamesLauncher/<version>` User-Agent, enters launcher mode and talks to `window.ue` instead of cookies. Transport is `window.__TAURI_INTERNALS__.invoke`; the commands it may call are fixed by `fab-bridge.json` (see the EGL Plugin page). A failed or refused invoke resolves to `null`.

```
window.ue = { fab, common, launcher, history, productinfo, downloadmanager, downloadsettings }
```

`window.ue.social` is not exposed. `window.forcePaymentWebMock = true` is set so Fab's own purchase library uses its in-page checkout.

## Auth

- `fab.getauthtoken()` and `common.getsignedinuser()` -> `bridge_get_access_token`. The user object is `{ accesstoken }` only; Fab gets no other user fields.
- `fab.getrefreshtoken()` always returns `""`. The refresh token is never handed to the page (#1349). Per the bridge comments, Fab's `/p/authenticate` ignores `refresh_token` when the Authorization token is an `eg1~` token and mints its own Fab session.
- `onLoginSuccessful` logs only the token length.

## Handshake

`fab.getapiversion()` -> `fab_egl_get_api_version` -> `FabApiVersionWire { launcher, api, platform, ue, supportedfeatures: { banners, hostnavigation } }`. `platform` is the real OS, `ue` is `0.0.0` (v1's value). `hostnavigation: true` tells Fab not to draw its own left nav, account badge and back / forward arrows.

`fab.getsettings()` -> `fab_egl_get_settings` -> `FabSettingsWire { downloadlocation, targetplatform, plugins, downloadadditionalfiles, preferredformat, preferredquality, selectedlocale, selectedlocalename }`, returned whole with no page-side defaults. `savesettings` -> `fab_egl_save_settings` (unknown plugin ids, unknown target platforms, export ports under 1024 and export locations not picked through the native dialog are refused).

## Downloads

| Page call | Native | Notes |
| --- | --- | --- |
| `downloadondemand(url, metadata)`, `download` (alias) | `fab_egl_download_ondemand` | `url` is a `/p/egl/listings/.../download-info` endpoint. The bridge fetches it with `Authorization: Bearer <token>` ([Get File Download Info](../../EpicGames/Web/Fab/Listings/GetDownloadInfo.md)), passes `downloadInfo[0].downloadUrl` as `url`, and adds `_eglv2resolve: { listinguid, assetformat, fileid, expires }` to `metadata` (added in 0.137) so native can get a fresh link itself |
| `downloadbulk(params)` | `fab_egl_download_ondemand` per element | `[{ downloadurl, metadatas }]`, resolved one after another on purpose (fewer bursts against Cloudflare); a failed element is skipped |
| `downloadunreallistings(listings, metadata)` | `fab_egl_prepare_add_to_project` | UE-format listings arrive already resolved (`downloadurl` = signed manifest, `distributionpointbaseurls`, namespace / item / artifact ids). Native stashes them and opens the launcher's target picker first; nothing downloads until a target is chosen, and then only the build that target needs |
| `downloadplugin` / `installplugin` / `removeplugin(target)` | `fab_egl_plugin { target, action: download / install / remove }` | DCC plugins (`blender`, `maya`, `3dsmax`, `cinema4d`, `unity`) |
| `exportasset(listingUid, metadata)` | `fab_egl_export_asset` | Sends a downloaded listing to a DCC over its export socket (`127.0.0.1:<port>`) |
| `exportlistingbulk(params)` | `fab_egl_export_bulk` | One DCC target, one payload array, one connection |
| `getlistings`, `searchlocallistings`, `removelocallisting`, `showlistingondisk`, `showlogs` | `fab_egl_*` | FabLibrary records |

`downloadsettings.choosevaultcachelocation()` opens `fab_egl_pick_folder` and saves the result as `downloadlocation`. `getlocallistings`, `getprojectlistings`, `geturlhistory`, `productinfo.getqueuedapps` and `productinfo.getapp` answer empty / false because native has no data for them.

Native pushes back into the page by evaluating `window.ue.fab.nativeCallbacks.*` (`showalert`, `settingsupdated`, `locallistingsupdated`, `locallistingsremoved`, plugin progress, `navigate`).

## Mouse buttons

Buttons 3 / 4 inside the Fab tab drive the launcher router through `shell_nav { action: goBack / goForward }`, not Fab's own history (REQ-NAV-036).
