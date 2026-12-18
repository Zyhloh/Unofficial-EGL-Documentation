# Hosts

This are some (not all) Hosts that you can access the Fab from

- www.fab.com (`prod`, `fab_api` and the Fab page)
- fab.com
- fab.cceb.dev.use1a.on.epicgames.com (`gamedev` / `ci` `fab_api`)
- www.fab-public.cceb.dev.use1a.on.epicgames.com (`gamedev` / `ci` Fab page)

<br/>

Recommended Hosts:

- www.fab.com

API paths the launcher calls (Bearer access token of the launcher's own client; `eglv2_lib::api::fab`, base URL from the `fab_api` host, `invalid Fab API base URL` when it does not parse):

- [Get Library](Library/GetLibrary.md) - `GET /e/accounts/:accountId/ue/library`
- [Get Manifest](Artifacts/GetManifest.md) - `POST /e/artifacts/:artifactId/manifest`
- [Resolve Build Versions](UE/ResolveBuildVersions.md) - `POST /p/egl/ue/bulk/resolve-build-versions` (added in 0.137)
- [Get Listing](Listings/GetListing.md) - `GET /p/egl/listings/:listingUid` (added in 0.137)
- [Get File Download Info](Listings/GetDownloadInfo.md) - `GET /p/egl/listings/:listingUid/asset-formats/:assetFormat/files/:fileId/download-info` (page-side in 0.115, native too in 0.137)

Pages:

- [EGL Plugin](Pages/EglPlugin.md) - `/plugins/egl` in the `fab-webview`
- [Refund Policy](Pages/RefundPolicy.md) - `/refund-policy?lang=` in the system browser (added in 0.137)

Other hosts used for Fab content: `media.fab.com` (listing images and thumbnails), `quixel-megascans-static.s3.us-west-2.amazonaws.com` (DCC plugin catalogue), `cdn.quixel.com` (DCC plugin zips), and the build CDNs `egdownload.fastly-edge.com`, `epicgames-download1.akamaized.net`, `egs-cloudfront-chunks.epicgamescdn.com` (manifests and chunks). The Fab bridge comments say the web app's own `/i/` API stays off limits to native code. How the launcher uses these is in [Launcher / Fab](../../../Launcher/Fab/README.md).
