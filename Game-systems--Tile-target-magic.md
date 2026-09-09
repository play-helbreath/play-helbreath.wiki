# Tile-target magic

A target whose **effect is the tile**, not who stands on it. Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). Who a live occupant is belongs to [actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic). What food the pile is, and how much it feeds, is [Create-Food](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Create-food).

## How you target a tile

Left-click empty ground, or a figure whose square you mean. The target is always that **tile**. There is no separate “place here” confirm.

A waiting spell still steals the click. A pile on the square does not turn the click into a [pickup](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up).

Reach is the same [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window as every other target. There is no extra king-move range.

## When the ground will take it

Placement names (Create-Food is the one you have in Circle One) ask whether the target is [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability).

| Target | Helbreath |
| --- | --- |
| Open dirt, road, town floor, farm plot, teleport stair | The pile lands |
| Wall, water, building footprint | Mana gone. No pile |
| Outer **20**-tile map rim | Treated as closed. Mana gone. No pile |
| A [mineral](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) (or similar temporary lock) | Closed until it is gone. Mana gone. No pile |
| Fire, ice-storm, poison cloud, spikes | Still walkable. The pile can land |
| A [live occupant](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) or a corpse | The pile still lands under them |
| A ground pile already there | A new pile is added (up to **12**; a 13th deletes the oldest) |

Create-Food is a utility name. You may target it while you stand on the `default` pad. Offensive names still refuse from that tile ([spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting)).

A target off this map is ignored before spend ([spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting)). An **on-map** unwalkable target is a land: mana leaves, nothing appears.

## What you see

A legal target shows a ground sprite. Nearby clients get the same drop notice as any other pile.

A refused target is **silent**. There is no “cannot place” line.
