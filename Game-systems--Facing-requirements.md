# Facing requirements

Your figure always looks one of eight compass points. How to rotate **without** a step is [turning and facing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning). This page is what that facing does to a swing.

[Target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection) names the target tile. Facing is the compass the swing is sent on.

## A click turns you

You do **not** have to face the target before you click it.

Helbreath compute the compass from you to that tile and send the swing on that heading. The figure rotates as part of the attack. Nearby players see the new facing.

| Input | Facing used |
| --- | --- |
| Helbreath right-click empty ground | Turn only; no swing |

Space is the case that needs a prior turn. Click the neighbor and the client faces it for you.

A target on **your own tile** has no compass. Helbreath sends nothing.

Facing **0** is refused. The eight playable headings are the same as [turning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning): N, NE, E, SE, S, SW, W, NW. For the number table, see [Direction system](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Direction-system).

Bows, fists, and melee weapons all use that same auto-face on a click. There is no weapon that demands a separate turn first. How far the target may be is [attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range).

## Behind them

Helbreath treats a hit from **behind** as easier. If your facing and their facing are the **same** compass point — you are looking the way they are looking — their [defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio) for that swing is **halved**.

That is why a manual turn still matters: you can step beside someone who is looking away, then click, and the auto-face lands you on their heading.

## When facing is wrong

| What you did | Result |
| --- | --- |
| Clicked a target in another compass point | Auto-face; the swing uses the new heading |
| Clicked your own tile | No heading; no swing |
| Already facing that target | Same heading; the swing still goes |
| Illusion-Movement | The sent heading is flipped to the opposite compass. The flag is [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) |

A [peace](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) swing can still rotate you. The world will not injure until you Tab.

A target that is too far is a walk, not a facing failure. That walk also turns you toward the tile. See [attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range).

## What facing is not

- **Range** — later. Facing does not make a far target adjacent.
- **Safe-attack** — who takes damage after the target is legal.
- **A sticky aim** — the next click computes a new heading.

Turn in place when you want Space, a talk, or a rear heading without changing tiles. Click the target when you want the swing to face it for you.
