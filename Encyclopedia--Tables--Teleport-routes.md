# Teleport routes

A teleport route is one **directed edge**: origin → target, who sends you, cost, gate, and where you land. For tiles, see [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). Name-only doors sit on the [map connection graph](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections). For who opens a list, see [teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters).

## How to read an edge

| Field | Where it lives |
| --- | --- |
| Origin / target names | This page and [connections](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections) |
| Painted tiles, face, land | [Map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits) |
| Hall Gold and side | [Map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports) |
| Hall click | [Teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services) |
| Target-first | [Find a teleport route](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-teleport) |

Walk-on doors have **no** Gold fee. A missing target file, a dead body, or locked-map time can still refuse the step.

## Every family

| Kind | Count / coverage | Details |
| --- | --- | --- |
| Painted `teleport-loc` | **79** maps. **832** painted tiles. Same-map `dglv2` stairs included | [Map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits) |
| William teleport | **6** World rows. Own city only | [Teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters) |
| Gail teleport | `BtField` and `HRampart` while Heldenian or City War | [Teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters) |
| Recall / forced home | Five home lands by city and level | [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) |
| **BleedingIslandTicket** | Any map except `bisle` → `bisle` | [Special activities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-activities) |
| **ArenaTicket** | Live booking → `fightzone1`–`8` | [Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) |
| Crusade Accept | Assign-type **1** → other city’s first hunt field | [Quest accept](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept) |
| Jail / PK death | City PK / enemy-city death → `arejail` / `elvjail` | [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) |
| Jail / arena forced home | After the lock, or **2** min before the window ends | [Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |
| Apocalypse gate | `inferniaA` / `inferniaB` → `maze`; `procella` → `abaddon` | [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |
| Apocalypse login pull | Event map → `druncncity` | [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |
| Crusade guild marker | Commander tile on `middleland`. Not from `middleland` | [Guild locations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-locations) |

`fightzone9` is hosted and is **not** a target-list target.

## Non-painted edges

Every hall, ticket, Recall, and forced jump is one row on [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). That table is the landing square. Gates stay with the owners above.

William and Gail never list the other city’s lands.

## Painted edges

Every hosted map has a section on [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). The name graph (this map → those maps) is [connections](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections).

Maps with **no** painted exit:

| Map | Leave by |
| --- | --- |
| `bisle` | Recall or another target |
| `fightzone1`–`9` | Recall or forced home |
| `arejail` / `elvjail` | Forced recall after the lock |
| `BtField` | Recall, Heldenian end, or Gail elsewhere |
| `abaddon` | Event pull. Recall refused in the game |

Same-map `dglv2` stairs are edges. The connection graph omits them.

## Arrival

Target **−1, −1**, Recall, and most tickets land on a free `initial-point`. Face **1–8** is N through NW.

A yellow hall row is the confirm. Gold leaves **before** the William jump.
