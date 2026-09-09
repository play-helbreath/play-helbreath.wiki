# Map event roles

This is how each hosted map sits in a scheduled mode. The click path is [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README). The geography is [event realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Event-realms). Mode-to-map is [event maps](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-maps) and [find an event location](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-event). Level floors and target refuses are [map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions).

A role here is ownership: battlefield, overlay, access hall, or none. For building lifecycle, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For what the ground gains, see [event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations). For what a mode asks you to do, see [event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives). For structures that are not a mode (Energy Sphere, strike buildings), see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources).

## Crusade overlay

No extra map set. The war uses ordinary ground. For the event, see [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade).

| Map | Role |
| --- | --- |
| `middleland` | Field. ManaStone structures **(418, 147)**, **(112, 174)**, **(263, 305)**. Guild teleport / construct marks. Strategic-point weights |
| `aresden` / `elvine` | Capitals. Stock ESG / GMG. Four strike buildings each |
| `cityhall_1` / `cityhall_2` | Duty picker (**Change the part of total war.**). William teleports still work when the line is live |
| `CmdHall_1` / `CmdHall_2` | Not the Crusade picker. Gail stays Heldenian |
| Civic interiors named on a strike row | Meteor target’s hall (`cityhall_*`, `gshop_*`, `bsmith_*`, `wrhus_*`) |

Crusade and Apocalypse do not run at the same time. Locked-map time can refuse a target ([map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions)).

Strike footprints: [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources). Duty is [city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall).

## Heldenian maps

Three files set `HeldenianMap = 1`. Geography: [Heldenian realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian).

| Map | Flag | Role |
| --- | --- | --- |
| `BtField` | Also `HeldenianModeMap = 1` | Battle Field. **92** tower structures (types **87** / **89**, side **1** southwest, side **2** northeast) |
| `HRampart` | `HeldenianMap` | Rampart after a winner. Door into `GodH` |
| `GodH` | `HeldenianWinningZone = 59 72` | Fortress labelled **Gail**. Staff officer is not here. In the game the auto-flag may sit at **(0, 0)** instead |
| `CmdHall_1` / `CmdHall_2` | — | Gail teleport list while the mode (or City War) is on |

Level floor is **1**. A closed fight refuses targets. Slates print **You cannot use it right here.**

`CitizenLimit = 0` is stored. No player-visible reader is known.

## Apocalypse maps

Six files set `ApocalypseMap = 1`. Route: [Apocalypse realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse).

| Map | Extra flag | Role |
| --- | --- | --- |
| `druncncity` | — | Login / re-init dump **(108, 129)** while the mode is on |
| `inferniaA` | MobGen **1**, gate type **2** | Wipe floor. Gate **(115, 105)** → `maze` |
| `inferniaB` | MobGen **1**, gate type **2** | Wipe floor. Gate **(39, 119)** → `maze` |
| `maze` | `RecallImpossible` | Route floor. No Recall |
| `procella` | MobGen **1**, gate type **2**, no Recall | Wipe floor. Gate **59–60, 196–197** → `abaddon` |
| `abaddon` | MobGen **2**, no Recall, boss **71** in **79–136, 76–107** | End. Killing Abaddon is announced |
| `icebound` | — | Apocalypse *family* geography and the Middleland door. Not an `ApocalypseMap`. The game ships no type-1 gate toward `druncncity` |

Mode start on Infernia or Procella force-recalls and wipes extras. Gate targets are **−1, −1** (target start). Tiles: [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

`CitizenLimit = 1` is stored on the six mode maps. No player-visible reader is known.

## City War and Occupy Flag

No extra map files.

| Mode | Where it plays | Access |
| --- | --- | --- |
| City War | Heldenian targets (`BtField` / `HRampart`) | Gail while it is on |
| Occupy Flag | Fortress maps; Middleland weights | Gail **Taking Flags**. Journey: [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag) |

Bag flags are [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items).

## Fight zones

Reserved arenas, not a city war. [Fight-zone maps](https://github.com/play-helbreath/play-helbreath/wiki/World--Fight-zones).

`fightzone1`–`8` take a booked **ArenaTicket**. `fightzone9` is hosted and is not on the hall menu. `fightzone5`–`8` can also hold an Energy Sphere.

## Maps with no event ownership

The other hosted maps have no Crusade, Heldenian, or Apocalypse flag. Farms, hunt fields, dungeons, Tower of Hell, civic interiors that are not a strike hall, jails, and `default` sit here.

They can still see a Crusade notice, a locked-map refuse, or a Recall home. That is overlay traffic, not ownership.
