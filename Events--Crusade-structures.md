# Crusade structures

This is the **Crusade marker catalogue**. For shared marker life, see [event structure life](https://github.com/play-helbreath/play-helbreath/wiki/Events--Structures). For types and Hit Dice, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For who plants a tower, see [Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor). For the budget, see [Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points). For hall footprints, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources). For walkers, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units).

## Families

| Family | How it appears |
| --- | --- |
| Constructor structures | Duty **2**, near the construct mark, cost **0** |
| Initial structures | Placed when Crusade begins |
| Strike halls | Always on the street. Meteor HP starts at **13** |

You cannot plant ESG, GMG, or ManaStone. Initial structures are not rebuilt during a event.

## Constructor structures

A new marker is **unbuilt**. It does not collect, detect, or shoot until a constructor finishes it with a **PickAxe**. Appearance steps twice, then it is complete.

| Button | File | HD | Once built |
| --- | --- | ---: | --- |
| **Mana Collector** | `MS-*` | **500** | Takes mana. Nearby same-city players can get MP ticks |
| **Detector** | `DT-*` | **500** | Strips invis from the other city in a **21×21** window |
| **Arrow Guard Tower** | `AGT-*` | **500** | Shoots arrows |
| **Cannon Guard Tower** | `CGT-*` | **500** | Fires a cannon shot |

For place rules, see [Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor): `middleland` / `aresden` / `elvine`, **10** tiles of the mark, guild cap **10**, tower spacing **2**, no Y **≤ 32** or **≥ 783**, no indoor fixed-day.

These structures are ordinary targets. Same-side swings can wreck them, built or not. Target pays construct points ([Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points)). Finish pays war contribution only.

Commanders see these structures on the overlay ([Crusade map status](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-map-status)). ESG and GMG do not appear there.

Mode end deletes them after **3** s linger ([event cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Cleanup)).

## Initial structures

| English | File | HD | Where | What it does |
| --- | --- | ---: | --- | --- |
| Energy Shield Generator | `ESG-*` | **500** | Eight per capital, two at each strike hall | Shields that hall from meteor |
| Grand Magic Generator | `GMG-*` | **50000** | One per capital | Fires Grand Magic when charged |
| ManaStone | `ManaStone` | **50000** | Three on `middleland` | Neutral mana marker |

`Mana-Stone = 5000` is not Hit Dice. It is unused in the game.

### Energy Shield Generator

Pairs sit at City hall, Shop, BlackSmith, and Warehouse.

| City | Hall | Tiles |
| --- | --- | --- |
| Aresden | City hall | **(145, 128)** **(152, 124)** |
| Aresden | Warehouse | **(99, 183)** **(109, 186)** |
| Aresden | Shop | **(124, 168)** **(134, 165)** |
| Aresden | BlackSmith | **(171, 197)** **(156, 203)** |
| Elvine | City hall | **(144, 131)** **(152, 126)** |
| Elvine | Warehouse | **(196, 128)** **(205, 130)** |
| Elvine | Shop | **(224, 153)** **(234, 149)** |
| Elvine | BlackSmith | **(241, 110)** **(230, 115)** |

A meteor looks in **21×21** around that hall’s footprint:

| ESG in the window | Hall HP |
| --- | --- |
| **2** or more | No loss |
| **1** | **−1** |
| **0** | **−2** |

Same-side and traveler swings do not drop ESG. Enemy swings can. Killing it does not win Crusade.

### Grand Magic Generator

| City | Tile |
| --- | --- |
| Aresden | **(165, 109)** |
| Elvine | **(170, 120)** |

Same-side and traveler swings do not drop GMG. Destroying the enemy GMG stops further meteors from that city. It does **not** win the war. Stock GMGs are not rebuilt.

For how a charge fires, see [Crusade Grand Magic](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-grand-magic). For the warning, see [Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor).

### ManaStone

All three listed sites spawn in the game:

| Map | Tile |
| --- | --- |
| `middleland` | **(418, 147)** |
| `middleland` | **(112, 174)** |
| `middleland` | **(263, 305)** |

Side is **0**. Commanders see it on the overlay. Other players mainly see this type. For how mana moves, see [Crusade collected mana](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-mana).

## Strike halls

Not `npc =` structures. Four civic footprints per capital. They take meteor HP only. Players cannot swing them down.

| City | Halls |
| --- | --- |
| Aresden | City hall, Shop, BlackSmith, Warehouse |
| Elvine | Same four |

`arewrhus` / `elvwrhus` and farm copies are **not** on the list. For street tiles, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources).

A footprint starts at **13**. **0** disables that hall. A surviving hit can leave `fire2` for about **50** minutes ([Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor)). The side that takes the other city’s four to **0** wins ([event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives)).

Help’s “normal users can’t destroy the buildings” is these halls, not ESG or a tower.
