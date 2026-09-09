# Opening Apocalypse gates

This is **when a gate becomes walkable**. For the event, see [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse). For the ground, see [Apocalypse realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse). For how you hear the event, see [event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements). For closing, see [closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close).

## Two kinds

| Kind | The game | When it opens |
| --- | --- | --- |
| Type **1** | **No** map ships one. Icebound would need it | Mode start, at once |
| Type **2** | `inferniaA`, `inferniaB`, `procella` | The last live **NPC** on that file is gone |

Painted doors are ordinary `teleport-loc`. They are **not** these gates. They work whether the event is on or off.

The top bar **The portal to the Apocalypse is opened.** is the event, not a per-gate shout.

## Type **2** wipe

Mode start zeros the object cap on those three files and dumps anyone already there ([post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall)). Bodies already standing stay until they die. Nothing refills.

Players do **not** count. When `alive` hits **0**:

| Map | Walk tiles | Lands |
| --- | --- | --- |
| `inferniaA` | **(115, 105)** | `maze` start **(102, 30)** |
| `inferniaB` | **(39, 119)** | `maze` start **(102, 30)** |
| `procella` | **(59, 196)** or **(60, 197)** | `abaddon` start **(168, 170)** |

A and B are independent. Wipe one, that gate opens. The other file still needs its own last body.

Procella’s file writes a **59–60, 196–197** box. Only the two named corners walk. **(59, 197)** and **(60, 196)** do nothing.

Target **−1, −1** means that map’s start tile.

The walk is an exact tile on the **3** s loop. Stand inside the box but off those corners and you stay.

## What you see

An open gate can paint a translucent sprite (effect **101**) on one stored tile. That mark is **not** the walk. The same loop also paints leftover marks that do **not** teleport:

| Mark | Tile | Walk? |
| --- | --- | --- |
| Infernia A static door | **(119, 29)** | Painted door to `inferniaB`, not the Maze gate |
| Infernia B static door | **(31, 28)** | Painted door to `inferniaA` |
| Abaddon landing | **(167, 169)** | No target |
| Icebound type **1** | Dynamic **(X1, Y1)** | Never armed here |

The client keeps **one** mark. A later notify replaces it.

## Order on the route

1. Stand on `druncncity` (login dump or target) ([Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity)).
2. Painted doors to Infernia.
3. Wipe A and / or B ([Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia)). Those gates send `maze`.
4. Painted door `maze` → `procella` ([Maze](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-maze)).
5. Wipe Procella ([Procella](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-procella)). That gate sends `abaddon`.

`maze` and `druncncity` have **no** type-**2** gate. `abaddon` has none out.

Killing **Abaddon** does **not** open or close a gate ([event victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Victory)).
