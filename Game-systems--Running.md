# Running

A **run** is the same one-tile step as [walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking), sent faster. The figure uses a shorter slide. Each accepted run spends **1** [Staminar Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp) unless a firm-stamina window is active. For the bar’s maximum, see [SP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-capacity). For how the slide looks, see [movement poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Movement-poses).

[Walk and run](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) is the first-hour click. This page is activation, cost, the fall-back to a walk, and what stops a run.

## How to run

Hold **Shift** and left-click an empty tile — adjacent for one step, or farther to keep stepping.

For the leftover key list, see [keyboard controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Keyboard). Helbreath also toggles a lasting run mode with **Ctrl+R**. The event list prints **Converted to running mode.** or **Converted to walking mode.** Every later click then runs (while Staminar Point lasts) until you toggle again.

You cannot run while dead or while **Hold Person** / **Paralysis** holds you. Those refusals are the same as a walk.

## Speed

An accepted run slides in about **a third of a second** (eight frames at **42** milliseconds). A walk is about half a second (**70** milliseconds × 8). For locks, see [action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence).

The destination is still one neighboring tile. Running does not jump walls or pass through people.

## What it costs

| Situation | Staminar Point |
| --- | --- |
| Accepted run, no firm-stamina window | **−1** |
| Accepted run during a firm-stamina window | **0** |
| Walk, or a refused run | **0** |

Helbreath subtracts that point on the world. The confirm also tells the client so the long bar moves.

A firm-stamina window is a hidden countdown (at most **30** minutes) started by a few consume items. While it lasts, run steps do not drain the bar. **PowerGreenPotion** and **Songpyon** start it ([potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions)). Ordinary **BigGreenPotion** only refills Staminar Point; it does not start that window. [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger) and the **10**-second regen clock refill the bar after you walk or wait.

## When a run becomes a walk

Helbreath converts the same click to a [walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) when current Staminar Point is **0**. Releasing Shift, or turning **Ctrl+R** off, converts the **next** step of a long click to a walk. You do not need to click again.

Helbreath also disconnects a client that keeps sending run commands after Staminar Point has gone far below 0 (a speed-hack of the bar). Play honestly and the client never does that.

## What stops a run

The step uses the same tile rules as a walk. You stay put, or snap back, when the neighbor is blocked, occupied, or you are dead or held.

You stop when you reach the tile you clicked, or when the next step cannot be taken. Helbreath can also stop with a **right-click**.

A run does not spend Hit Point. Empty Staminar Point does not kill you.
