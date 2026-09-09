# Find a resource

This is where you gather. For how each tool works, see [fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing), [mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining), and [farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming). Leftover structures are [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources). For map-first families, see [map resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-resources).

## I want…

| Output | Where | Details |
| --- | --- | --- |
| Ordinary **Fish** | Any water tile you can click from land | [Map fishing](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-fishing) |
| A carp / bream sprite | Six maps with `fish-point` | Same |
| **Coal**, ore, nuggets | Rock veins on five dungeon maps | [Map minerals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-minerals) |
| **Crystal** and gems | Type-cap **6** veins: `middled1x`, `dglv2` | Same |
| A farm food or herb | Farm-bit tiles on four maps | [Map farms](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-farms) |
| Energy Sphere structures | `middleland`, `fightzone5`–`8` | [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere) |
| Calendar piles | `middleland` item-event rows | [Map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources) |

Bag names from those piles are also on [find an item source](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-item).

## Fishing sprites

Only these six files grow placed fish.

| Map | Cap | What you notice |
| --- | ---: | --- |
| `arefarm`, `elvfarm` | **14** | Farm ponds |
| `aresden`, `elvine` | **25** | City canals |
| `middleland` | **20** | Mid-field water |
| `bisle` | **10** | Island shore |

Ordinary water on any other map is still **Fish**. `default` has water and no sprite list.

## Mineral veins

| Map | Cap | Kind |
| --- | ---: | --- |
| `aresdend1`, `elvined1` | **26** | Rock only |
| `middled1n` | **4** | Rock only |
| `middled1x` | **30** | Rock and gem |
| `dglv2` | **39** | Rock and gem |

No other hosted map lists `mineral-point`.

## Farm plots

| Map | Plots |
| --- | ---: |
| `arefarm` | **3315** |
| `elvfarm` | **2660** |
| `aresden` | **956** |
| `elvine` | **1148** |

City streets that carry the farm bit **are** plots in the game.

Fourteen seeds share every plot. There is no map-specific crop.

## Maps with none of these

Civic interiors, barracks, jails, hunt fields without water, Toh, Icebound, Heldenian interiors, and Apocalypse floors have no fish-point, vein, or farm bit.
