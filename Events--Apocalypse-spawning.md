# Apocalypse spawning

This is **what fills while the event is on**. For floor journeys, see [Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity), [Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia), [Maze](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-maze), and [Procella](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-procella). For box tables, see [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns). For the wipe walk, see [opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates). For the Abaddon fight, see [Abaddon](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-abaddon).

## Four families

| Family | Maps | While the event is on |
| --- | --- | --- |
| Ordinary refill | `druncncity`, `maze` | Spot and random keep filling to the file cap |
| Cap-zero wipe | `inferniaA`, `inferniaB`, `procella` | Cap becomes **0**. Bodies already standing stay. Nothing refills |
| Name filter | `abaddon` | New creates must be named **Abaddon**. Ordinary spots do not refill |
| Marked stamp | `abaddon` after that wipe | One extra body in the stored box |

Players do **not** count toward a wipe. Icebound is ordinary outdoor and is **not** in this table.

There are **no** `npc =` structures on these files.

## Cap-zero wipe

Mode start saves the file cap, then writes **0** on the three type-**2** maps ([event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations)).

| Map | File cap | After wipe |
| --- | --- | --- |
| Infernia A / B | **400** | That file’s Maze gate |
| Procella | **700** | The Abaddon corners |

When the last live **NPC** dies, that file’s gate flag turns on. A and B do not share a counter.

The event’s end restores those caps. Ordinary refill can start again.

Procella’s first written row is `spspot-mob-generator` and is ignored. The other boxes still load, including two **Abaddon** (type **81**) boxes. Those can refill after the cap returns, even if the event is off.

## Abaddon floor

The file cap **200** is **not** zeroed. The name filter is what stops replacement.

When `alive` hits **0**, the map stamps one marked body from `ApocalypseBossMob`: type **71** (**Centaurus**) in **79,76–136,107**. That mark is **not** the catalogue Abaddon name ([event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-event)).

A second stamp is refused while that mark is still set.

Killing the marked body does **not** dump the floor in the game. Killing type **81** still prints **Abaddon is destroyed by Name** ([event victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Victory)).

Event closure does not guarantee that every surviving Abaddon disappears ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)).

## Ordinary refill

`druncncity` keeps cap **100** and band **18**. `maze` keeps cap **100** and band **19**. Mode start does not touch those caps.

Hellclaw and the type-**82** Orc boxes on Druncnian City still refill. Maze spots still refill.
