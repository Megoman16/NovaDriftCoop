# Nova Drift Co-op

A two-player co-op mod for [Nova Drift](https://store.steampowered.com/app/858210/Nova_Drift/). Play on one PC, or online through a Steam lobby.

This is an unofficial fan mod. You need your own copy of the game on Steam.

## Install

1. Close Nova Drift and download [NovaDriftCoop-0.21.25.zip](https://github.com/Megoman16/NovaDriftCoop/releases/latest) from the latest release.
2. Right-click the zip, choose **Extract All**, and open **Install.cmd** in the new folder.
3. Start the game from Steam and press F10. The co-op menu should open.

It finds the game, installs the mod and turns on auto-update, so you and your friend stay on the same version. If you already have the mod, it brings it up to date. If the mod stops loading after a game update, open `Install.cmd` again.

The installer changes `NovaDrift.exe` so the game loads the mod. It's plain text, so you can read it in Notepad first. Windows may warn you, because the programs in the zip aren't signed.

You also need a recent [Visual C++ runtime](https://aka.ms/vc14/vc_redist.x64.exe) from Microsoft (x64, 14.51 or newer). The installer tells you if yours is too old.

## Features

- **Two ships, two builds.** Each player has their own ship, weapon, shield, stats and upgrades.
- **Online play.** Invite a friend through Steam. The friend plays with the host's progress, and gets their own back afterwards.
- **Local play.** Player 1 on keyboard and mouse or a controller, Player 2 on a controller.
- **Turn-based shop.** Whoever opened the shop picks first, then the other player.
- **Revives.** When a player goes down, the other can stand in the ring to bring them back.
- **Crash shield.** Skips known co-op errors in the game's code instead of closing the game.

- **Send logs.** After a crash or a two-player round, you can send the mod's logs with one button. Nothing is sent unless you press it. Your Steam name and Steam ID go with them. Other players' names and IDs, internet addresses and your Windows user name are taken out first.
- **Share run stats.** The mod asks once if you want to share the stats of finished runs: your Steam name and Steam ID, ship, weapon, shield, upgrades, game mode, difficulty settings, round modifiers, wave, bosses, score, level, damage, time, result, number of players and mod version. Online, the host's choice counts for the run, and the other player is only named if they said yes too. You can change it in the co-op menu (F10).

Online play is still new, so expect some bugs.

## Keys

| Key | What it does |
|-----|--------------|
| F10 | Co-op menu (arrow keys and Enter) |
| F9  | Spawn Player 2 now |
| F8 / F7 | Send logs / not now, when the mod asks |
| F3  | Write a debug dump (for bug reports) |

Settings are saved in `mods\NovaDriftCoop.ini`, and logs in `mods\NovaDriftCoop_logs`.

## Credits

The download includes [Aurie](https://github.com/AurieFramework/Aurie) 2.0.2 and [YYToolkit](https://github.com/AurieFramework/YYToolkit) 4.0.1, which load the mod into the game. They're made by other people and are under the GNU AGPL 3.0. Their licence is in the zip on the release page, and their source code is on their own pages.
