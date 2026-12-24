# ACBFRTools

ACBFRTools is a 64-bit Windows mod for *Assassin's Creed Black Flag Resynced*. Press **F4** in game to open its menu. This repository provides releases and user information; it does not include the mod's source code.

## Download

Release downloads can be added to the repository's GitHub Releases page after publication. The current documented version is **v1.20**. This repository contains project information and release notes; it does not contain release archives or source code.

## What it does

- **Player and combat:** health, supplies, movement, equipment, stealth and combat options.
- **Camera and exploration:** Free Cam, Noclip, field of view and world-detail controls.
- **World and ship:** weather, sea conditions, time, ship options and crew controls.
- **NPC Spawner and Model Changer:** spawn characters and change outfit appearances.
- **Memories:** replay completed story memories and supported side content.
- **Unlocks and save editor:** inspect or edit supported save and progress data.
- **Interface:** keyboard and controller hotkeys, notifications and 14 interface languages.

## Compatibility

The release targets 64-bit Windows 10/11 and Resynced v1.0.8 and v1.0.9 on Steam, Ubisoft Connect and Ubisoft+. Version 1.0.6 has limited support and may crash. The original, non-Resynced game is not the target of this release.

## Installation

1. Close the game and extract the main archive into the game installation folder beside `ACBlackFlag.exe` or `ACBlackFlag_Plus.exe`.
2. Launch the game and press **F4** to open the menu.
3. When updating, keep your existing `scripts/ACBFRTools.ini` to preserve settings and hotkeys.

The main archive uses `version.dll` as its ASI loader. If another tool already uses that filename, keep the other tool's DLL, copy only the `scripts` folder from the main package, and follow the optional WINMM loader's included instructions. Use one ACBFRTools loader variant at a time.

When needed, the save editor looks for a compatible installed Oodle library and may ask you to select one. Back up your saves before editing them.

Guard Disarm is an experimental optional add-on distributed separately from the main mod.

## Help and credits

If the mod fails to start or crashes, check `scripts/ACBFRTools.log` and, when present, `scripts/ACBFRToolsCrash.log`. See [the changelog](CHANGELOG.md) for changes by version.

ACBFRTools uses Dear ImGui by Omar Cornut and contributors, MinHook by Tsuda Kageyu and contributors, and Ultimate ASI Loader by ThirteenAG. Third-party notices included with the release are in `scripts/licenses`.
