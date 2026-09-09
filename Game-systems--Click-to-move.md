# Click-to-move

**Click-to-move** is a destination, not a single step. You point at a tile. The client then issues one [walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) or [run](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) after another until you arrive, stop, or the next step cannot be taken.

One adjacent click is still just a walk. This page is the longer path. [Walk and run](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) is the first-hour version.

## How to set a destination

- **Left-click** empty ground that is more than one tile away.
- **Double-click** a tile on the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map). Tiles within about **30** of a map edge are ignored; click farther in.

A new destination **replaces** the old one. You do not queue two clicks. Each step waits for the last slide ([action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence)).

An adjacent occupied tile is not a path — that click is an [attack target](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection) or a talk, not click-to-move. Clicking a window or the HUD is not a destination.

## How the path is chosen

Neither client is a maze solver. Each step aims at the destination compass point, then tries a neighbor to the left or right if that tile is blocked or occupied.

Helbreath keeps the same “aim, then sidestep” idea. A bump can flip whether later sidesteps prefer clockwise or counter-clockwise.

Walls, water, people, and some ground objects still stop a step. [Walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) describes terrain. [Occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) describes characters occupying a tile. Click-to-move only decides **which** neighbor to try.

## Walk or run along the path

Helbreath re-reads **Shift** and **Ctrl+R** before each next step. Empty Staminar Point forces a walk. Releasing Shift (and turning run mode off) converts the rest of the path to walks without another click.

## How you stop

| Reason | What you see |
| --- | --- |
| You occupy the destination | The path ends. |
| The destination itself is unwalkable and you are next to it |  |
| The next step is blocked or occupied and no sidestep works | You stay put. |
| You die or are held | The path is cleared |
| You click a new destination | The old path is discarded |
| Helbreath **right-click** | The current command becomes a stop (it can then become another action) |

You can also click a closer empty tile to replace the destination with a short walk.

A cancelled or failed path does not pull you back to where you started. You keep every step the world already accepted.
