# Lutris parity

What [Lutris](https://github.com/lutris/lutris) does on Linux that Decanter doesn't, and what is worth adding.

Based on reading both sources in December 2026: Lutris at `2ba9d86` (22 Dec 2026), Decanter at `6b7217e`.
Neither app was run for this comparison, and the Mac approaches suggested here are untested.

Already covered in Decanter: favorites, hidden games, categories, search and sorting, play time, per-game
Wine options, shared bottles, finding Steam games, logs, Wine's configuration and registry editor, and
installing and removing engines.

## Worth adding first

| Feature | In Lutris | In Decanter |
|---|---|---|
| Windows components | Winetricks in each Wine game's menu, plus its own managed DLL sets (such as `d3dx10`) | Only the Visual C++ 2015-2022 runtime, for Steam games. A short curated list (.NET, DirectX June 2010, XACT, PhysX, core fonts) fits "no setup questions" better than raw winetricks. |
| Prevent sleep | A "Prevent sleep" option | Missing. A macOS power assertion while a game runs should do it. |
| Duplicate a game | "Duplicate" in the game menu | Missing. Useful for trying another renderer without losing a working setup. |
| Launch configurations | Several named programs per game (game, editor, server), chosen at launch | One program per game, plus "Skip the Launcher". |
| Removal with disk sizes | Shows each game's folder size, offers to delete its files, handles several games at once | Removes one game at a time, with its bottle if no other game uses it. No sizes shown. |
| Shortcuts | Desktop, application menu and Steam shortcuts | Missing. The Mac version would be a small `.app` per game that starts it through Decanter. |
| More Wine tools | Wine console, Control Panel, Task Manager, a terminal in the prefix | Configuration, Registry Editor and "Run Patch or Installer…". Task Manager is the most useful one missing. |

## Bigger features

- **Stores beyond Steam.** Lutris has services for GOG, Epic, Amazon, Humble Bundle, itch.io, EA, Ubisoft,
  Battle.net and others. GOG is the natural first one: Decanter already recognises its Inno Setup installers.
- **Cloud saves.** Lutris syncs GOG cloud saves, and separately syncs configured save folders over WebDAV.
  The first needs a GOG sign-in; the second doesn't depend on a store.
- **Install recipes.** Lutris is built around community install scripts (download, extract, run, set
  registry keys, install components). A smaller version, known fixes per game shipped with Decanter, would
  let more games work on first launch.
- **Export and import.** Lutris can export and import a game. Decanter can't move a game or bottle to another Mac.
- **Command line and links.** Lutris starts games from `lutris:rungame/<game>` links and lists them with
  `--list-games`. `decanter-cli` can do neither, and Decanter has no URL scheme. Shortcuts would need one of these.
- **Scripts.** Pre-launch and post-exit scripts, a command prefix, and a script in the game menu.

## Smaller options

- Wine crash dialogs and debug output level per game (Decanter always uses `fixme-all` for games; the
  environment variables field can override it).
- DPI scaling per game.
- Mouse warp override.
- dgVoodoo2 for DirectDraw, early Direct3D and Glide games. Decanter relies on Wine's own renderer there.
- Limiting CPU cores, for old games that misbehave on many. Needs research: the Linux method may not carry over.
- A custom Wine build per game.
- Controller help: a gamepad mapping database, and hiding a controller that Wine detects twice.
- Discord Rich Presence.
- User-set process names for deciding whether a game is still running.
- Saved searches in the sidebar.

## Not applicable

Gamescope, Feral GameMode, fsync, Proton, the Steam Runtime, DXVK-NVAPI, the PulseAudio and audio driver
options, compositor toggles, Flatpak, and Lutris's BattlEye and EAC runtimes are tied to Linux. Decanter
has Mac counterparts for some: the Metal HUD for MangoHud, MSync for fsync, and scaled fullscreen for
part of Gamescope.

Lutris also runs dozens of emulators and other non-Wine runners. That would be a different product
direction rather than parity.
