# Hosts

This are some (not all) Hosts that you can access the Library Service from

- distro-gateway-prod.ol.epicgames.com
- library-service.live.use1a.on.epicgames.com
- library-service-gamedev.aeee.dev.use1a.on.epicgames.com

<br/>

Recommended Hosts:

- distro-gateway-prod.ol.epicgames.com

Since 0.112 (5 November 2026) the launcher sends every library request (items, collections, playtime, tags, state token) to `distro-gateway-prod.ol.epicgames.com`, same paths. The gateway sits behind Cloudflare (`cf-cache-status`, `alt-svc` headers) and returns the same bodies as `library-service.live.use1a.on.epicgames.com`, which still answers too (both tested 2026-11-14).

0.137 no longer contains the `library-service.live.use1a` or `library-service-gamedev` host names; the non-prod environment table points the distro calls at `distro-gateway-private-gamedev.ol.epicgames.net` (inferred to carry library requests there too). Items, collections, collection items, playtime and state token on `distro-gateway-prod` re-checked 2026-12-18: same shapes.
