# NPC locations

This is every **occurrence** of a resident NPC. For identity, see [NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npcs). For tiles, see [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs). For name-first walk-up, see [find an NPC](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-npc).

## Civic NPC locations

**22** interiors. One body each. Farm rooms use the **same** stand tile as the city room. They do not wander off the counter.

| Who | Maps | Tile | Copies |
| --- | --- | ---: | ---: |
| `ShopKeeper-W` | `gshop_1`, `gshop_1f`, `gshop_2`, `gshop_2f` | **(59, 42)** | **4** |
| `Tom` | `bsmith_1`, `bsmith_1f`, `bsmith_2`, `bsmith_2f` | **(49, 33)** | **4** |
| `Howard` | `wrhus_1`, `wrhus_1f`, `arewrhus`, `wrhus_2`, `wrhus_2f`, `elvwrhus` | **(66, 38)** | **6** |
| `Gandlf` | `wzdtwr_1`, `wzdtwr_2` | **(49, 33)** | **2** |
| `William` | `cityhall_1`, `cityhall_2` | **(45, 43)** | **2** |
| `Kennedy` | `gldhall_1`, `gldhall_2` | **(42, 44)** | **2** |
| `Gail` | `CmdHall_1`, `CmdHall_2` | **(57, 50)** | **2** |

Churches, jails, barracks, and revival rooms have **no** marker. There is no priest body.

## Street boxes

These refill. In the game the body can walk the box.

| Who | Maps | Boxes | Max each |
| --- | --- | ---: | ---: |
| `Guard-Aresden` | `aresden` | **5** | **2** |
| `Guard-Elvine` | `elvine` | **5** | **2** |
| `Guard-Neutral` | `default` | **2** (farm-road exits) | **1** |
| `McGaffin` | `aresden`, `elvine` | **2** per city | **1** |
| `Perry` | `aresden`, `elvine` | **1** per city | **1** |
| `Devlin` | `aresden`, `elvine` | **1** per city | **1** |

For exact rectangles, see [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs).

## Conditional

A killing land on a protected player can marker a city Guard on **your** tile on `aresden`, `elvine`, or `default`. That extra body is not a hall marker and does not refill as a spot row.

No other hosted map lists these **13** names.
