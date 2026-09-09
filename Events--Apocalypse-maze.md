# Maze

This is **the route floor**. For the event, see [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse). For how Infernia opens this floor, see [Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia). For procella, see [Procella](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-procella). For the ground catalogue, see [Apocalypse realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse).

The printed name is **Maze**. The map is `maze` (**200×200**).

## Why you are here

Walk from the Infernia drop to the Procella door. There is **no** type-**2** gate on this map. Clearing the pack does **not** open a later corner.

There is **no** shop, warehouse, or civic NPC location. The file has **no** extra route logic: one start, one painted exit, and the walls on the floor.

## How you arrive and leave

| Path | Lands |
| --- | --- |
| Infernia A **(115, 105)** after that wipe | Start **(102, 30)** |
| Infernia B **(39, 119)** after that wipe | Same start |

Mode start does **not** dump people already standing here.

Login or re-init while the event is on dumps `druncncity` ([Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity)).

Painted door **(38, 164)** sends `procella` start **(133, 23)**, face W. That door walks whether the event is on or off.

There is **no** painted door back to Infernia. Procella’s back door lands on Infernia B, not here.

Recall is refused while the event is on (**You can not recall in this map.**). The scroll or mana is still spent ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)).

Leave by the Procella door, dying out, or the silent off-mode dump ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)).

## Pad, clock, and look

The no-attack pad is **98–106, 26–34**. It covers the start tile.

The clock is fixed day ([map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night)). Music is `dungeon.wav`.

`CitizenLimit = 1` is stored. No player-visible reader is known.

## What stands here

the creature population cap is **100**. Mode start does **not** zero that cap. The band-**19** random pack and three spot boxes refill ([map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns)).

Random names: Centaurus, Minotaurs, Gagoyle, Tentocle, Dark-Elf, Beholder. Spots: Gagoyle, Giant-Crayfish, Giant-Plant.
