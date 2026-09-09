# Creature death

A creature dies when a land takes its Hit Point to **0**. Your own death is [death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution). This page is the NPC: the pose, the killer, cleanup, and when the corpse leaves.

The pile is [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops) and [monster drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops). The stock is [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience). How long the body sits before a new one can appear is [creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn).

## The last land

Hit Point is floored at **0**. A second death event on that body does nothing.

The **killer** is whoever landed that blow: a player, another NPC, or nobody (a summon timer, an event wipe, a GM delete). Party mates do not share the killer name. Credit and the pile use that name.

Tom and shop keepers (action limit **2**) do not die. A dummy can be “killed” as a practice body.

Helbreath play the dying pose to nearby clients. For how the fall looks, see [death poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Death-poses).

## What you see

- The figure falls. The live slot is cleared ([tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy)).
- A one-tile body takes the **dead** slot on that square. People can walk onto it. A second corpse cannot.
- A **3**-tile body (Wyvern, Fire-Wyvern, Abaddon) clears its footprint. It does not take a one-tile dead slot the same way.
- Hunters that had this target drop it and walk again.
- Same-name followers that were trailing it start to wander ([creature specials](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-specials)).

There is no “You have died” line. That sentence is only for you.

Killing **Abaddon** prints to every player on the game server:

**Abaddon is destroyed by Name**

(Name is the killer’s first **10** letters.)

A death-blast gift then fires **Fire-Strike** or **Mass-Fire-Strike** on the corpse tile ([creature specials](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-specials)).

## What is awarded at once

On a player kill of a **wild** body, Helbreath:

- rolls the killing-blow pile (unless the map is a no-reward map);
- adds the remaining experience to the killer’s **10**-second stock.

A **summon** grants **0** and leaves no pile. Heldenian cleanup that deletes a unit without a player land also skips that pile and the named fade list.

For the stock, see [creature experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-experience). For who leaves loot, and the second pile when the corpse leaves, see [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops). This page only marks that the killing-blow awards run at HP **0**, not when the corpse fades.

## When the body is gone

Helbreath waits the catalogue linger, then deletes the actor and frees the generator count ([creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn)). Slime **5** seconds. Most farm names **10**. Wyvern **60**. Event cleanup can set linger to **0**.

The corpse is not a live target. Fire and spikes on the dead slot can still injure a player standing there ([tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy)).
