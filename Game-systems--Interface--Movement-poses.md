# Movement poses

This is how a **body moves** on the playfield. For how you click a step, see [walk and run](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run). For the player stack, see [character sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-sprites).

Swing, hit, and death frames sit later. This page is travel.

## What you are looking at

Eight facings. The feet show which one. There is no unfaced stand.

| Pose | What you see |
| --- | --- |
| Stand (peace) | Idle body. Weapon put away |
| Stand (attack) | Idle body. Weapon and shield out |
| Walk | Eight-frame slide. About **half a second** (**70** ms each) |
| Run | The same eight frames, faster. About **a third of a second** (**43** ms per frame). |
| Turn | The stand pose on a new facing. No slide |
| Stop | Last walk or run frame, then stand on that tile |
| Pickup bend | Three frames down and up. Helbreath only, on your own tile |

A long click is many walks or runs ([click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move)). Each step is its own slide.

## Players

Peace and attack change the stand and the walk. Run uses one travel set either way.

The slide starts toward the old tile and finishes on the target. Nearby people see the same facing and the same slide.

Turn in place does not leave the tile ([turning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning)).

## Creatures

Hunt bodies walk and run with their own frame sets. Town keepers only stand and face ([creature sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Creature-sprites)).

## Interrupt and refuse

A new accepted motion replaces the current slide. Helbreath **right-click** can stop a long path.

If the figure never slides, the step was refused ([walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking)). Dead, hold, a wall, or a full tile leave you on the stand pose.

**Pretend-Corpse** is not a walk. Helbreath stands you up when you try to step.
