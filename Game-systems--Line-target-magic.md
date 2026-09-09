# Line-target magic

A target that walks a **bolt** from you toward a clicked tile. Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). Who a splash skips is [actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic). Damage numbers are later. Freeze on Blizzard is later.

## Names

**Lightning-Bolt**, **Bloody-Shock-Wave**, **Blizzard**, and **Earth-Shock-Wave**.

Click a figure or empty ground. That tile is the target. The line is from **your** tile toward that target. Facing does not steer it.

## The walk

The bolt does **not** start on your square. It starts **two** steps along the path, then walks up to **eight** steps (the world counts 2 through 9).

Each step is one tile closer to the target. At that tile it hits a **plus**: the step and the four neighbors (east, west, north, south). It is not a one-tile needle.

The walk **stops** when a step is on the target or in a king-move of it (one tile away, including a diagonal). Walls do **not** clip the walk. An occupant behind a wall is still hit if their tile is on a plus.

Then the target also opens its catalogue box ([rectangle-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rectangle-target-magic)):

| Name | Target box |
| --- | --- |
| Lightning-Bolt, Bloody-Shock-Wave, Earth-Shock-Wave | **5 × 5** (pair 2 and 2) |
| Blizzard | **7 × 7** (pair 3 and 3) |

The target occupant can take the target hit on top of any plus or box that already included that tile. Earth-Shock-Wave also drains Staminar Point on those visits.

## Who is on the line

Every **live** occupant on a plus or in the target box can be touched. In the game a [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) that still has Hit Point **is** hit.

You can stand in the target box. Party and [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) skips still apply.

An empty line still spends mana ([mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs)).
