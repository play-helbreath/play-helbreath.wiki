# Find an event location

This is which map a mode uses. For the click path, see [event entry](https://github.com/play-helbreath/play-helbreath/wiki/Events--Entry). For flags, see [map event roles](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-event-roles). For the event-first list, see [event maps](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-maps). For what a mode asks you to do, see [event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives). For when a mode turns on, see [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules). For how you arrive, see [find a teleport route](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-teleport).

## I want…

| Mode / need | Maps | Access | Details |
| --- | --- | --- | --- |
| Crusade field | `middleland` | Walk a city door, or William **0** Gold | [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade) |
| Crusade capitals | `aresden`, `elvine` | Walk | Same |
| Crusade duty picker | `cityhall_1`, `cityhall_2` | William **Change the part of total war.** | [City hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall) |
| Crusade strike halls | Civic interiors named on a strike row | Walk the street door | [Event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures) |
| Battle Field | `BtField` | Gail, or William **0** Gold | [Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield) |
| Rampart | `HRampart` | Gail after a winner, or City War | [Heldenian Rampart](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-rampart) |
| Fortress labelled **Gail** | `GodH` | Rampart door. Staff officer is not here | Same |
| Heldenian / City War target list | `CmdHall_1`, `CmdHall_2` | Gail **Teleport to Battle Field** | [Heldenian Gail](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-gail) |
| Apocalypse dump | `druncncity` | Open gate, or login / re-init while the mode is on | [Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity) |
| Infernia wipe floors | `inferniaA`, `inferniaB` | Gates and Infernia doors | [Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia) |
| Procella wipe floor | `procella` | Maze door, then wipe corners | [Procella](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-procella) |
| Maze | `maze` | Infernia wipe gates, then Procella door | [Maze](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-maze) |
| Abaddon | `abaddon` | Procella wipe corners | [Apocalypse realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |
| Icebound door | `icebound` | `middleland` painted door | [Icebound](https://github.com/play-helbreath/play-helbreath/wiki/World--Icebound) |
| Occupy Flag | Fortress maps; Middleland weights | Gail **Taking Flags** | [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag) |
| Energy Sphere structures | `middleland`, `fightzone5`–`8` | Push the ball | [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere) |
| A booked arena | `fightzone1`–`8` | Hall booking, then **ArenaTicket** | [Fight-zone maps](https://github.com/play-helbreath/play-helbreath/wiki/World--Fight-zones) |

`fightzone9` is hosted and is not on the hall menu.

Crusade and Apocalypse do not run at the same time.

## Crusade overlay

No extra map set. ManaStone structures, guild marks, and strategic-point weights sit on `middleland`. Stock ESG / GMG and four strike buildings sit on each capital. For the painted commander map, see [Crusade map status](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-map-status). Command hall is **not** the Crusade picker.

## Heldenian maps

Three files set `HeldenianMap`. Level floor is **1**. A closed fight refuses targets. Slates print **You cannot use it right here.**

`GodH` winning zone is **(59, 72)**. In the game the auto-flag may sit at **(0, 0)** instead.

City War reuses the same targets. It does not add a map.

## Apocalypse maps

Six files set `ApocalypseMap`. `icebound` is family geography and the Middleland door. It is **not** an `ApocalypseMap`. The game ships no type-1 gate toward `druncncity`.

`maze`, `procella`, and `abaddon` refuse Recall: **You can not recall in this map.**

## Maps with no event ownership

Farms, hunt fields, dungeons, Tower of Hell, civic interiors that are not a strike hall, jails, and `default` have no Crusade, Heldenian, or Apocalypse flag. They can still see a notice, a locked-map refuse, or a Recall home.
