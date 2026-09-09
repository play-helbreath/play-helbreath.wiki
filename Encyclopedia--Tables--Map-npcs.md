# Map NPCs

This is who stands on each hosted map. Names and roles are [NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npcs). How a left-click opens Talk is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). Hunt packs and refill boxes are a later spawn item.

A civic NPC location is one body at map load. Street Guards and town folk are spot boxes that refill. Crime Guards are extra and only appear after an attack. Name to map is [find an NPC](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-npc). For map-first families, see [map residents](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-residents).

## Civic NPC locations

These maps list a named `npc =` row. All ten waypoints are the same tile, so the body stands. ShopKeeper-W and Gandlf use waypoint walk in the item listing. The other names use stay. You still see one counter.

The farm interiors use the same stand tiles as the city rooms.

| Map | Who | Stand tile |
| --- | --- | --- |
| `gshop_1` | ShopKeeper-W | **(59, 42)** |
| `gshop_1f` | ShopKeeper-W | **(59, 42)** |
| `gshop_2` | ShopKeeper-W | **(59, 42)** |
| `gshop_2f` | ShopKeeper-W | **(59, 42)** |
| `bsmith_1` | Tom | **(49, 33)** |
| `bsmith_1f` | Tom | **(49, 33)** |
| `bsmith_2` | Tom | **(49, 33)** |
| `bsmith_2f` | Tom | **(49, 33)** |
| `wrhus_1` | Howard | **(66, 38)** |
| `wrhus_1f` | Howard | **(66, 38)** |
| `arewrhus` | Howard | **(66, 38)** |
| `wrhus_2` | Howard | **(66, 38)** |
| `wrhus_2f` | Howard | **(66, 38)** |
| `elvwrhus` | Howard | **(66, 38)** |
| `wzdtwr_1` | Gandlf | **(49, 33)** |
| `wzdtwr_2` | Gandlf | **(49, 33)** |
| `cityhall_1` | William | **(45, 43)** |
| `cityhall_2` | William | **(45, 43)** |
| `gldhall_1` | Kennedy | **(42, 44)** |
| `gldhall_2` | Kennedy | **(42, 44)** |
| `CmdHall_1` | Gail | **(57, 50)** |
| `CmdHall_2` | Gail | **(57, 50)** |

What each counter opens belongs on the service pages. Finding the street door is [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings).

Churches (`cath_1`, `cath_2`) have no marker. Revival rooms and jails have none either.

## Street Guards

Five boxes on each city street. Each box may hold **2** Guards. They leave the box to hunt ([guard protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-protection)).

`default` structures one Guard-Neutral on each farm-road exit. Those boxes are **2×2**. In the game they shuffle inside the square.

| Map | Name | Box | Max |
| --- | --- | --- | --- |
| `aresden` | Guard-Aresden | **135–146, 44–55** | **2** |
| `aresden` | Guard-Aresden | **63–74, 121–131** | **2** |
| `aresden` | Guard-Aresden | **165–176, 140–151** | **2** |
| `aresden` | Guard-Aresden | **135–145, 201–210** | **2** |
| `aresden` | Guard-Aresden | **111–121, 241–250** | **2** |
| `elvine` | Guard-Elvine | **153–164, 52–63** | **2** |
| `elvine` | Guard-Elvine | **105–116, 84–95** | **2** |
| `elvine` | Guard-Elvine | **165–176, 140–151** | **2** |
| `elvine` | Guard-Elvine | **237–248, 124–135** | **2** |
| `elvine` | Guard-Elvine | **153–163, 244–255** | **2** |
| `default` | Guard-Neutral | **81–82, 72–73** | **1** |
| `default` | Guard-Neutral | **129–130, 74–75** | **1** |

A killing land on a protected player can also marker a Guard on **your** tile. That extra body is only on `aresden`, `elvine`, and `default`.

## Town folk

McGaffin, Perry, and Devlin are not civic NPC locations. Each city paints four street boxes. Talk titles are [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). In the game they wander the box.

| Map | Who | Box | Max |
| --- | --- | --- | --- |
| `aresden` | McGaffin | **142–166, 127–144** | **1** |
| `aresden` | Perry | **116–137, 166–177** | **1** |
| `aresden` | Devlin | **96–117, 181–193** | **1** |
| `aresden` | McGaffin | **150–172, 195–206** | **1** |
| `elvine` | McGaffin | **142–175, 131–149** | **1** |
| `elvine` | Perry | **216–240, 148–163** | **1** |
| `elvine` | Devlin | **192–213, 121–133** | **1** |
| `elvine` | McGaffin | **222–244, 105–117** | **1** |

No other map lists these three names.

## Maps with no resident NPC

Farms, barracks, churches, revival rooms, jails, city dungeons, hunt and unicorn fields, Middleland and its stairs, Tower of Hell, Icebound, Bleeding Island, fight zones, Heldenian war maps, and Apocalypse realms have no civic NPC location and no Guard or town-folk box.

Crops, dummies, and hunt packs are not this page. War units belong with events.
