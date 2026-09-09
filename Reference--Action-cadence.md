# Action cadence

Action cadence determines when your character can begin another movement, pickup, or interaction. For the world clock, see [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence). For a swing wait, see [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attack-cadence). For spell waits, see [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays). For skill waits, see [skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays).

Clicks during a lock are **ignored**, not queued.

## One command

You have one local command. A second walk, pickup, turn, or swing must wait until the current animation ends and earlier actions have been acknowledged.

| In flight | What you see |
| ---: | --- |
| **5** | **Network Traffic/Lag. Please wait a moment!** |
| **6** | Nothing new is sent |

A door waits until that count is **0**.

## Minimum animation times

| Action | Wait |
| --- | --- |
| [Walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) | **8 × 70** ms (**560** ms) |
| [Run](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) | **8 × 42** ms (**336** ms) |
| [Turn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning) / stop | Wait for confirmation; no sliding animation |
| [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) | **4 × 150** ms (**600** ms) |
| Use / give / drop / talk | Wait for the current movement or action to finish |
| [Skill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution) start | Stop moving and finish any other skill |

## What steals the next click

| Event | Result |
| --- | --- |
| Pose still playing | Ignored |
| Knock-back (damage-move) | That step is taken instead |
| [Hold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) / dead | No travel. Turning remains possible while held |
| [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) | A walk stands you up |
| Gathering skill | Walk, turn, or pickup **clears** it |
| New far click | Replaces the old path. Does not queue |

[Click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move) sends the next step only after the last slide ends.

The game processes accepted actions about every **300** ms. This processing interval can affect when an action appears; it does not add a separate animation lock.
