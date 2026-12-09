# Screen Sharing Metaverse (Unity)

A Unity multiplayer metaverse prototype (2022) with Photon rooms, Agora voice and screen sharing, and a first-person shooter-style player.

## Features

- **Lobby and rooms** with Photon PUN: connect, create or join rooms, room and player lists, world thumbnails and a start button for the host.
- **Screen sharing** through the Agora RTC engine (`WR.ScreenShare`): a shared screen can be shown on a big in-world screen prefab, with a front-camera and 512x512 encoder configuration at 30 FPS.
- **Voice chat** via Agora.
- **Audio visualisation:** loopback capture with spectrum analysis (`LoopbackAudio`, `LineSpectrum`) for reactive visuals.
- **Gameplay systems:** item and gun classes with damage interfaces, HUD, pause menu, chat and an FPS display.
- Company showroom and gallery prefabs.

## Layout

| Path | Contents |
|---|---|
| `Assets/Scripts/` | Launcher, menus, player controls, items, guns, HUD |
| `Assets/Scripts/WR/` | Screen sharing (Agora), voice, audio visualisation |
| `Assets/Scenes/`, `Assets/Prefabs/`, `Assets/Gallery/` | Scenes and prefabs |

Built with Unity 2021.3.2f1 (URP, Cinemachine, Input System, TextMesh Pro).

## Setup

1. Open the project in Unity 2021.3.2f1.
2. Add your own **Photon** App ID in the Photon settings.
3. Add your own **Agora** App ID. Do not commit real App IDs or certificates.
4. Open a scene from `Assets/Scenes` and press Play.

## Status

Prototype from 2022, not maintained. Agora and Photon SDK versions are old, so expect to update them.
