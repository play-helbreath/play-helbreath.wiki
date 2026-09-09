# Terrain and walkability

A tile is either **walkable** or it is not. For how the ground looks, see [map tiles](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Map-tiles). The map decides that before anyone stands on it. If the ground itself refuses you, that is this page. If a person or creature is already there, that is [occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) ([Occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Occupancy)). If you are dead or held, that is [walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking).

[Click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move) only chooses which neighbor to try. This page is why that neighbor can be illegal even when it looks empty.

## What the ground is

You can enter any of the eight neighbors whose **destination** is walkable. Facing does not add a one-way rule. A north wall still blocks a north step if that tile is marked closed; it does not block an east step onto open ground.

Helbreath reads the same walkable bit from the map file. Per-map counts are [map walkability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-walkability).

## What it looks like when terrain refuses

You stay on your tile, or you slide and snap back. There is no separate “hit a wall” line.

That is different from:

| You pointed at | What stopped you |
| --- | --- |
| A wall, water, or building | Terrain (this page) |
| A person, NPC, or creature | [Tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) |
| Yourself dead or held | [Walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) refusals |

## Map edge

Helbreath also treats the outer **20** tiles of a map as closed, even if the art looks open. You cannot walk off the world. The [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map) ignores clicks within about **30** of an edge for the same reason.

## Ground that is walkable but not empty

A **teleport** tile (a stair, gate, or painted warp) is walkable. Stepping on it starts a [map transition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions). It is not a wall.

**Spikes** on the ground are walkable. An accepted step can cost Hit Point (peace-mode travelers are spared in the game). They are not a collision.

**Fire**, ice-storm, poison cloud, and fishing bobbers do not close the tile.

## Temporary locks

Helbreath can close a walkable tile for a while:

- A **mineral** vein (and a city flag of the same family) locks its tile until it is gone.
- Some placed objects use the same temporary lock.

When the mineral is mined out, the tile is open again.

## Farm plots

Some outdoor tiles are marked for farming. That mark does not close the tile. You can walk across a plot. The boxes are [map farms](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-farms). Planting is [farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming).
