# Creature chase

**Chase** is the walk after a target is picked ([creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro)). The actor already has you. This page is the steps until it is close enough to swing, or until it gives up.

The swing itself is described in the combat articles. The run away is flee. Idle walk before a target is [creature patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol).

Helbreath has no home leash.

## When a chase starts

Aggro sets a target. On the next action-time tick, if that target is farther than an adjacent tile, Helbreath walks one step toward it.

It does **not** chase when:

- [Hold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) is on;
- action limit is not **0** (Tom, dummy, a planted structure — those shoot from the marker);
- a summon is on **hold**;
- the target is already in reach (see below).

A caster may spend that tick on a spell instead of a step when you sit inside a **9×7** window and it has mana ([creature magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-magic)).

## How far is “close enough”

Distance is the same king-move count as [attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range): the larger of ΔX and ΔY.

| Name | Stops walking at |
| --- | --- |
| Slime, Orc, most farm names | Adjacent (**1**) |
| Skeleton | **2** |
| Guard-Aresden | **5** |
| Wyvern | **7** |

Inside that reach it faces you and swings. Outside it, it steps. A blocked step leaves it standing until the next tick.

## The step

One chase step is one neighboring tile, the same [walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) motion as patrol. The wait is still **action time**, but Helbreath shortens an attack-mode tick by **0–700** ms (never below **600** ms). A chasing Slime is often quicker than a wandering one.

[Freeze](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) adds half the wait again.

Pathing tries the heading toward you, then a sidestep if that tile is full or blocked ([tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy), [walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability)). A large body needs its extra ring. If no neighbor is legal, it waits.

## How long it follows

Helbreath keeps your **current** tile. If you run, the next step aims at where you are now. There is no line-of-sight check.

It stops and returns to patrol when:

- you leave, die, recall, or go invisible (unless it pierces);
- about **20** hunt ticks pass with no permanent lock ([creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro));
- a closer land steals the target (that is still aggro);
- it decides the target tile is too dangerous, or Hit Point is almost gone — that becomes flee.

It does **not** stop merely because you left the spawn box. A `default` Slime can follow you across the field until those rules fire.
