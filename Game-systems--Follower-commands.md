# Follower commands

Chat lines that steer **your** summoned creatures. How they are created is [summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning). How you type is [chat](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat). The other `/` lines are [chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands).

## Who may give an order

You must be the **master** (the target of Summon-Creature, often you). The caster who dested a friend cannot command that pack.

Travelers cannot command. There is no confirm line. A bad name or an empty pack is silent.

The order hits **every** summon that still follows you on this map.

## The three lines

| You type | What they do |
| --- | --- |
| `/free` | Default. They follow you and will fight. Clears a `/tgt` |
| `/hold` | They stand still. They do **not** move and do **not** hit back |
| `/tgt Name` | They attack that **other-city player** on this map and keep at them |

`/tgt` needs a living other-city name on the **same map**. Same-city, traveler, a creature name, or a missing player does nothing. There is no `/tgt` for an NPC.

`/hold` and `/free` also wipe the attack lock.

These lines are consumed. They do not print as say over your head.

## What they do not do

There is **no** dismiss or unsummon line. A follower ends when the [five-minute clock](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) runs out, when it dies, or when the master leaves and it wanders until that clock.

The [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) Tutelary sprite does not take these orders. Crusade and Heldenian war units are [event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-event), not this pack.

[Taming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Taming) a wild creature is not this pack.
