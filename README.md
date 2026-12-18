# Epic Games Launcher (v2) - API Documentation

Unofficial documentation of the services, endpoints and internal flows used by the new Epic Games Launcher.

Documented build: `0.137.0+gee72a20` (Linux AppImage; re-checked against the Windows builds `0.115.0+gd6d2ef8` and `0.137.0+gee72a20`. Pages mark what was added or removed in 0.137 and what differs on Linux) <br/>
Social overlay build: `8a25a5ddce4b227a0e921baf76bfbf50a8bd757c` <br/>
EOS SDK: `1.20.4430.0-61418765@LauncherV2` (Windows 0.115: `1.19.4230.0-57929184@LauncherV2`)

## Getting started

The new launcher is a Rust ([Tauri](https://tauri.app)) application with a React frontend rendered in WebView2 on Windows and WebKitGTK on Linux (see [Linux](./Launcher/Linux.md)). Most Epic API calls are made by the Rust backend; friends, chat, parties and voice are handled by the hosted social overlay, which is loaded into its own webview from `https://api.epicgames.dev/overlay-override/v1/launcher-eglv2.html`.

All requests that require normal authentication require the `Authorization` header with the access token, like `bearer {accessToken}`. <br/>
Requests made by the social overlay use the launcher's EG1 access token (issued to the desktop client, see [OAuth clients](./Launcher/Auth/Clients.md); some services only grant their permissions to that client) and additionally send `X-Epic-Agent: epic-social` and a random `X-EPIC-CORRELATION-ID`.

See [Architecture](./Launcher/Architecture.md) for how the launcher is put together and [Environments](./Launcher/Environments.md) for every base URL it uses.

Start with the [sign in flow](./Launcher/Flows/SignIn.md) to see how the launcher gets its tokens, and the [OAuth clients](./Launcher/Auth/Clients.md) it uses.

Party voice chat works end to end outside the launcher: start with the [Voice Chat flow](./Launcher/Flows/VoiceChat.md) and the [reference client](./Launcher/Voice/ReferenceClient.md).

Errors follow the usual [Epic Games error format](./EpicGames/Errors.md).

## Content

- [Epic Games](./EpicGames)
  - [Account Service](./EpicGames/AccountService)
  - [Artifact Delivery Service](./EpicGames/ArtifactDeliveryService)
  - [Avatar Service](./EpicGames/AvatarService)
  - [Catalog Service](./EpicGames/CatalogService)
  - [Chat Service](./EpicGames/ChatService)
  - [Compass Service](./EpicGames/CompassService)
  - [Connect Service](./EpicGames/ConnectService)
  - [Data Router Service](./EpicGames/DataRouterService)
  - [Deck (feature flag relay)](./EpicGames/DeckService)
  - [Data Storage Service](./EpicGames/DataStorageService)
  - [E3S Service](./EpicGames/E3SService)
  - [Ecommerce Integration Service](./EpicGames/EcommerceIntegrationService)
  - [Emerald Service](./EpicGames/EmeraldService)
  - [EOS Auth Service](./EpicGames/EOSAuthService)
  - [EOS SDK Config Service](./EpicGames/EOSSDKConfigService)
  - [Entitlement Service](./EpicGames/EntitlementService)
  - [EULA Tracking Service](./EpicGames/EulaTrackingService)
  - [Feedback Service](./EpicGames/FeedbackService)
  - [Fortnite App Service](./EpicGames/FortniteAppService)
  - [Friends Service](./EpicGames/FriendsService)
  - [Gallery Service](./EpicGames/GalleryService)
  - [Interactions Service](./EpicGames/InteractionsService)
  - [KWS](./EpicGames/KWS)
  - [Launcher Service](./EpicGames/LauncherService)
  - [Library Service](./EpicGames/LibraryService)
  - [Moderation Service](./EpicGames/ModerationService)
  - [Order Processor Service](./EpicGames/OrderProcessorService)
  - [Overlay Feature Flags Service](./EpicGames/OverlayFeatureFlagsService)
  - [Partner Integration Service](./EpicGames/PartnerIntegrationService)
  - [Party Service](./EpicGames/PartyService)
  - [Postparty Service](./EpicGames/PostpartyService)
  - [Presence Service](./EpicGames/PresenceService)
  - [Public Key Service](./EpicGames/PublicKeyService)
  - [Purchase Service](./EpicGames/PurchaseService)
  - [RTC Service](./EpicGames/RTCService)
  - [SOCS Service](./EpicGames/SOCSService)
  - [Social Ban Service](./EpicGames/SocialBanService)
  - [Store Content Service](./EpicGames/StoreContentService)
  - [Web APIs](./EpicGames/Web)
    - [Id](./EpicGames/Web/Id)
    - [Fab](./EpicGames/Web/Fab)
  - [Errors](./EpicGames/Errors.md)
- [Epic Games Store](./EpicGamesStore)
- [Launcher](./Launcher)
  - [Architecture](./Launcher/Architecture.md)
  - [Environments](./Launcher/Environments.md)
  - [Local Data](./Launcher/LocalData.md)
  - [Deep Links](./Launcher/DeepLinks.md)
  - [Self Update](./Launcher/SelfUpdate.md)
  - [Install API](./Launcher/InstallApi.md)
  - [Linux](./Launcher/Linux.md)
  - [IPC Commands](./Launcher/IPC)
  - [Flows](./Launcher/Flows)
    - [Sign In](./Launcher/Flows/SignIn.md)
    - [Game Launch](./Launcher/Flows/GameLaunch.md)
    - [Library](./Launcher/Flows/Library.md)
    - [Install And Update](./Launcher/Flows/InstallAndUpdate.md)
    - [Cloud Saves](./Launcher/Flows/CloudSaves.md)
    - [Purchase](./Launcher/Flows/Purchase.md)
    - [Voice Chat](./Launcher/Flows/VoiceChat.md)
  - [Auth](./Launcher/Auth)
    - [Clients](./Launcher/Auth/Clients.md)
    - [Token Storage](./Launcher/Auth/TokenStorage.md)
    - [DPoP](./Launcher/Auth/DPoP.md)
    - [EOS](./Launcher/Auth/EOS.md)
    - [Cabined Mode](./Launcher/Auth/CabinedMode.md)
    - [Account Links](./Launcher/Auth/AccountLinks.md)
    - [V1 Carryover](./Launcher/Auth/V1Carryover.md)
    - [IPC](./Launcher/Auth/IPC.md)
  - [Library](./Launcher/Library)
    - [Caching](./Launcher/Library/Caching.md)
    - [Artwork](./Launcher/Library/Artwork.md)
    - [External Sources](./Launcher/Library/ExternalSources.md)
    - [Add-ons](./Launcher/Library/Addons.md)
    - [Third-party Titles](./Launcher/Library/ThirdPartyTitles.md)
    - [Download Client](./Launcher/Library/DownloadClient.md)
    - [V1 Import](./Launcher/Library/V1Import.md)
  - [Fab](./Launcher/Fab)
  - [Voice](./Launcher/Voice)
    - [Reference Client](./Launcher/Voice/ReferenceClient.md)
    - [RTC Signaling](./Launcher/Voice/RTCSignaling.md)
    - [Media](./Launcher/Voice/Media.md)
    - [Audio Signing](./Launcher/Voice/AudioSigning.md)
    - [Moderation](./Launcher/Voice/Moderation.md)
    - [Settings](./Launcher/Voice/Settings.md)
    - [Native Bridge](./Launcher/Voice/NativeBridge.md)
  - [Social Overlay](./Launcher/Social)
    - [Overview](./Launcher/Social/Overview.md)
    - [Bridge](./Launcher/Social/Bridge.md)
    - [Connect (WebSocket)](./Launcher/Social/Connect.md)
    - [GraphQL](./Launcher/Social/GraphQL.md)
    - [Message Signing](./Launcher/Social/Signing.md)
    - [Clips](./Launcher/Social/Clips.md)
    - [Avatars](./Launcher/Social/Avatars.md)
- [Examples](./Examples)
  - [Voice Client](./Examples/VoiceClient)
  - [Download Client](./Examples/DownloadClient)
- [Third Party](./ThirdParty)
  - [IGDB](./ThirdParty/IGDB)
  - [LaunchDarkly](./ThirdParty/LaunchDarkly)
  - [Sentry](./ThirdParty/Sentry)

## Contributions

- Only contribute if you actually know what you are doing and talking about on the API / Operation
- Follow the formatting of the existing files (check the Markdown source)
- Include an example response (shortened), never real tokens or personal data
- Note the launcher build your changes are based on

## Honorable Mention

Huge thanks to [Lele](https://github.com/LeleDerGrasshalmi) and everyone who contributed to the [Epic Games / Fortnite Endpoints Documentation](https://github.com/LeleDerGrasshalmi/FortniteEndpointsDocumentation). It has documented the core Epic Games and Fortnite APIs for years and remains the go-to reference for anything outside the launcher. If a service you need is not covered here, check there first.

The structure and page formatting of this repository are taken directly from that project, so the two can be read side by side. All credit for the format goes to Lele.

## Disclaimer

This project is not affiliated with or endorsed by Epic Games, Inc.
