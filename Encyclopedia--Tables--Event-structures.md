# Event structures

An event structure is a **building or marker** a mode places. For how a marker looks, see [map structures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Map-structures). For soldiers, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units). For names, see [event actors](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event). For maps, see [map event roles](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-event-roles). For tiles, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources) and [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian). For clocks, see [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README). For life of a marker, see [event structure life](https://github.com/play-helbreath/play-helbreath/wiki/Events--Structures). For who plants a Crusade tower, see [Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor). For the Crusade marker catalogue, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures).

## Shared rules

| Rule | Value |
| --- | --- |
| Body | A live [occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) marker, or a civic HP footprint |
| Side | City **1** / **2**, or **0** for ManaStone |
| See | Commanders see every Crusade marker. Others see ManaStone as that type |
| Mode end | Structures go. Crusade zeros construct. Heldenian does not ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)) |
| Strike HP | Civic footprints start at **13**. Zero disables that hall |
| Linger | Crusade structures **3** s. Heldenian structures can linger **0** |

Towers and gates are not [dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects). Planted occupy poles are.

## Crusade structures

Action limit **5**. They stand on a constructor mark or a stock marker.

| Name | Type | HD | Role |
| --- | ---: | ---: | --- |
| `AGT-*` | **36** | **500** | Free tower |
| `CGT-*` | **37** | **500** | Free tower |
| `MS-*` | **38** | **500** | Free tower |
| `DT-*` | **39** | **500** | Free tower |
| `ESG-*` | **40** | **500** | Energy-sphere generator |
| `GMG-*` | **41** | **50000** | Grand Magic Generator |
| `ManaStone` | **42** | **50000** | Neutral marker |

Towers **36–39** cost **0** points. They must sit within **10** tiles of the construct mark. Guard towers also refuse a crowded marker and a Y of **32** or below / **783** or above.

Crusade begins with **8** ESG per capital (city hall, shop, smith, warehouse), **1** GMG per capital (`aresden` **(165, 109)**, `elvine` **(170, 120)**), **3** ManaStone on `middleland` (**418, 147**), **(112, 174)**, **(263, 305)**). `Mana-Stone = 5000` is the mana stock, not Hit Dice.

Mode end removes the buildings.

## Crusade strike buildings

Not `npc =` structures. Four civic footprints per capital. A surviving meteor hit can leave `fire2` for about **50** minutes.

| City | Halls |
| --- | --- |
| Aresden | City hall, Shop, BlackSmith, Warehouse |
| Elvine | Same four |

`arewrhus` / `elvwrhus` and farm copies are **not** on the strike list. For footprints, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources). The side that reduces the other city’s four buildings to **0** HP wins Crusade ([event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives)).

## Heldenian structures

| Name | Type | AL | HD | Role |
| --- | ---: | ---: | ---: | --- |
| `CT-*` | **87** | **5** | **800** | Fortress tower |
| `AGC-*` | **89** | **5** | **1000** | Fortress marker |
| `gate-a` / `gate-e` | **91** | **8** | **2000** | City gate. ExpDice **10000** |

`BtField` stores **92** `HeldenianTower` pads. Types **87** and **89** share them (side **1** southwest, side **2** northeast). Geography: [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian).

`GodH` names a winning zone at **(59, 72)**. On the game the auto-flag may sit at **(0, 0)** instead.

Mode cleanup removes the structures. Linger **0** is possible.

## Occupy poles

Planted **AresdenFlag** / **ElvineFlag** are [dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects) **6** / **7**. Heldenian end clears them on the fortress maps. For the bag icon, see [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items).

## Energy Sphere

`Energy-Sphere` is a pushable ball (type **35**, AL **4**), not a marker. For creation and goal tiles, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources). The game does not auto-drop one.

## What is not a structure

| Thing | Details |
| --- | --- |
| LWB / GHK / TK / BG / CP and Heldenian scrolls | [War units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units) |
| `Crops`, `Dummy` | [Event actors](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event) |
| Fire-Field tiles | [Fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields) |
| Civic hall doors | [Map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings) |

Apocalypse adds **no** extra construct name. Abaddon is a hunt / boss.
