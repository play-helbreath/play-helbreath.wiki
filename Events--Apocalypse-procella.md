# Procella

This is **the last wipe floor**. For the event, see [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse). For how Infernia opens the Maze, see [Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia). For when a gate opens, see [opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates). For the ground catalogue, see [Apocalypse realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse). For the Maze, see [Maze](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-maze). For abaddon, see [Abaddon](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-abaddon).

The printed name is **Procella**. The map is `procella` (**250×250**). It keeps the classic field look ([map visuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-visuals)).

## Why you are here

Clear the last live **NPC** so the Abaddon gate opens. Players do **not** count.

This is also the only painted way **back** toward Infernia.

There is **no** shop, warehouse, or civic NPC location.

## How you arrive and leave

| Path | Lands |
| --- | --- |
| [Maze](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-maze) door **(38, 164)** | Start **(133, 23)**, face W |

Mode start dumps anyone already here (**You are recalled by force, because the Apocalypse is started.**). ([post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall)).

Login or re-init while the event is on dumps `druncncity` ([Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity)).

Painted door **(119, 29)** sends `inferniaB` start **(117, 28)**, face W. That door walks whether the event is on or off.

Recall is refused while the event is on (**You can not recall in this map.**). The scroll or mana is still spent ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)).

Leave by that Infernia door, an open Abaddon gate, dying out, or the silent off-mode dump ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)).

## Pad, clock, and look

The map has a no-attack area at **30–38, 24–32**. The start **(133, 23)** is **not** on that pad.

There is **no** `fixed-dayornight-mode`. The game server clock and weather run ([map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night)). Music falls through to `MainTm.wav`.

`CitizenLimit = 1` is stored. No player-visible reader is known.

## Wipe and the Abaddon gate

Mode start zeros the creature population cap (**700**). Bodies already standing stay until they die. Nothing refills.

The map has a **59–60, 196–197** box. Only two corners walk:

| Walk tile | Lands |
| --- | --- |
| **(59, 196)** | `abaddon` start **(168, 170)** |
| **(60, 197)** | Same |

**(59, 197)** and **(60, 196)** do nothing ([opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates)).

There is **no** painted door onto Abaddon.

## What stands here

Spots only. The first written row is `spspot-mob-generator` and is ignored. Loaded names include Stalker, Abaddon, Tentocle, Cannibal-Plant, Giant-Crayfish, Giant-Plant, and Giant-Lizard ([map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns)).

Two Abaddon boxes can stand here whenever the cap allows, including after the event ends. Killing **any** Abaddon prints the destroy line (later Abaddon).

When the event ends, the object cap returns.
