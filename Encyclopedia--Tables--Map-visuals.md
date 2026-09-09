# Map visuals

This is how each map looks. For how to read a tile, see [map tiles](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Map-tiles). For named buildings, see [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings). Night dim is [map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night) and [lighting effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Lighting-effects). Rain and snow overlays are [weather effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Weather-effects).

A map file stores sprite numbers, not pictures. The client draws those numbers from sprite packs. The same pack family is the look you learn.

## How a map is drawn

Each tile picks a ground sprite and, if set, an object sprite (tree, prop, shadow). Water on the classic set is ground sprite **19** ([map walkability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-walkability)).

Night, Christmas bulbs, and weather sit on top of that static picture. They do not change which pack the map file named.

## Look families (79 maps)

| Look | What you see | Maps |
| --- | --- | --- |
| Classic field | Grass, dirt, water, trees | Streets, farms, hunt and unicorn fields, `middleland`, `2ndmiddle`, `default`, `bisle`, `procella`, `BtField`, `HRampart` (mixed), most arenas |
| Shared civic room | Same floor art in both cities | Halls, church, shop, smith, warehouse, wizard tower |
| Barrack / jail | Indoor later-stone rooms | `arebrk*` / `elvbrk*`, `arejail` / `elvjail` |
| Dungeon stone | Rock floors (`maptiles2`) | `aresdend1`, `elvined1`, `dglv2`–`4`, `middled1n` / `middled1x`, `resurr1` / `resurr2`, `toh2`, `fightzone5` |
| Snow field | Later ice tiles; trees still sit on top | `icebound` |
| Otherworld | One late pack per floor | `druncncity`, `inferniaA` / `B`, `maze`, `abaddon` |
| Fortress / command | Rampart and GodH packs | `CmdHall_1` / `_2`, `GodH`; `HRampart` mixes this with the field |
| Tower stone | Later tower tiles | `toh1`, `toh3` |

## Classic field

**47** maps use the early outdoor set as their main ground (`maptiles1`). Water, dirt paths, and tree objects (`Trees1`) sit on that set.

| Map | Extra you notice |
| --- | --- |
| `aresden` / `elvine` | City plan. Fountains (sprite **367**) only here: **394** / **340** tiles. Elvine has more water. |
| `arefarm` / `elvfarm` | Same family, more canal water (~**15%**). Farm interiors reuse the city shop / smith / warehouse files. |
| `huntzone1`–`4`, `areuni`, `elvuni` | Open hunt. `elvuni` is the wet unicorn field (~**24%** water). `areuni` is drier and busier with props. |
| `middleland` | Largest field. Most trees (**1262**). A few later tiles near the Tower door. |
| `2ndmiddle` | Same family; more water than the main field (~**13%**). |
| `bisle` | Island. About **43%** water. |
| `default` | Start field with a large water cut (~**24%**). |
| `procella` | Apocalypse outdoor that still uses the classic field, not an otherworld pack. |
| `BtField` | Field plus water (~**22%**) and a few fortress tiles. |
| `HRampart` | Field plus a large rampart-pack band. |

Telescope names on the cities and farms are [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings). They are labels on this picture, not a second tileset.

## Shared civic rooms

Aresden and Elvine interiors use the **same** floor art. Guild hall, command hall, church, shop, smith, warehouse (including `arewrhus` / `elvwrhus`), jail, barracks, and revival rooms are byte-identical pairs. Farm shop / smith / warehouse files match the city copies.

City hall and the wizard tower look the same too. Only a few walk-flag bits differ, not the picture.

Hall and church floors paint an indoor set (`Sinside1`) over a classic border: about **10%** of city hall, **10%** of guild hall, **9%** of church. Shop, smith, warehouse, and wizard tower add a later counter / floor pack on top of classic tiles.

Command halls do **not** use that indoor hall set. They are the rampart pack end to end.

## Dungeon stone and tower

City dungeons, the paid `dglv` stack, both Middleland entrances, both revival rooms, `toh2`, and `fightzone5` share the dungeon-stone pack.

`toh1` and `toh3` switch to a later tower pack. `toh2` stays dungeon stone.

## Otherworld and Icebound

| Map | Pack the file uses |
| --- | --- |
| `icebound` | Ice tiles (`Tile445-461`) on almost the whole field |
| `inferniaA` / `inferniaB` | Infernia pack (`Tile462-473`) |
| `maze` | Maze pack (`Tile474-478`) |
| `abaddon` | Abaddon pack (`Tile479-488`) |
| `druncncity` | Druncnian pack (`Tile489-522`), with a little Abaddon mix |

Those pack names are the Helbreath sprite-table labels. Icebound still snows on top ([map weather](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-weather)).

## Arenas

`fightzone1`, `2`, `3`, and `9` are the **same** map file. `4`–`8` each mix a different extra pack on classic ground. `5` is the dungeon-stone arena.
