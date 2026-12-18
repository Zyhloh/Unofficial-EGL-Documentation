# Hosts

This are some (not all) Hosts that you can access the Presence Service from

- api.epicgames.dev (`/epic/presence`)
- presence-public-service-prod.ol.epicgames.com

<br/>

Recommended Hosts:

- api.epicgames.dev

Status values: `online`, `away`, `xa`, `dnd`, `offline`. Updates arrive as `presence.v1.UPDATE` over [Epic Connect](../../Launcher/Social/Connect.md).

0.137 check (overlay `8a25a5dd...`, 2026-12-18): base URL and routes unchanged; [Last Online](Presence/LastOnline.md) answered 200 live. The launcher's flag `presence-mode` is served as `"social-overlay"`; in that mode the launcher publishes no presence itself (`social.idle Sink A: social-overlay mode; self-publishing nothing`), in the other mode, `epic-connect`, the launcher publishes presence itself on a keepalive (`epic-connect: first presence keepalive scheduled`; request not traced here).
