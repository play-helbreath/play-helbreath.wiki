# Creature spawn placement

A newly created creature has to stand on **one tile**. This page is which tiles are legal and how that tile is chosen. What keeps a pack filled is [spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators). When a corpse is replaced is [creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn). Side is [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships). Pools are [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics). Idle walk after it stands is [creature patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol).

Names sit in the [creature and NPC index](https://github.com/play-helbreath/play-helbreath/wiki/World--Actors). Maps sit in the [map and region index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps).

## A legal tile

The candidate must pass every row.

| Rule | Helbreath |
| --- | --- |
| [Walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) ground | Walls, water, and house footprints refuse |
| Outer **20**-tile rim | Closed, even if the art looks open |
| Live [occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) | One live body. A corpse does not block |
| Temporary lock | A mineral or city flag still on the tile refuses |
| Not a teleport / stair | The empty check skips painted warps |
| Large footprint | Wyvern, Fire-Wyvern, and Abaddon need a **3**-tile body. If that footprint will not fit, the create is cancelled |

Farm-plot marks do not close a tile.

## How the first candidate is chosen

The create already knows a **kind**. That kind names a first square. Then the empty check can step to a neighbor.

| Kind | First candidate | Typical place |
| --- | --- | --- |
| Named civic NPC location (`npc =` Tom, Howard, William) | The map’s listed square, or waypoint **0** | Indoor halls. See [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs) |
| Rectangle pack | A random tile inside the generator box. Helbreath excludes the listed east and south. For how that span is written, see [random ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Random-ranges) | Farms, `default`, dungeons |
| Waypoint pack | One of up to **10** listed structures, at random | Some outdoor and event packs |
| Map-wide random | A random tile inset from the edges: about **15** in from the west/north, and well short of the east/south | City-wide or event dumps |
| [Summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) | The target square, then nearby walkable tiles | Beside the master |
| Crime **Guard** | Your tile | `aresden`, `elvine`, `default` ([criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions)) |
| Event marker | The event’s listed XY | Heldenian towers, Apocalypse, Crusade |

Map-wide random also refuses **avoid rectangles**. Those boxes keep a random dump off the city streets. Helbreath `aresden` paints **76,70–209,219**. `elvine` paints **86,67–214,213**. A rectangle pack is **not** clipped by that box; the farm and `default` Slime fields sit outside the civic core on purpose.

A create that asks to hide from players cancels if anyone stands within **7** tiles. Ordinary farm and `default` packs do **not** use that flag.

A catalogue **day-of-week** below **10** can refuse the whole create before a tile is tried ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)).

## The empty spiral

Helbreath tries **25** squares in a fixed ring: the candidate itself, then the eight neighbors, then the ring **2** tiles out. The first tile that is walkable, empty, and not a teleport wins.

If all **25** fail, the create is **cancelled**. Nothing appears. There is no event-list line.

A summon that cannot find a square still spends mana ([summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning)). A generator that fails this check does not raise its live count.

## What you see on the starting maps

`default` keeps Slime boxes south of the pad, matching the first hunt ([fight the first creature](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-combat)):

| Box (west, north – east, south) | Name |
| --- | --- |
| **100,80–109,87** | Slime |
| **105,119–119,127** | Slime |
| **118,114–130,127** | Slime |
| **86,89–97,96** | Slime |
| **61,86–71,93** | Slime |
| **68,94–76,102** | Slime |

The two farm-exit squares (**81–82,72–73** and **129–130,74–75**) marker a **Guard-Neutral**, not a pack.

`arefarm` and `elvfarm` use the same kind of boxes for Slime, Giant-Ant, and the next hunt names. Indoor shops and halls marker one named keeper each ([actors](https://github.com/play-helbreath/play-helbreath/wiki/World--Actors)). Every other map’s boxes are [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns).

A Helbreath pack does **not** always land on the same tile after a restart. The box is fixed. The square inside it is not.
