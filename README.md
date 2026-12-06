# Survivor Crafting Anywhere

**Version 1.0.5** · Ultimate ASI Loader, Kiln or ShroudForge plugin · Downloads:
[survivor-crafting-anywhere-1.0.5.zip](survivor-crafting-anywhere-1.0.5.zip) (Ultimate ASI Loader) ·
[survivor-crafting-anywhere-kiln-1.0.5.zip](survivor-crafting-anywhere-kiln-1.0.5.zip) (Kiln) ·
[survivor-crafting-anywhere-shroudforge-1.0.5.zip](survivor-crafting-anywhere-shroudforge-1.0.5.zip) (ShroudForge)
(or from [Releases](https://github.com/MicDrop7/Enshrouded-Survivor-Crafting-Anywhere/releases/tag/v1.0.5)) ·
Older: [1.0.0](survivor-crafting-anywhere-1.0.0.zip)

## What's new in 1.0.5

- Works with Kiln: use the separate `survivor-crafting-anywhere-kiln-1.0.5.zip` (see [With Kiln](#with-kiln)).
  Client only: the server and other players don't need it.
- Only one copy of the mod runs per game. If it is installed twice (for example in `Scripts` and in `kiln\native`),
  the first copy that loads runs and the other writes one line to its log and stays off.

## What's new in 1.0.4

- Works with the ShroudForge mod loader: use the separate ShroudForge zip
  (see [With ShroudForge](#with-shroudforge)).
- The log no longer fills up with the same line ("survivor map found") in solo and hosted games. 1.0.3 could write
  about 100,000 lines (8 MB) per run.
- New setting `writeLog=false` turns the log off. When the line is missing from your ini, the log stays on.

## What's new in 1.0.3

- Works with game patch 1.0.2.x. With 1.0.2, F5 did nothing and the log showed "doCraftingMenu not found".
- Update by replacing `Scripts\SurvivorCraftingAnywhere.asi`. Keep your ini: there are no new settings.

## What's new in 1.0.2

- Works when another mod or mod loader (for example Kiln) has already hooked the same game functions. Before, F5
  could do nothing and the log said "NOT fully ready".
- The log is now written next to the ini in the `Scripts` folder, and the last 5 runs are kept. The old
  `survivor-crafting-anywhere.log` in the game folder is no longer used and can be deleted.

## What it does

Press **F5** in any of your bases to open a rescued survivor's crafting menu: the Blacksmith, Carpenter, Alchemist,
Hunter, Farmer, Collector, Bard, Fisher, Ancient Researcher and so on. You no longer need to travel to their base, or
move them and give them a bed at every base.

It is the game's own crafting menu. The tabs along the top become your survivors. Switch between them with **Q / E**
or by clicking a tab. **Esc** closes the menu, and **V** still opens your own crafting as normal. The menu opens on
the last survivor you used.

### Inside or outside a base

By default the menu only opens while you are inside a base (any base, not just the survivor's). To use it anywhere
in the world, set `allowOutsideBase=true` in `SurvivorCraftingAnywhere.ini`. Outside a base, materials come from your
backpack only.

### How crafting works

- The craft is made by the survivor at their own base, so the crafting stations they need (Forge, Smelter, ...) must
  be at **their** base. The game shows which stations are needed and whether they are found.
- Materials come from your backpack and from the chests of the base you are standing in, the same as at your own
  crafting.
- Only survivors that are rescued and assigned to a base are listed. Assistants (Rochelle Anders, Aunt Braelyn, ...)
  are not listed separately: their recipes are under their survivor's tab. The Barber is not listed, because the
  Barber changes appearance and does not craft.

## Requirements

**Ultimate ASI Loader** by ThirteenAG (x64): <https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases>

Put its dll (`dinput8.dll`, or `winmm.dll`) next to `enshrouded.exe`. Many mods use it, so you may already have it:
check for a `Scripts` folder next to `enshrouded.exe` with other `.asi` files in it.

**Or Kiln** by Frostdev: <https://www.nexusmods.com/enshrouded/mods/301>, with the Kiln download (below).

**Or ShroudForge** by bonsaibauer: <https://github.com/bonsaibauer/shroudforge>, with the ShroudForge download (below).

## Installation

1. Extract the zip into the game folder, the one with `enshrouded.exe`, so that you have:
   ```
   ...\steamapps\common\Enshrouded\Scripts\SurvivorCraftingAnywhere.asi
   ...\steamapps\common\Enshrouded\Scripts\SurvivorCraftingAnywhere.ini
   ```
2. Start the game and join or start your world.
3. Go to one of your bases and press **F5**.

Only you need it. The server or host does not need the mod (tested on a dedicated server).

### With Kiln

Extract `survivor-crafting-anywhere-kiln-1.0.5.zip` into the game folder instead, so that you have:
```
...\Enshrouded\kiln\native\SurvivorCraftingAnywhere\SurvivorCraftingAnywhere.dll
...\Enshrouded\kiln\native\SurvivorCraftingAnywhere\native.json
...\Enshrouded\kiln\native\SurvivorCraftingAnywhere\SurvivorCraftingAnywhere.ini
```
`native.json` tells Kiln to load the DLL (client side only). The ini, the log and the remembered survivor are in that
folder instead of `Scripts`. Kiln's `kiln\state\native.json` then lists `survivor-crafting-anywhere` as `loaded`.
Tested with Kiln 0.2.0-dev.32.23.

### With ShroudForge

ShroudForge replaces the Ultimate ASI Loader with its own `dinput8.dll` and `winmm.dll`, so the `Scripts` folder is
not loaded (renaming the loader does not help). Extract `survivor-crafting-anywhere-shroudforge-1.0.5.zip` into the
game folder instead, so that you have:
```
...\Enshrouded\mods\SurvivorCraftingAnywhere\SurvivorCraftingAnywhere.dll
...\Enshrouded\mods\SurvivorCraftingAnywhere\native-plugin.ini
...\Enshrouded\mods\SurvivorCraftingAnywhere\SurvivorCraftingAnywhere.ini
```
`native-plugin.ini` tells ShroudForge to load the DLL. The ini, the log and the remembered survivor are in that folder
instead of `Scripts`. If ShroudForge's DLL Manager asks you to allow `SurvivorCraftingAnywhere.dll`, allow it and
restart the game. Tested with ShroudForge 1.8.2.

### Change the key

Open `SurvivorCraftingAnywhere.ini` (in `Scripts`, `kiln\native\SurvivorCraftingAnywhere` with Kiln, or
`mods\SurvivorCraftingAnywhere` with ShroudForge) with Notepad and change the line `menuKey=F5`, for example to
`menuKey=F8`, `menuKey=Insert`, `menuKey=Num7` or `menuKey=Ctrl+K`. The full list of key names is in the file. Pick a
key the game does not already use. Restart the game after a change.

## Settings (`SurvivorCraftingAnywhere.ini`)

| Setting | Meaning |
|---|---|
| `enabled` | `true` / `false` |
| `menuKey` | key that opens / closes the menu (default `F5`) |
| `allowOutsideBase` | `true` = the menu also opens outside bases (default `false`) |
| `writeLog` | `false` = no log file (default `true`; turn it back on to report a problem) |
| `diagnostics` | `true` = write survivors, tab switches and crafts to the log |
| `dumpKey` | troubleshooting: key that writes the survivor list to the log |

## Check it worked

If F5 does nothing, open `survivor-crafting-anywhere.log` next to the ini (`Scripts`,
`kiln\native\SurvivorCraftingAnywhere` with Kiln, or `mods\SurvivorCraftingAnywhere` with ShroudForge; the last 5 runs are kept as
`.1.log` to `.5.log`). The first lines should end with
`ready (menu key F5, ...)`.

- "NOT fully ready" or "ERROR" lines mean a game update changed something and the mod needs updating.
- Survivors appear a few seconds after you join a world. Until then F5 does nothing and the log says so.
- Outside a base, F5 does nothing unless `allowOutsideBase=true` (the log says so too).
- "another copy of the mod is already running" means it is installed twice: remove one copy.

## Compatibility

Works alongside Creative Mode and Smart Workshop, and is built to work with other mods that hook the same game
functions (such as mods loaded through Kiln). Loads through the Ultimate ASI Loader, Kiln (tested with
0.2.0-dev.32.23) or ShroudForge (tested with ShroudForge 1.8.2). Another mod that also changes the main menu's top tabs may conflict.

## Uninstalling

Delete these from the `Scripts` folder (with Kiln: delete the `kiln\native\SurvivorCraftingAnywhere` folder; with
ShroudForge: delete the `mods\SurvivorCraftingAnywhere` folder):

- `SurvivorCraftingAnywhere.asi`
- `SurvivorCraftingAnywhere.ini`
- `SurvivorCraftingAnywhere-last.txt` (remembers the last survivor)
- `survivor-crafting-anywhere*.log` (logs)

The mod changes nothing in your world or character save.

## Credits

Ultimate ASI Loader by ThirteenAG: required, not included. Kiln by Frostdev and ShroudForge by bonsaibauer: optional,
not included.

---

More Enshrouded mods by MicDrop7: [Smart Workshop](https://github.com/MicDrop7/Enshrouded-Smart-Workshop) · [Quick Stack Area](https://github.com/MicDrop7/Enshrouded-Quick-Stack-Area) · [Free Skill Unlocks](https://github.com/MicDrop7/Enshrouded-Free-Skill-Unlocks) · [Skill Point Rewards](https://github.com/MicDrop7/Enshrouded-Skill-Point-Rewards) · [More Flame Altars](https://github.com/MicDrop7/Enshrouded-More-Flame-Altars) · [Move Full Chests](https://github.com/MicDrop7/Enshrouded-Move-Full-Chests).
