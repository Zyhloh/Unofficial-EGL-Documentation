# Epic Games Launcher v2

Notes on the Rust / Tauri Epic Games Launcher ("eglv2", reversed from `0.95.1+ge288862`, updated for `0.115.0+gd6d2ef8` (Windows) and `0.137.0+gee72a20` (Linux AppImage)). Service endpoints it calls are documented under [EpicGames](../EpicGames), [EpicGamesStore](../EpicGamesStore) and [ThirdParty](../ThirdParty); this folder covers the client itself.

## Overview

- [Architecture](Architecture.md): stack, Windows and Linux builds, windows / webviews, startup, local install API, telemetry, feature flags, experiments
- [Environments](Environments.md): prod / gamedev / ci host table, User-Agents, headers, overrides, changes from the UE launcher
- [Local Data](LocalData.md): files under `%LOCALAPPDATA%\com.epicgames.eglv2` (Linux `~/.local/share/com.epicgames.eglv2`)
- [Deep Links](DeepLinks.md): `com.epicgames.launcher://` routes, partner hand-off URIs, external pages
- [Self Update](SelfUpdate.md): flags, stable target, `buildinfo.json`, update splash, Linux AppImage / deb, what's new, v1 migration
- [Telemetry](Telemetry.md): spool format and the analytics events with their properties
- [IPC](IPC/README.md): every Tauri command, event and injected bridge
- [Linux](Linux.md): AppImage / deb build, WebKitGTK, Proton, desktop integration

## Flows

- [Sign In](Flows/SignIn.md)
- [Library](Flows/Library.md)
- [Install And Update](Flows/InstallAndUpdate.md)
- [Game Launch](Flows/GameLaunch.md)
- [Purchase](Flows/Purchase.md)
- [Cloud Saves](Flows/CloudSaves.md)
- [Voice Chat](Flows/VoiceChat.md)

## Topics

- Auth: [Clients](Auth/Clients.md), [Token Storage](Auth/TokenStorage.md), [DPoP](Auth/DPoP.md), [EOS](Auth/EOS.md), [Cabined Mode](Auth/CabinedMode.md), [Quiet Hours](Auth/QuietHours.md), [Account Links](Auth/AccountLinks.md), [V1 Carryover](Auth/V1Carryover.md), [IPC](Auth/IPC.md)
- Library: [Caching](Library/Caching.md), [Artwork](Library/Artwork.md), [External Sources](Library/ExternalSources.md), [Install Scan and v1 Import](Library/V1Import.md)
- Fab: [Overview](Fab/README.md)
- Social: [Overview](Social/Overview.md), [Bridge](Social/Bridge.md), [Connect](Social/Connect.md), [GraphQL](Social/GraphQL.md), [Signing](Social/Signing.md), [Clips](Social/Clips.md), [Avatars](Social/Avatars.md)
- Voice: [Reference Client](Voice/ReferenceClient.md), [RTC Signaling](Voice/RTCSignaling.md), [Media](Voice/Media.md), [Audio Signing](Voice/AudioSigning.md), [Moderation](Voice/Moderation.md), [Settings](Voice/Settings.md), [Native Bridge](Voice/NativeBridge.md)
