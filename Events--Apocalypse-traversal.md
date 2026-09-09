# Apocalypse gate traversal

This is **how you cross an open gate**. For when it opens, see [opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates). For when it closes, see [closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close). Painted doors sit on the floor pages. For the silent home target, see [Apocalypse forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-recall).

## Who may walk

No duty and no city check. Travelers, hunters, and criminals have no extra refuse ([event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility)).

The event must be **on**. That file’s wipe flag must be **on**. You must stand on an exact walk tile when the **3** s loop checks.

A dead body does **not** walk. Stand first ([map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions)).

There is **no** facing test and **no** Gold charge.

## What does not walk

| Case | What happens |
| --- | --- |
| Off the named corners | You stay. No refuse line |
| Gate not yet open | You stay |
| event just ended | The next **3** s check does not send you |
| Translucent sprite only | The mark is **not** the walk |
| Type-**1** Icebound | Never armed in the game |
| `maze` / `druncncity` / `abaddon` | No type-**2** walk out |

A leftover mark on an Infernia A↔B door or on Abaddon **(167, 169)** does **not** teleport.

## Followers

A Summon-Creature or OgrePotion body does **not** take the gate. The master leaves. The follower stops following and wanders until its timer ([summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning)).

The Tutelary Angel follower is a worn sprite, not a second target ([Heldenian Tutelary Angel](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-angel)).

Party members walk only if they also stand on a walk tile.

## Where you land

Target **−1, −1** is that map’s start.

| From | Lands |
| --- | --- |
| Infernia A **(115, 105)** | `maze` **(102, 30)** |
| Infernia B **(39, 119)** | Same |
| Procella **(59, 196)** or **(60, 197)** | `abaddon` **(168, 170)** |

A trade in flight is cancelled when the target fires.

## Painted doors

Those are ordinary `teleport-loc`. They are **not** these gates. They walk whether the event is on or off, and they still refuse a dead body.

The Infernia ↔ Infernia and Maze → Procella / Procella → Infernia B doors are that kind.

## Return paths

| Path | When |
| --- | --- |
| Painted Infernia / Maze doors | Always, if you can reach the tile |
| Recall | Works on Druncnian City and Infernia. Refused on Maze / Procella / Abaddon while the event is on |
| Login / re-init | Dumps `druncncity` while the event is on |
| Silent off-mode dump | Later Apocalypse recall |

There is **no** painted door onto Abaddon and **no** painted door back from Abaddon.
