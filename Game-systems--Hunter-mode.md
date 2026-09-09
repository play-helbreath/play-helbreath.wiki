# Hunter mode

**Hunter** is the stored play standing `arehunter` or `elvhunter`. The hall prints it as **civilian**. Combatant is ordinary `aresden` / `elvine`.

The toggle click is [city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall). What civilian protection feels like is [civilian mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Civilian-mode).

You are still [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Aresden-affiliation) or [Elvine](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Elvine-affiliation). This is not a third city.

## How you enter

| Path | Result |
| --- | --- |
| **Change the play mode.** while combatant | You become hunter. **Play mode has been changed.** |
| Helbreath [citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship) in the hall | The grant then sets hunter because you stand on `cityhall…` |
| Login while the town field is `arehunter` / `elvhunter` | You are hunter again |

The world only answers the toggle on a `cityhall…` map. PK-Count above **0** is a silent refuse. Crusade greys the line ([event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility)). Heldenian does **not**. A hunter still gets an empty Gail teleport list ([Heldenian eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-eligibility)).

You must already be a citizen. A traveler has no play mode.

## How you leave

| Path | Result |
| --- | --- |
| **Change the play mode.** while hunter | You become combatant |
| Crossing level **100** | Hunter is turned off ([level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits)) |
| A combatant above **100** | Cannot become hunter again |
| A hunter above **100** | Can still switch to combatant, then cannot switch back |

A hunter above **100** who never toggles stays hunter until they switch or the world forces combatant on a later enter (Helbreath checks high-level hunter on load).

## How you know

| Place | Hunter | Combatant |
| --- | --- | --- |
| Hall confirm | **\*You are a civilian now\*** | **\*You are a combatant now\*** |
| Hover on you | **Aresden Civilian** / **Elvine Civilian** | **Aresden Combatant** / **Elvine Combatant** |
| Stored town | `arehunter` / `elvhunter` | `aresden` / `elvine` |

`~` still reaches the same city, including the other spelling.

## What hunter changes

With Crusade off, a hunter is not a legal player target, and a hunter cannot target another player. For same-city civilian skips also, see [actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic) and [criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions).

William can hide targets: **Civilians cannot go to the area.**

This is not a [hunt](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunts) card. **Rest Monster** is a quest.
