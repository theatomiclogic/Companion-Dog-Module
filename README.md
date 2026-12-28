# Companion Dog: singleplayer module

The game module for [Companion Dog - Singleplayer](https://steamcommunity.com/sharedfiles/filedetails/?id=3849508281) on the Steam Workshop. The dog runs on it: without the module the leash does nothing.

**[Download Companion-Dog-Module.zip](../../releases/latest/download/Companion-Dog-Module.zip)**

By downloading, you agree to the [UVantage Terms of Service](https://uvantage.net/terms).

## Install

1. Subscribe to the Workshop mod.
2. Unzip the download into your Unturned folder (the one with `Unturned.exe`), so you get `Unturned/Modules/CompanionDog/`.
3. Start the game with **Play Unturned without BattlEye Anti-Cheat**. Unturned doesn't load modules with BattlEye on.
4. Start a singleplayer game with cheats on and type `/give 31680` for the leash.

## Use

Hold the leash and left-click for the command wheel. Right-click closes it.

- **Follow**: stays close behind you and guards you
- **Attack**: goes for any zombie that gets near you
- **Scout**: hunts zombies within 30 m
- **Stay**, **Deploy** and **Recall**: wait, bring the dog out, call it back

`/dog` does the same from chat. Settings are in `CompanionDog.configuration.xml` next to the module after your first game.

## Settings

Open `Unturned/Modules/CompanionDog/CompanionDog.configuration.xml` and restart the game after a change.

- `FollowBehindDistance` (2.5): how many metres behind you the dog runs while you move, 1 to 10
- `FollowStopDistance` (3): how close it comes when you stand still
- `WalkThroughDog` (true): you walk through your own dog. Set it to `false` to make the dog solid

If you had an older version, the new settings won't be in your file yet. They still work with the values above. To change one, add it inside `<K9Config>`, for example `<FollowBehindDistance>4</FollowBehindDistance>`.

`0Harmony.dll` is [Harmony](https://github.com/pardeike/Harmony) 2.2.2 by Andreas Pardeike, under the MIT License. Its notice is in `THIRD_PARTY_NOTICES.txt`.

## Other UVantage downloads

- [K9 Mod server plugin](https://github.com/theatomiclogic/K9-Mod-Plugin)
- [Batman Modpack BatBike eject plugin](https://github.com/theatomiclogic/Batman-Modpack-Plugin)

## Help

Questions or bugs: open an issue here, or ask in the [UVantage Discord](https://discord.gg/NuktZyWCWX). You don't need Discord to download anything.

## Terms

Free to use. By using this you agree to the [UVantage Terms of Service](https://uvantage.net/terms).
