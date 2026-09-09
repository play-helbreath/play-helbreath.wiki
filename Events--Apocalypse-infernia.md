# Infernia

This is **the wipe pair**. For the event, see [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse). For how you reach the pair, see [Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity). For when a gate opens, see [opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates). For the ground catalogue, see [Apocalypse realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse). For the Maze, see [Maze](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-maze). For procella, see [Procella](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-procella).

The printed names are **Infernia A** and **Infernia B**. The files are `inferniaA` / `inferniaB` (**150×150**). Town labels are spelled `interniaA` / `interniaB`.

## Why you are here

Clear the last live **NPC** on a file so that file’s Maze gate opens. A and B are independent. Wipe one, that gate opens. The other file still needs its own last body.

Players do **not** count.

There is **no** shop, warehouse, or civic NPC location.

## How you arrive and leave

| Path | Lands |
| --- | --- |
| `druncncity` **33–36, 82–84** | A start **(34, 28)**, face W |
| `druncncity` **147–150, 62–64** | B start **(117, 28)**, face W |
| A **(119, 29)** | B start, face W |
| B **(31, 28)** | A start, face W |
| Later `procella` painted door | B start |

Those painted doors walk whether the event is on or off.

Mode start dumps anyone already here (**You are recalled by force, because the Apocalypse is started.**). ([post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall)).

Login or re-init while the event is on dumps `druncncity` ([Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity)).

Recall works. These files do **not** set `RecallImpossible`. There is **no** painted door back to Druncnian City.

Leave by Recall, the A↔B door, an open Maze gate, or the silent off-mode dump ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)).

## Pads and look

Both files write the same no-attack pad **30–38, 24–32**. That covers A’s start and B’s door to A. B’s start **(117, 28)** is **not** on that pad.

The clock is fixed day ([map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night)). Music reuses `middleland.wav`. The Helbreath client can draw fire sprites (**89** / **93** on A, **89** on B).

`CitizenLimit = 1` is stored. No player-visible reader is known.

## Wipe and the Maze gate

Mode start zeros the creature population cap (**400**). Bodies already standing stay until they die. Nothing refills.

When `alive` hits **0**:

| Map | Walk tile | Lands |
| --- | --- | --- |
| `inferniaA` | **(115, 105)** | `maze` start **(102, 30)** |
| `inferniaB` | **(39, 119)** | `maze` start **(102, 30)** |

The walk is an exact tile on the **3** s loop ([opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates)).

A leftover mark can paint on the A↔B doors. That sprite is **not** the Maze walk.

## What stands here

Spots only. No random band. A structures Zombie, Cyclops, Fire-Wyvern, Claw-Turtle, Demon, and Centaurus. B adds Liche and drops one Fire-Wyvern box ([map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns)).

When the event ends, the object cap returns. Ordinary packs can refill ([event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations)).
