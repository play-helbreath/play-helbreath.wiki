# Map other resources

This is what a map still hosts after fishing, mining, and farming. How you play each activity stays on its owner page.

Four leftover families sit in map-info.

| Family | Maps | Details |
| --- | --- | --- |
| Energy Sphere structures | `middleland`, `fightzone5`–`8` | [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Events--Energy-sphere) |
| Strike-point buildings | `aresden`, `elvine` | [Event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures) |
| Item-event rows | `middleland` | This page |
| Strategic-point tiles | `middleland` | [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag); [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |

The other **72** hosted maps have none of these rows.

## Energy Sphere structures

A map that lists a creation marker and two goal structures can hold the ball. No file sets `energy-sphere-auto-creation`, so a stock game server never marks a map for auto-drop. The game also never calls the create timer.

| Map | Drop | First goal | Second goal |
| --- | --- | --- | --- |
| `middleland` | **(161, 219)** | **(237, 182)** Aresden | **(179, 284)** Elvine |
| `fightzone5` | **(66, 37)** | **(43, 29)** | **(76, 54)** |
| `fightzone6` | **(58, 45)** | **(34, 60)** | **(80, 30)** |
| `fightzone7` | **(56, 43)** | **(41, 60)** | **(72, 27)** |
| `fightzone8` | **(59, 45)** | **(57, 30)** | **(59, 60)** |

A score is a **1**-tile square around a goal marker. Only Middleland moves [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution).

## Strike-point buildings

Crusade meteors hit these civic footprints. They are not hunt packs and not `npc =` structures. Each building starts at **13** HP. A surviving hit can leave fire on one of that row’s effect tiles for about **50** minutes. For the Crusade marker catalogue, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures).

The related interior is the hall that building opens ([map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings)).

### `aresden`

| # | Footprint | Interior |
| --- | --- | --- |
| **1** | **(147, 124)** | `cityhall_1` |
| **2** | **(130, 164)** | `gshop_1` |
| **3** | **(166, 198)** | `bsmith_1` |
| **4** | **(107, 183)** | `wrhus_1` |

Effect tiles: **(139, 106) (130, 110) (139, 112) (147, 114) (131, 120)**; **(127, 154) (123, 156) (132, 159) (125, 161) (120, 162)**; **(162, 188) (167, 189) (157, 191) (161, 194) (155, 197)**; **(102, 168) (112, 173) (101, 174) (108, 175) (101, 179)**.

### `elvine`

| # | Footprint | Interior |
| --- | --- | --- |
| **1** | **(148, 128)** | `cityhall_2` |
| **2** | **(229, 150)** | `gshop_2` |
| **3** | **(239, 110)** | `bsmith_2` |
| **4** | **(204, 127)** | `wrhus_2` |

Effect tiles: **(140, 110) (131, 114) (140, 116) (148, 118) (132, 124)**; **(226, 140) (222, 142) (231, 145) (224, 147) (219, 148)**; **(235, 100) (240, 101) (230, 103) (234, 106) (228, 109)**; **(199, 112) (209, 117) (198, 118) (199, 119) (198, 123)**.

Farm copies of Shop, Smith, and Warehouse are not on this list. `arewrhus` / `elvwrhus` are not either.

The side that reduces the other city’s four buildings to **0** HP wins Crusade ([event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives)).

## Item-event rows

Only `middleland` lists them (**24** rows). A kill on that field, on the matching calendar day, can add one extra pile from the named pack.

The file writes Korean names. The English item table uses **Songpyon**, **BeefRibSet**, and **Wine**. Those strings do not match, so a stock English world does not create the pile.

| Days | File name | Catalogue name | Daily cap | Pack |
| --- | --- | --- | ---: | --- |
| Sept **8–15** | 송편 | **Songpyon** | **200** | WereWolf, Cyclops, Stalker, Zombie |
| Sept **8–15** | 갈비세트 | **BeefRibSet** | **50** | WereWolf, Cyclops, Stalker, **Orge** |
| Sept **8–15** | 술 | **Wine** | **20** | WereWolf, Cyclops, Stalker, **Orge** |

Type is **0** on every row: the named pile is meant to come from this calendar, not ordinary loot. Because the names do not match, that exclude also does not fire on the English rows.

Index **10** is unused. Helbreath walks the first **24** list slots, not the printed index, so the last two **Wine** days sit past that walk.

The extra roll is rare. Evening hours skip one of the tighter gates. For exact dice, see [drop probabilities](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Drop-probabilities).

Kills off `middleland` never see these rows.

## Strategic-point tiles

Three Middleland tiles weight Occupy Flag score ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag); [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring)). They do not score Crusade ([Crusade strategic flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-flags)). They are not legal plant tiles in the game. Gail flags still target only where Heldenian allows ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag)).

| # | Tile | Weight |
| --- | --- | ---: |
| **1** | **(176, 224)** | **2** |
| **2** | **(456, 213)** | **1** |
| **3** | **(275, 286)** | **1** |

Side starts at **0** (neutral). `2ndmiddle` repeats the same three rows as comments. They are not live.

Heldenian can also plant flags on fortress maps. Those maps have no `strategic-point` row.
