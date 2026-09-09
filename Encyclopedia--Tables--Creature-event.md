# Event actors

This is every actor catalog name that is not a hunt row and not a resident NPC (**55** names). For structures, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For journeys, see [event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-event) and [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units). For modes, see [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README). For maps, see [map event roles](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-event-roles).

The other **60** names already have owners: **47** [creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creatures) and **13** [NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npcs). Together that is the **115**-name file.

## How to read a row

| Column | Meaning |
| --- | --- |
| Type | Appearance number |
| Side | File side. A constructor spend can overwrite **1** / **2** |
| AL | Action limit. **0** walks. **3** Dummy. **4** ball. **5** marker. **8** gate |
| Event | Which clock or menu creates it |
| Leave | How the body goes away |

File spellings stay (`ATK-Evline`). Do not invent shop English for the short Crusade codes.

## Practice and farm

Not a scheduled war.

| Name | Type | Side | AL | Event | Leave |
| --- | ---: | ---: | ---: | --- | --- |
| `Dummy` | 34 | Wild | **3** | Practice box | Linger **3** s. Refill is the box |
| `Attack-Dummy` | 34 | Wild | **0** | Practice box | Same linger. Can swing |
| `Crops` | 64 | Wild | **5** | [Farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) | Crop cap / harvest |

For tiles, see [find a creature](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-creature) and [map farms](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-farms).

## Energy Sphere

| Name | Type | Side | AL | Event | Leave |
| --- | ---: | ---: | ---: | --- | --- |
| `Energy-Sphere` | 35 | Wild | **4** | Pushable ball | Goal or event removal |

The journey is [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Events--Energy-sphere). The game does not auto-drop one.

## Crusade structures

Action limit **5**. Lifecycle: [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For the Crusade catalogue, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures).

| Name | Type | Side |
| --- | ---: | ---: |
| `AGT-Aresden` / `AGT-Elvine` | 36 | 1 / 2 |
| `CGT-Aresden` / `CGT-Elvine` | 37 | 1 / 2 |
| `MS-Aresden` / `MS-Elvine` | 38 | 1 / 2 |
| `DT-Aresden` / `DT-Elvine` | 39 | 1 / 2 |
| `ESG-Aresden` / `ESG-Elvine` | 40 | 1 / 2 |
| `GMG-Aresden` / `GMG-Elvine` | 41 | 1 / 2 |
| `ManaStone` | 42 | **0** |

## Crusade soldiers

Action limit **0**. Lifecycle: [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units).

| Name | Type | File side |
| --- | ---: | ---: |
| `LWB-Aresden` / `LWB-Elvine` | 43 | 1 / 2 |
| `GHK` | 44 | **2** |
| `GHKABS` | 45 | **2** |
| `TK` | 46 | **1** |
| `BG` | 47 | **1** |
| `CP-Aresden` / `CP-Elvine` | 51 | 1 / 2 |

## Heldenian structures

Lifecycle: [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). Maps: [Heldenian realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian).

| Name | Type | Side | AL |
| --- | ---: | ---: | ---: |
| `CT-Aresden` / `CT-Elvine` | 87 | 1 / 2 | **5** |
| `AGC-Aresden` / `AGC-Elvine` | 89 | 1 / 2 | **5** |
| `gate-a` / `gate-e` | 91 | 1 / 2 | **8** |

## Heldenian soldiers

Lifecycle: [Heldenian war actors](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-war-actors). Scrolls: [Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls).

| Scroll **e2** | Names | Type |
| ---: | --- | ---: |
| **9** | `Sor-Aresden` / `Sor-Elvine` | 82 |
| **10** | `ATK-Aresden` / `ATK-Evline` | 83 |
| **11** | `Elf-Aresden` / `Elf-Elvine` | 84 |
| **12** | `DSK-Aresden` / `DSK-Elvine` | 85 |
| **13** | `HBT-Aresden` / `HBT-Elvine` | 86 |
| **14** | `Bar-Aresden` / `Bar-Elvine` | 88 |

## Color walkers

Twelve city-sided names share HD **85** and linger **10** s. Which clock seeds them is **unknown** on this wiki. They are not hunt rows.

| Pair | Type |
| --- | ---: |
| `XB-Aresden` / `XB-Elvine` | 1 |
| `XW-Aresden` / `XW-Elvine` | 2 |
| `XY-Aresden` / `XY-Elvine` | 3 |
| `YB-Aresden` / `YB-Elvine` | 1 |
| `YW-Aresden` / `YW-Elvine` | 5 |
| `YY-Aresden` / `YY-Elvine` | 6 |

`XB` and `YB` share type **1**.

## Apocalypse

No extra catalogue name. Extra boxes are ordinary hunt rows. The marked boss after the Abaddon wipe is type **71** (Centaurus box), not a new row ([bosses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bosses)).
