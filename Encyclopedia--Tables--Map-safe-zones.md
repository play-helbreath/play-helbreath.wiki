# Map safe zones

This is every **no-attack** pad on the Helbreath map files. How a target is refused is [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting) and [hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility). Walls are [map walkability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-walkability). Pad-to-map is [find a safe zone](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-safe-zone).

A safe tile is not a wall. You can walk it. A swing does not injure. Offensive spells refuse if **you** stand there. Helbreath can print **This is a safe area.**

That is not town **NONPK**. A city street can still allow a land; same-city innocent targets are the hostility skip, not these pads.

## Whole interiors

These files use the **−10** sentinel. Every tile on the interior is a safe tile.

Both cities: `cityhall_*`, `gshop_*`, `gshop_*f`, `bsmith_*`, `bsmith_*f`, `wrhus_*`, `wrhus_*f`, `arewrhus`, `elvwrhus`, `wzdtwr_*`, `gldhall_*`, `CmdHall_*`, `cath_*`, `resurr1`, `resurr2`, `arejail`, `elvjail`.

Barracks are **not** in that list. They have no no-attack key.

## Street and field pads

Boxes are inclusive. Several sit on a gate or a start tile already listed on [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

### Starting pad and farms

| Map | Pad | Near |
| --- | --- | --- |
| `default` | **131–138, 35–40** | Start **(134, 37)** |
| `arefarm` | **92–98, 49–55** | North of the farm start |
| `elvfarm` | **103–109, 66–72** | North of the farm cluster |
| `bisle` | **139–152, 112–123** | Start **(144, 117)** |

### City streets

Seven pads each. They cover the two Middleland gates, a start cluster, and civic pockets. They do **not** paint the whole street safe.

| `aresden` | `elvine` |
| --- | --- |
| **22–35, 21–25** (west Middleland) | **21–33, 272–277** (west Middleland) |
| **252–266, 21–24** (east Middleland) | **248–260, 269–273** (east Middleland) |
| **136–145, 46–53** (north start) | **154–163, 54–61** (north start) |
| **64–73, 122–129** (wizard tower) | **106–115, 86–93** (church / tower) |
| **166–175, 142–149** (mid street) | **166–175, 142–149** (mid street) |
| **112–121, 242–249** (south pocket) | **238–247, 126–133** (warehouse) |
| **136–144, 201–210** (south start) | **154–163, 246–253** (south start) |

### Contested crossings

| Map | Pad | Near |
| --- | --- | --- |
| `middleland` | **99–107, 20–25** | West Elvine gate |
| `middleland` | **309–317, 20–25** | East Elvine gate |
| `middleland` | **148–156, 499–503** | West Aresden gate |
| `middleland` | **346–355, 499–503** | East Aresden gate |
| `2ndmiddle` | **115–135, 18–25** | Elvine Farm door |
| `2ndmiddle` | **130–150, 224–233** | Aresden Farm door |
| `middled1n` | **24–43, 29–45** | Elvine stair |
| `middled1n` | **174–194, 116–136** | Aresden stair |
| `middled1x` | **64–79, 75–113** | Return toward Middleland |

### Dungeons and Tower

| Map | Pad | Near |
| --- | --- | --- |
| `dglv2` | **26–36, 32–42** | Elvine-side stair |
| `dglv2` | **460–470, 453–463** | Aresden-side stair |
| `dglv2` | **206–213, 255–261** | Mid-floor stairs |
| `dglv2` | **261–266, 254–260** | Mid-floor stairs |
| `dglv3` | **183–195, 207–218** | Start / return |
| `toh1` | **141–149, 27–35** | Middleland stair |
| `toh1` | **31–39, 216–224** | West column |
| `toh1` | **213–221, 211–219** | East column |
| `toh2` | **35–43, 34–42**; **268–276, 24–32** | Up stairs |
| `toh2` | **97–105, 266–274**; **247–255, 238–246** | Down stairs |
| `toh3` | **89–97, 36–44**; **143–151, 28–36** | Both starts |

`dglv4` has no pad in the game.

### Event landings

| Map | Pad | Near |
| --- | --- | --- |
| `icebound` | **258–272, 259–263** | Arrival / Middleland door |
| `druncncity` | **104–112, 125–133** | Start **(108, 129)** |
| `inferniaA` / `inferniaB` / `procella` | **30–38, 24–32** | A start and B’s A-door. B / Procella starts sit elsewhere ([Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia)) |
| `maze` | **98–106, 26–34** | Start **(102, 30)** |
| `abaddon` | **164–172, 166–174** | Start **(168, 170)** |

`BtField`, `HRampart`, and `GodH` have **no** pad on this map.

## Maps with no no-attack key

Barracks `arebrk*` / `elvbrk*`. City dungeons `aresdend1` / `elvined1`. Hunt and unicorn fields. Fight zones **1–9**. `dglv4`. Heldenian war maps.

Those maps can still refuse targets for other reasons ([map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions)).
