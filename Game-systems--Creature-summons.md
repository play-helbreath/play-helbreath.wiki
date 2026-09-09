# Summoned units

A **summoned unit** is a temporary city-sided body that follows a player. How you cast it, the cap, and which name appears are [summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning). For every follower name, see [creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-summons). This page is the actor: side, hunt, credit, and how it leaves.

War units are [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units). A tame is [taming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Taming).

## Ownership

The body copies the **target master’s** city (side **1** or **2**). It is not wild (side **10**). The plate prints **(Friendly)** to that city and **(Enemy)** to the other ([creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships)).

It follows the target, not the caster, if those are different people. For `/hold` / `/free` / `/tgt`, see [follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands). There is no dismiss line.

It does **not** regenerate Hit Point ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). The experience pool is **0**.

## Combat credit

| Event | Result |
| --- | --- |
| Someone kills the summon | **0** experience. No pile ([creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops)) |
| The summon lands on a wild target | Same refuse as any other NPC land for the farm stock |
| The summon’s timer fires | Dying pose. Still **0** and no pile |
| The master leaves the map | It stops following and wanders until the timer |

Killing a summon is not a farm kill. It does not refill a spot box.

## How long it lives

Helbreath kills the body from the inside after **five minutes**. **Orge** from OgrePotion is **90** seconds.

The corpse then uses the catalogue linger ([creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn)). That linger does **not** create a replacement summon.
