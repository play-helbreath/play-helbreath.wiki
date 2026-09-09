# Walking

A farther click that keeps stepping is [click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move). Holding Shift, or Helbreath **Ctrl+R**, is [running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) — same destination, a shorter slide, and **1** Staminar Point per accepted step.

## How to take one step

Left-click an **adjacent** empty tile. The character faces that compass point and, if the world accepts the step, slides onto it.

The eight neighbors, clockwise from north:

| Facing | Neighbor |
| --- | --- |
| North | The tile above |
| Northeast | Up and right |
| East | The tile to the right |
| Southeast | Down and right |
| South | The tile below |
| Southwest | Down and left |
| West | The tile to the left |
| Northwest | Up and left |

You cannot walk onto your own tile. Facing without leaving the tile is [turning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning).

## What an accepted walk looks like

The figure slides from the old tile to the new one. The slide is about **half a second** (eight frames at **70** milliseconds). Until that slide finishes, another honest walk is not sent. For exact locks, see [action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence).

The world then treats you as standing on the destination. Nearby players see you walk there. Your facing is the direction of the step.

Walk spends **0** Staminar Point. If the bar is empty you still walk; you only lose the run.

In the game, trying a walk also drops an in-progress gathering skill, even if the step is then refused. Fishing can print that it was cancelled.

## Common refusals

If the figure never slides, or slides and then snaps back, the step was not kept. Stay put and click a clear neighbor.

| Situation | What happens |
| --- | --- |
| You are dead | No step. |
| **Hold Person** or **Paralysis** | No step. |
| **Pretend-Corpse** | Helbreath stands you up as soon as you try to walk (even if the tile is blocked). |
| Wall, water, or other blocked ground | No step. See [walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) |
| A person or creature already occupies that tile | No step. See [occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) |
| You clicked a window, the HUD, or empty space that is not a neighbor | No step |
| The world has not finished entering you | The click does nothing |
| The click used a tile you are no longer on (you were already corrected) | You snap to the real tile. See [movement rejection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Movement-rejection) |
| Helbreath only: walk commands closer than about **250** milliseconds | The session is dropped as a speed hack |

Helbreath also refuses a held walk on the world.

A rejected step does not spend Staminar Point and does not change your tile.

## What a walk is not

- **Run** — faster slide, **1** Staminar Point. See [running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running).
- **Turn** — new facing, same tile.
- **Click-to-move** — a distant tile that queues many walks.
- **Attack** — an occupied neighbor is a later combat click, not a walk.

Helbreath can stop a walk with a **right-click**.
