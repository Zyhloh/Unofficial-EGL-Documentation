## Avatar Service - Avatars: Fallback

The avatar to show for accounts that have none.

URL: https://api.epicgames.dev/epic/avatar/v1/:deploymentId/avatar/fallback \
Method: GET \
Auth Required: Yes (Bearer EG1 access token)

## Path Parameters
`deploymentId`: Avatars deployment, `9c9906b240c74a92a6b9100d6e4ccbd0`

---

_Example Response_

```json
{
  "url": "https://cosmo.fdeb.live.use1a.on.epicgames.com/cdn-cgi/image/height={},format=png/v1/item/uW4bCf0yPfr8vFyMBYZ4cRVh51ZmvMKstuuRr3rfZYo/png"
}
```

Still 200 on 2026-12-18 while the other routes return 403. Overlay build `8a25a5dd...` no longer calls this route (it dropped `getFallbackAvatar`, the `fetch-fallback-avatar` intent and the bundled `fallback-avatar-eglv2-<hash>.png`); build `96211b37...` did.

Without a token: 401 `errors.com.epicgames.unauthorized`.
