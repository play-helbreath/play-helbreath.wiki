# Movement rejection and correction

The world, not the click, decides where you stand. The client often starts the slide first. If the world says no, you are put back on the **authoritative** tile. That snap is a correction, not a second step.

Why the step was illegal is on [walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking), [walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability), and [occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) ([Occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Occupancy)). This page is what you see and how to recover.

## What a correction looks like

- The figure starts to slide, then pops back to the old tile.
- Or it never slides, and you are still where you were.

- Nearby players never see you occupy the refused tile.

A refused step spends **0** Staminar Point. [Click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move) keeps every step that already confirmed. Only the refused neighbor is undone.

Helbreath also marks you “move blocked” after a refuse so a burst of follow-up clicks is not treated as a speed hack. For that stamp, see [action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence).

## Common snaps

| What you tried | Typical correction |
| --- | --- |
| Wall, water, closed ground | Back to the last confirmed tile |
| Someone already on that neighbor | Same snap. They keep the square |
| You clicked from a tile you no longer occupy (an older click was already refused) | Helbreath may ignore a stale walk without a new snap |
| Dead, held, or not finished entering | No travel. |
| Invalid facing | No travel. You stay on the confirmed tile |

Helbreath does the same kind of local start and waits for confirm. Either way, **the last confirmed tile is truth**.

## Interrupted paths

A long click issues the next walk only after the last slide is done. If that next step is refused:

- Helbreath stops or sidesteps using its own blocked-neighbor memory. A right-click stops the path at once.

A new destination discards the old path. Death or hold clears it.

## How to recover

1. Look at your feet. That tile is where the world has you.
2. Click a **clear adjacent** neighbor, or a new far tile.
3. If the figure keeps snapping, you are still held, still dead, or still clicking a closed or occupied square.
4. Do not mash. Helbreath can drop a session that sends walks closer than about **250** milliseconds.

If other players see you in a different place than you do, take one honest step or wait for the next confirm. Do not treat a stuck slide as your real position.
