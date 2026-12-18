# Hosts

This are some (not all) Hosts that you can access the Launcher Service from

- launcher-public-service-prod06.ol.epicgames.com
- launcher-public-service-gamedev.aeee.dev.use1a.on.epicgames.com (no longer in the 0.137 binary)
- distro-gateway-private-gamedev.ol.epicgames.net (0.137 gamedev / CI `launcher_service` value, shared with `library_service`)

<br/>

Recommended Hosts:

- launcher-public-service-prod06.ol.epicgames.com

The prod host answers through Cloudflare (`server: cloudflare`, `cf-ray`). A quick burst of requests (about 15 [Get Asset (v2)](Assets/GetAssetV2.md) calls within a few seconds) got a `530` HTML challenge page instead of JSON; it cleared within a minute, and requests a few seconds apart were fine. The User-Agent made no difference.

The Linux build (0.137) asks this service for `platform/Linux` availability ([Batch App Info](Assets/AppInfo.md)) and then for `platform/Windows` builds, which it runs through Proton; see [Linux](../../Launcher/Linux.md#builds-and-platforms).
