# Druncnian City

This is **the first otherworld street**. For the event, see [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse). For the ground catalogue, see [Apocalypse realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse). Painted doors are not event gates ([opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates)). For infernia, see [Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia).

The printed name is **Druncnian City**. The map is `druncncity` (**200×200** tiles).

The Helbreath bubble draw does not run.

## Why you are here

This is the street you are meant to stand on before Infernia. There is **no** wipe gate on this map. Clear nothing here to open a later corner.

The intended Icebound type-**1** portal toward this map is **not** on this set ([Icebound](https://github.com/play-helbreath/play-helbreath/wiki/World--Icebound)).

There is **no** shop, warehouse, or civic NPC location.

## How you arrive and leave

| Path | Lands |
| --- | --- |
| Login or re-init on an `ApocalypseMap` while the event is on | Start **(108, 129)** |

Mode start does **not** dump people already standing here. Infernia / Procella get that line ([post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall)).

The no-attack pad is **104,125–112,133**. It covers the start tile.

Leave by a painted Infernia door, ordinary [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall), or the silent off-mode dump if the event ends while you still stand on an `ApocalypseMap` ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)).

There is **no** painted door back from Infernia.

## Doors

These tiles are ordinary `teleport-loc`. They walk whether the event is on or off. Target **−1, −1** is that map’s start.

| From tiles | Lands | Face |
| --- | --- | --- |
| **33–36, 82–84** (6 tiles) | `inferniaA` **(34, 28)** | W |
| **147–150, 62–64** (6 tiles) | `inferniaB` **(117, 28)** | W |

A and B also have a painted door **between** them. That is Infernia’s page.

Pick either door. Both later wipe toward the Maze ([opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates)).

## What stands here

Recall works. This file does **not** set `RecallImpossible`.

The clock is fixed day ([map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night)). The Helbreath client can draw street bubbles (effect **13**). Music is `druncncity.wav`.

the creature population cap is **100**. Mode start does **not** zero that cap. The band-**18** random pack and four spot boxes refill ([map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns)).

The two Hellclaw boxes are type **51**. The other two boxes are type **82**. The game maps **82** to **Orc**, not the Nizie comment on the file. Nizie still appears on the random band.

`CitizenLimit = 1` is stored. No player-visible reader is known.
