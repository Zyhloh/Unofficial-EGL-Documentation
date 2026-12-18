## Fab - Listings: Get File Download Info

Signed download link for one file of a Fab listing in one asset format. The Fab page builds this URL and the [Fab bridge](../../../../Launcher/Fab/Bridge.md) fetches it inside the `fab-webview` (`resolveDownloadUrl`), then hands native the signed `downloadUrl` (0.115) plus, added in 0.137, the ids (`_eglv2resolve`). Added in 0.137: native also calls it itself (`FabApi::file_download_info`, `fab::ue_download::download_info_source`, `Fab file download info resolved format=...`) when the page's link nears its expiry or the CDN refuses it, and to resume a restored download (`could not get a fresh link for a restored Fab download`).

URL: https://www.fab.com/p/egl/listings/:listingUid/asset-formats/:assetFormat/files/:fileId/download-info \
Method: GET \
Auth Required: Yes (Bearer access token)

## Headers
`Accept`: application/json <br/>

## Path Parameters
`listingUid`: Fab listing uid <br/>
`assetFormat`: Asset format code (the second path segment the page puts in the URL) <br/>
`fileId`: File id from the page <br/>

---

_Example Response (shape from client)_

```json
{
  "downloadInfo": [
    {
      "type": "file",
      "assetFormat": "fbx",
      "downloadUrl": "https://...",
      "expires": "2026-12-18T15:19:11.285Z",
      "distributionPointBaseUrls": []
    }
  ]
}
```

Fields from `FabFileDownloadInfoResponse` / `FabFileDownloadInfo` (`downloadInfo[].{assetFormat, type, downloadUrl, expires, distributionPointBaseUrls}`); the bridge JS reads `downloadInfo[0].downloadUrl` and `expires`. Values (`type`, `assetFormat`, `expires` format) are inferred. For a UE-format file the answer is a manifest link and `distributionPointBaseUrls` are its chunk bases (inferred from `fab::ue_download::download_info_source` and `Fab download-info could not sign a fresh manifest link`); other formats are a single file (blob). Native rebuilds the URL on its own Fab API host from the ids and refuses ids for another listing; the page's host is not trusted (bridge comment, decision "D8").

_Example Response (unknown file, `404`, live)_

```json
{
  "detail": "Not found."
}
```

The file itself is fetched by the `fab-blob` crate: direct connection only (`Fab content downloads require a direct connection; system proxies are bypassed`), DNS answers that are empty or internal are refused, and redirects must be `https` to `epicgames-download1.akamaized.net`, `egdownload.fastly-edge.com`, `fab.com` or `epicgames.com` (`Fab download redirect destination not allowed`, `Fab download redirect limit exceeded`; suffix matching inferred). It resumes with `Range` (`Fab blob resumed at byte ...`) and restarts from zero on a full `200` (`Fab blob restarted from zero: the server answered the whole file`). Zip archives are extracted after download (`Fab blob: extracted archive for export`).
