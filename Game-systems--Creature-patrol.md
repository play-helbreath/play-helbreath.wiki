# Creature patrol

**Patrol** is the idle walk. The actor has no target yet. It picks a square, steps toward it, and does that again. Whom it may notice is [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships). How fast a step comes is **action time** ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)).

## Who walks

| Actor | Idle motion in the game |
| --- | --- |
| A **spot box** (type **1**) | A new random square **inside that box** |
| A **waypoint** row (type **2**) | A random listed waypoint |
| A map-wide **random** spawn | A new square on the map, skipping the city avoid rects |
| A **guard** post | Stays on the marker. It only leaves to hunt |
| Tom, shop keepers, dummies, crops, war structures | Stand. Action limit **2**, **3**, or **5** |
| A [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) on **hold** | Stand |
| A summon that is following | Walks the master, not a patrol target |

`default` Slime boxes wander those rectangles ([creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement)). The two Guard-Neutral exits are **2×2** boxes (**81–82, 72–73** and **129–130, 74–75**). In the game they shuffle inside that square.

## The step

Each idle tick waits the catalogue action time (plus **0–299** ms rolled at spawn). A Slime waits about **2.1** seconds. An Orc waits about **1.2**. A Skeleton waits about **0.8**.

One accepted step is one neighboring tile, the same motion players see as a [walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking). A large body (Wyvern) needs the extra empty ring ([tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy)).

| What you see | What happened |
| --- | --- |
| It keeps walking the same heading | The target is still ahead |
| It turns and picks a new heading | It arrived, sat still for **five** ticks within **two** tiles, or a blocked step rolled a **1-in-10** new target |
| It freezes in place | [Hold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) or a summon **hold** |
| Steps look slower | [Freeze](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) adds **half** the wait |

A blocked target is not a crash. The actor stays, then tries another square. The new pick follows the same rule as the first (box, waypoint, or map).

## How a target is chosen

Helbreath stores one target square. That is not the spawn tile unless the move kind is a guard post.

| Kind | Next target |
| --- | --- |
| Random area | Any tile in the stored box |
| Random waypoint | One of the row’s waypoints |
| Sequential waypoint | The next waypoint, then wrap |
| Map-wide random | A rim-inset tile that is not an avoid rect |
| Guard | The marker. No new target |
| Follow | The master’s tile, only if **three** or more tiles away |

## When patrol ends

Patrol stops as soon as the search square finds a legal hostile target. Fast names (action time under **1000** ms) take that target only one time in **three**. Slower names take it at once. The pick itself is [creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro).

Patrol also stops when the actor dies, when a summon timer ends, or when an event deletes the body.

After a fight it can **return** to this walk. Helbreath gives up a hunt after about **20** idle-hunt ticks if it is not locked on a permanent target, then walks again.
