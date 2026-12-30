# Nova Drift Co-op

A two-player co-op mod for [Nova Drift](https://store.steampowered.com/app/858210/Nova_Drift/). Play on one PC, or online through a Steam lobby.

This is an unofficial fan mod. You need your own copy of the game on Steam.

## Install

1. Download [NovaDriftCoop-Setup.exe](https://github.com/Megoman16/NovaDriftCoop/releases/latest/download/NovaDriftCoop-Setup.exe).
2. Close Nova Drift, open the installer and click **Install**.
3. Start the game from Steam and press F10.

It finds the game, installs the mod and turns on auto-update, so you and your friend always have the same version. If you already have the mod, it brings it up to date.

Windows may say it doesn't recognise the installer, because it isn't signed. If you're fine with that, click **More info**, then **Run anyway**. The installer changes `NovaDrift.exe` so the game loads the mod. Auto-update checks this page for a newer version each time the game starts.

If the mod stops loading after a game update, open the installer and click Install again.

## Features

- **Two ships, two builds.** Each player has their own ship, weapon, shield, stats and upgrades.
- **Online play.** Invite a friend through Steam. The friend plays with the host's progress, and gets their own back afterwards.
- **Local play.** Player 1 on keyboard and mouse or a controller, Player 2 on a controller.
- **Turn-based shop.** Whoever opened the shop picks first, then the other player.
- **Revives.** When a player goes down, the other can stand in the ring to bring them back.
- **Crash shield.** Skips known co-op errors in the game's code instead of closing the game.

Online play is still new, so expect some bugs.

## Keys

| Key | What it does |
|-----|--------------|
| F10 | Co-op menu (arrow keys and Enter) |
| F9  | Spawn Player 2 now |
| F3  | Write a debug dump (for bug reports) |

Settings are saved in `mods\NovaDriftCoop.ini`, and logs in `mods\NovaDriftCoop_logs`.

## Credits

The download includes [Aurie](https://github.com/AurieFramework/Aurie) 2.0.2 and [YYToolkit](https://github.com/AurieFramework/YYToolkit) 4.0.1, which load the mod into the game. They're made by other people and are under the GNU AGPL 3.0. Their licence is in the zip on the release page, and their source code is on their own pages.
