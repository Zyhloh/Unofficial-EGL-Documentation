# Hosts

This are some (not all) Hosts that you can access the Social Ban Service from

- api.epicgames.dev (base path `/epic/ban`, social overlay `8a25a5dd...` and later)
- social-ban-public-service-prod.social.live.on.epicgames.com (base path `/socialban/api/public`, overlay `96211b37...` and earlier; still answers)

<br/>

Recommended Hosts:

- api.epicgames.dev

Overlay build `8a25a5ddce4b227a0e921baf76bfbf50a8bd757c` (EGL 0.137 era) moved `EPIC_SOCIAL_BAN_SERVICE_ENDPOINT_URL` from `https://social-ban-public-service-prod.social.live.on.epicgames.com/socialban` to `https://api.epicgames.dev/epic/ban` and dropped the `/api/public` segment. Both hosts returned the same body for [Get User Summary](Bans/GetUserSummary.md) on 2026-12-18. Realtime: `socialban.v1.BAN_APPLIED`, `BAN_ACKED`, `BAN_LIFTED` over [Epic Connect](../../Launcher/Social/Connect.md).

- [Get User Summary](Bans/GetUserSummary.md)
- [Acknowledge Ban](Bans/AcknowledgeBan.md)
