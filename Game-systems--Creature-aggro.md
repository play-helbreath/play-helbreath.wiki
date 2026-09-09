# Creature aggro

**Aggro** is how a creature picks a target. The walk after that pick is chase. Who is even legal is [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships). How wide the look is comes from **search** ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). Idle walk before a target is [creature patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol).

## The look

Every idle or stop tick, Helbreath scans a square centered on the actor:

**(2 × search + 1)** tiles on a side.

| Name | Search | Square |
| --- | --- | --- |
| Slime | **2** | **5×5** |
| Orc / Skeleton | **5** | **11×11** |
| Guard-Aresden / Wyvern | **8** | **17×17** |

Only a **live** occupant on a scanned tile counts. A corpse, Pretend-Corpse, and empty ground do not. The nearest remaining target (Chebyshev: the larger of ΔX and ΔY) is taken.

A name whose action time is under **1000** ms accepts that target only **one time in three** while it is still patrolling. Slower names take it at once ([creature patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol)).

## Who is skipped

The skip table lives on [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships). The short version:

- a GM;
- a **traveler**, even a traveler Criminal;
- same-side innocents (city units);
- side-**0** NPCs, for wild packs;
- other wild packs;
- invisibility, unless that spawn can pierce it.

Then a wild pack hunts citizens and Criminals. A city guard hunts the other city and Criminals.

## A hit can steal the target

A land is a second way to acquire. Helbreath rolls **1-in-3**. On a hit:

| Situation | Result |
| --- | --- |
| The actor was walking or standing | It takes the attacker |
| It already has a target, and the attacker is **closer** | It switches |
| It already has a target, and the attacker is farther | It keeps the old target |
| Action limit is not **0** (Tom, dummy, structure) | No switch |
| A summon on **hold** | No switch |
| Permanent-attack lock | No switch |
| Same-side attacker | No switch, **except** city guards (they will turn on an ally who hit them) |

A magic land uses the same **1-in-3**, then takes the caster. It does not compare distance.

Invisibility drops every hunter that cannot pierce it. Logout, death, and map leave do the same.

## Losing the target

Helbreath clears the target and walks again when the target is gone, invisible, or after about **20** hunt ticks with no permanent lock.

The steps in between are [creature chase](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-chase).
