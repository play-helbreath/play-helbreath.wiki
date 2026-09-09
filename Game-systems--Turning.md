# Turning and facing

Your character always faces one of eight compass points. The figure’s feet and body show which one. [Walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) and [running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) already turn you toward the tile you step onto. This page is a facing change **without** leaving the tile. For how the stand rotates, see [movement poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Movement-poses).

The first-hour click is [turn and face](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#turn-face). For the eight numbers, see [Direction system](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Direction-system).

## The eight facings

North, northeast, east, southeast, south, southwest, west, northwest. There is no “unfaced” standing pose in play. Facing **0** is refused.

## Why it matters

- A **click** swing [faces the target for you](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements).
- Talking to someone beside you, using some skills, and a rear hit use that same facing.
- Other players see the direction you last confirmed.

Turn in place when you want Space, a talk, or their heading without leaving the tile. Click the target when you want the swing to rotate you.

## How to turn in place

Helbreath: **right-click** empty ground in the direction you want. The client sends a stop that carries the new facing. You stay on the same tile. Nearby players see you rotate. Clicking a tile you already face does nothing.

- Hold **Ctrl** and **left-click** a tile in that direction (any distance).
- Or **right-click** an **adjacent** empty tile.
- Or **Ctrl** plus **Alt** plus a direction key.

Other players still see the last server facing until you walk or run.

## Timing and look

The standing figure rotates. There is no walk slide. Helbreath waits for the world to confirm the stop before it will accept another command. That confirm is immediate; you do not wait a half-second. For shared locks, see [action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence).

## What a turn also does

| Situation | Helbreath |
| --- | --- |
| Dead | No turn |
| **Hold Person** / **Paralysis** | The right-click turn still lands |
| **Pretend-Corpse** or gathering | The turn stands you up / cancels the skill |
| Same facing already | Nothing sent |

A turn does not spend [Staminar Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp) and does not change your tile.

## What a turn is not

- **Walk / run** — you leave the tile.
- **Pan** — the camera moves; your facing does not.
- **Attack** — an occupied neighbor is a combat click. Facing for that swing is [facing requirements](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements).
