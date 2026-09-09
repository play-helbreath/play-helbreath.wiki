# Creature respawn

**Respawn** is a new body after the old one is gone. It is not the same creature standing back up. First spawn at map load is [spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators). For per-name linger and create path, see [creature spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-spawns). The square it may take is [creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement). For exact clocks, see [respawn timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Respawn-timing).

The dying pose and the killer are [creature death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-death). Loot already sits on the ground ([monster drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops)). This page is the wait and the replacement.

Helbreath uses the catalogue linger, then the generator tick.

## The two clocks

| Clock | Helbreath |
| --- | --- |
| **Corpse linger** | Catalogue **RegenTime** after the killing blow |
| **Refill** | After the corpse is removed, the generator may create a new body |

Linger examples from the Helbreath catalogue ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)):

| Name | Linger |
| --- | --- |
| Slime | **5** seconds |
| Orc, Skeleton, most farm names | **10** seconds |
| Dummy | **3** seconds |
| Wyvern / Fire-Wyvern / Abaddon | **60** seconds |

Heldenian and Apocalypse cleanup can set linger to **0**. The body vanishes at once. There is no player-facing line.

During linger the tile’s **dead** slot is taken ([tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy)). People can walk onto the corpse. A second corpse cannot share that slot.

## What is replaced

When linger ends, Helbreath deletes the actor. That frees a name slot and lowers the generator’s live count ([spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators)). The next **600** ms tick may then create **one** new body if:

- that spot is still under its **max**;
- the map is under **population cap**;
- the **1-in-3** spot roll succeeds (spot rows only);
- a legal tile exists.

A **random** map refill uses its level table, not the name that just died.

The new body is a **new roll**: new Hit Point, new experience pool, and a new chance at a spawn gift. It is not the same HP bar coming back.

The new square is a new placement pick. It is often in the same box. It is not required to be the death tile.

## Who does not come back

| Actor | After death |
| --- | --- |
| A [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) | Gone. No generator owns it |
| A named civic NPC location (Tom, Howard) | Gone if it can die. Map load does not refill it |
| A crime **Guard** that spawned on you | Not a spot row. No automatic refill of that extra body |
| An event unit whose event ended | Cleanup can remove it with linger **0** and no refill |

A pack that is already at its **max** does not add a second body when one still stands. Only the missing count comes back.

## What suppresses a refill

The same stops as first spawn:

- the map object cap;
- Crusade on `middleland` (random refill);
- Heldenian owning the map;
- a failed empty-tile check;
- a day-of-week gate on the catalogue row.

Turning a generator off does not wait out linger. Bodies already on the ground stay until they die or the event deletes them.

## Initial spawn versus respawn

| Behavior | First fill | Respawn |
| --- | --- | --- |
| When | Map load. Helbreath ticks up from empty | After linger + refill |
| Name | The row’s name, or a random-level roll | Same rules. Random maps may roll a **different** name |
| Tile | [Placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement) | A **new** pick, not the corpse square |
| What you see | Packs already standing when you arrive | A hole, then a new figure later |

A wipe of a `default` Slime box is not permanent. The box refills until the map’s **50** object cap or that row’s **20** is reached again.
