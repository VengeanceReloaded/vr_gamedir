# Vengeance: Reloaded, game data for the 1.13 port

# 🚧 WORK IN PROGRESS 🚧

This branch holds the data of Vengeance: Reloaded, a total conversion of Jagged Alliance 2, for its port to current
JA2 1.13: maps, character scripts, texts, tables, pictures and sounds. The code is the `vengeance` branch of
V:R's fork of 1.13's source.

**This branch does not suit the old Vengeance: Reloaded executable.** Characters have new numbers, and their voices,
faces and scripts moved with them. For the 2014 version use the `master` branch.

The game also needs the retail Jagged Alliance 2 and 1.13's own data: copy this branch over a 1.13 game folder
(retail `Data`, 1.13's `Base` and `Data-1.13`) together with the executable built from the code.
`vfs_config.Vengeance.ini` lists the layers in the order the game reads them. The display wrapper (`ddraw.dll`,
`ddraw.ini`, `Shaders`) is 1.13's: the game starts as a borderless full-screen window, Alt+Enter switches to a
window, or set `fullscreen=false` in `ddraw.ini`. Playable packages will come as releases.

| Folder | Holds |
|---|---|
| `Data-Vengeance` | Scripts, tables, texts, faces, voices |
| `Data-Maps-Tiles` | Maps and tilesets |
| `Data-AIMv53` | Weapons and items |
| `Data-UI`, `Data-Weapon-Sounds`, `Data-Voice-Taunts`, `Data-Music` | Interface, sounds, shouts, music |
| `VR-Docs` | Changelogs of the earlier versions, notes on the merged mods, the starting gear editor |
