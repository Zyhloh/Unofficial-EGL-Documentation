# Hosts

This are some (not all) Hosts that you can access the Connect Service from

- connect.ol.epicgames.com (overlay)
- connect.epicgames.dev (launcher)
- connect-gamedev.ol.epicgames.net (gamedev)

<br/>

Recommended Hosts:

- connect.ol.epicgames.com

| Method | Path | Page |
| --- | --- | --- |
| GET (WebSocket) | `/` | [Connect](WebSocket.md) |

STOMP over WebSocket; authenticated with an EG1 token from any client. Message types: [Connect](../../Launcher/Social/Connect.md).

0.137 check: overlay `8a25a5dd...` still connects to `wss://connect.ol.epicgames.com`; the launcher's own host `wss://connect.epicgames.dev` is still in the 0.137 binary.
