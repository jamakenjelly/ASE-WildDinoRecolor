# ASE-WildDinoRecolor

Recolors wild dino spawns using only valid ARK Color IDs (skips the 101-200 gap that renders black/invisible). Every region gets its own random pick by default; LevelColorOverrides can force one flat color across the whole dino for a level range instead (e.g. all wild level 145+ glow gold).

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Enabled`: Master on/off switch.
- `DebugMode`: Logs species, level, and the color(s) chosen for every wild spawn this plugin recolors. Off by default - a busy server spawns wild dinos constantly, so only turn this on while testing.
- `RandomizeDefault`: When true, any wild dino that doesn't match a LevelColorOverrides band below gets each of its 6 color regions independently randomized from the Colors list. Set false to only ever apply LevelColorOverrides (and leave...
- `Blacklist`: Species (substring match against the dino's full class name) that are never touched by this plugin at all - not randomized, not eligible for a LevelColorOverrides band either, no SpeciesOverrides lookup either. They...
- `LevelColorOverrides`: Forces ONE flat color across all 6 regions for any wild dino whose level falls in [MinLevel, MaxLevel] - useful as an at-a-glance rarity marker (e.g. every wild level 145+ dino glows the same color). Checked in...
- `SpeciesOverrides`: Per-species tweaks (substring match, first match wins), applied on top of everything above rather than instead of it: SkipRegions - regions (0-5, Body/Face/Side/Legs/Top/Under) this plugin never touches for this...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/WildDinoRecolor/` and run `plugins.load WildDinoRecolor` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
