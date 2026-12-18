# Hosts

This are some (not all) Hosts that you can access the E3S Service from

- e3s-prod.social.live.on.epicgames.com
- e3s-gamedev.social.dev.on.epicgames.com

<br/>

Recommended Hosts:

- e3s-prod.social.live.on.epicgames.com

Used for game-invite weblinks (`com.epicgames.launcher://invite?payload=...`), gated by the `game-invites-weblink` flag (served `false` on 2026-12-18).

Removed in 0.137 (Linux build): the E3S HTTP client is gone. The host stays in the endpoint table (endpoint key `e3s_service`), and `eglv2_lib::social::game_invite::weblink` still runs the same steps through the `eglv2_lib::api::e3s::E3sApi` trait (`CoordinatesResponse` is still the result type), but the only implementation in the binary is the debug stub `commands::game_invite::simulate_weblink::StubE3s` (`debug_simulate_weblink_invite: stub E3S join called session_id=`, token `debug-simulated-jwt`). The strings `CoordinatesRequest`, `JoinSessionRequest`, `jsonWebToken`, the path segments `api` `v1` `session` `join` and `E3S base URL cannot be a base` are no longer in the binary. In production the Linux build never builds `WeblinkDeps`: `social::game_invite::deeplink::drain_inbox` takes the fresh invite links (when the weblink gate is open) and drops them with the log `deep link: invite link ignored (non-Windows)` and a telemetry event with `reason: unsupported_platform`, `source: weblink`; it never calls `weblink::process_weblink`. `process_weblink` / `handle_weblink_payload` are only reached from `commands::game_invite::debug_simulate_invite` (mock mode), which passes `StubE3s`. The weblink code also drops invites on an unsupported OS (`Social.Invites.WeblinkDroppedUnsupportedOs`). The Windows 0.137 build still carries the HTTP client: `src\api\e3s.rs` with `invalid E3S base URL` / `E3S base URL cannot be a base`, the path `/api/v1/coordinates`, the body field `jsonWebToken` (followed by a `platform` field name; which body carries it is not visible in the stripped exe), the `CoordinatesResponse` fields and the log lines `game-invite: weblink dropped (coordinates resolve failed)` and `game-invite: weblink join failed`. Weblink invites are a Windows-only feature in 0.137. The debug command is now `debug_simulate_invite` (mock mode only) with a transport choice (`eos-matchmaking`, `party-ping`, `legacy`, `weblink`; inferred from the strings next to `debug_simulate_invite is only available in mock mode`).

| Method | Path | Page | 0.137 Windows | 0.137 Linux |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/coordinates` | [Resolve Coordinates](Coordinates/Resolve.md) | present | not present |
| POST | `/api/v1/session/join` | [Join Session](Session/Join.md) | present (path built from segments) | not present |
