# Visibility

Characters, creatures, items, and objects become visible according to distance and visibility effects.

Same [map](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Coordinate-system) only. A matching **(X, Y)** on another map is not here.

## The live box

Inclusive on both axes:

**|ΔX| ≤ 10** **and** **|ΔY| ≤ 8**

That is **21** tiles east–west and **17** north–south, centered on **your** tile.

| Target from you | In the window? |
| --- | --- |
| (10, 8) | Yes. Both axes pass |
| (11, 0) | No |
| (0, 9) | No |
| (10, 9) | No |

Walls do **not** clip this box. They block [steps](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability), not “is that tile in range.”

## First land

The first dump is **not** the full live box. It is **21 × 16** starting at **(X − 10, Y − 7)**:

| Axis | First-land tiles |
| --- | --- |
| X | **X − 10** through **X + 10** |
| Y | **Y − 7** through **Y + 8** |

The live row **eight** tiles north of you (**Y − 8**) is missing until a step or their motion fills it.

A [map transition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions) rebuilds this dump on the new tile.

## Appear, update, vanish

| Event | What you get |
| --- | --- |
| They enter the live box | They **pop** in, already facing. No off-screen slide |
| They walk, run, turn, or swing while inside | The figure **updates** |
| They leave the box, log out, or change maps | They **vanish**. No slide off the edge |
| You walk | The same adds and drops happen around **you** |
| A pile or field object is created or removed in the box | That object appears or disappears |

Walk, run, dying, and log events also reach one extra tile (**± 11** by **± 9**) so the person you just left still receives the leave.

People already inside the inner **± 9** by **± 7** get a short pose update. The rim of the live box gets a full name-and-gear snapshot. That is why a figure at the edge appears complete.

## Hidden while in range

The window can still hold a body you cannot point at.

| State | What you see |
| --- | --- |
| [Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) | **You** and a **same-city** citizen see a ghost. Anyone else sees **no** body, including a traveler or a [Criminal](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules) viewer |
| [Observer](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) | No body and no tile. GM watch only |
| [Detect-Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Target-shapes) | Clears the hide in its box. It does **not** grow this window |
| [Illusion](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) | Still a body. The face is wrong |
| Dead owner / [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) | Still in the window if the tile is |

A swing, a cast, Detect, Cancellation, or the **60** s timer ends invisibility. For the flag’s life, see [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects).

[Pan the view](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#pan-view) does **not** move this window. You still only receive people around **your** tile. Helbreath observer panning can ask for a shifted dump (same **− 10 / − 7** origin). Ordinary play does not.

## What else uses the box

| Thing | Window |
| --- | --- |
| Other players and NPCs | Live **10 × 8** |
| Ground piles, minerals, flags, fire | Same **10 × 8** |
| Spell target clicks | The see box. No extra king-move range |
| [Local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat) | Tighter Helbreath **9 × 6**. Seeing is not hearing |

## Related reading

[world viewport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Viewport) · [Distance](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Distance) · [Range boundaries](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Range-boundaries) · [nearby objects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility)
