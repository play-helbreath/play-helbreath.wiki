# Map tiles

This is how to **read the ground**. For pack families, see [map visuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-visuals). For why a step is refused, see [walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability). Houses and doors sit later.

Tiles are **32×32**. About twenty fit across the playfield.

## What you are looking at

Each square has a ground picture. Some also have a prop on top (a tree, a rock, a shadow). Weather and night wash sit over that still picture.

| Cue | What it usually means |
| --- | --- |
| Dirt, grass, road, room floor | Walkable |
| Solid wall, most water, house footprint | Closed. The file bit is off |
| Water sprite **19** | Water. Most of those tiles are closed. A few shallows stay open |
| Farm dirt / crop mark | Still walkable. The plot bit does not close the tile |
| Open floor at a hall wall | Helbreath still closes the outer **20** tiles. The art can lie |
| Blank or missing floor |  |

A closed tile has **no** “hit a wall” line. You stay put, or you slide and snap back.

South paints in front of north. A south neighbor can hide your feet.

## Animated and overlaid

| Motion | Details |
| --- | --- |
| Water shimmer | This ground set |
| Night lamps / Christmas bulbs | [Lighting effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Lighting-effects) |
| Rain and snow | [Weather effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Weather-effects) |
| Fire, ice, poison, spikes | [Magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects) |

Those overlays do **not** change the walk bit.

## Families

For classic field, civic rooms, dungeon stone, snow, otherworld, and tower packs, see [map visuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-visuals). Learn the pack, not the map name: both cities share the same hall floors.
