## Fab - Pages: EGL Plugin

Fab web app loaded into the `fab-webview` (`fab_create_webview`, URL built by `commands::fab::fab_page_url` as `<fab base>/plugins/egl`). The page detects the `EpicGamesLauncher/<version>` User-Agent and runs in launcher mode. The launcher injects `window.ue` ([Fab bridge](../../../../Launcher/Fab/Bridge.md)) so the page can sign in and drive downloads, exports and DCC plugins through the `bridge_*` / `fab_egl_*` / `fab_ue_*` commands. See [IPC Store and Fab](../../../../Launcher/IPC/StoreFab.md) and [Fab](../../../../Launcher/Fab/README.md).

URL: https://www.fab.com/plugins/egl \
Method: GET \
Auth Required: Yes (signed in through the injected bridge)

`/plugins/egl` answers `301` to `/plugins/egl/` (checked live, 0.137). Other routes the launcher opens in the same webview: the library (`fab_open_library_impl`) and listings (`https://www.fab.com/listings/<uid>`, `fab_open_listing_impl`, `Not a Fab listing uid` for anything that is not a uid).

Language: the launcher sets cookie `EPIC_LOCALE` on `.fab.com` (`set_fab_locale_cookie`) and reloads the page on a locale change (`relocalize_fab_webview`); the gamedev host gets the same cookie.

Navigation gate (`commands::fab::is_allowed_domain`): the page may navigate within `fab.com`, `www.fab-public.cceb.dev.use1a.on.epicgames.com`, `epicgames.com`, `epicgames.net` and the payment / challenge hosts `cloudflare.com`, `paypal.com`, `adyen.com`, `xsolla.com`, `stripe.com`. Popups go to the system browser, except the payment path, which may open a native window (`Fab popup allowed as a native window (payment path)`). `com.epicgames.launcher://` links clicked in the page are routed to the launcher router (`route_launcher_link`, `Fab tab opened a launcher link; navigating route=...`). Cabined accounts get no Fab surface (`refuse_cabined_fab_surface`, `Fab surface refused: account is cabined`).

Bridge ACL (`fab-bridge.json`, same list in 0.115 and 0.137): the `bridge_*` / `fab_egl_*` commands are granted only to `https://fab.com`, `https://www.fab.com` and `https://www.fab-public.cceb.dev.use1a.on.epicgames.com`. Its comment says an older build granted `https://*.fab.com` and `https://*.epicgames.com`; the wildcards were removed so Fab's user-content and CDN hosts (`media.fab.com`, `www-cdn.fab.com`, `cdn.fab.com`) cannot read the token. With `-debugtools` and a loopback `-baseurl.fab`, `commands::fab_bridge_local` grants the same list to that local origin at runtime.

Related static file: `https://quixel-megascans-static.s3.us-west-2.amazonaws.com/fab/manifest/prod/plugins_v1.json` (DCC plugin catalogue, fetched by `fab-dcc-plugins`, `Fab DCC plugins manifest refreshed from S3`, falls back to a bundled copy: `Fab DCC plugins manifest fetch failed; using bundled`). Checked live for 0.137 (`200`): `plugins` keys `blender`, `maya`, `cinema4d`, `3dsmax`, `unity`, `UE_5.0` to `UE_5.8`; each `{ displayName, thumbnail, windows|mac: { version, downloadUrl, port, installationWorkflowVersion, normalMapConvention, supportedFormats, supportedVersions } }`, downloads from `https://cdn.quixel.com/fab/plugins/...` (for example Blender `0.2.16` on port `28889`, UE 5.7 `FabLauncher_ue5.7_windows_0.5.0.zip` on port `23429`).

Fab's in-page legacy checkout uses `fab.com/payment/web/purchase?offers=...`.
