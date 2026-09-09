# Creature attack

A **creature attack** is the ordinary swing once the target is in reach. How it got that target is [creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro). The walk to close is [creature chase](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-chase). Dice and ratios are [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics).

This page is one swing: face, wait, land or miss. Spells are [creature magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-magic).

Helbreath uses catalogue reach and action time.

## When it swings

Helbreath swings when all of these are true:

- it has a live target;
- you sit inside its **reach** (Slime **1**, Skeleton **2**, Guard-Aresden **5**, Wyvern **7**);
- [Hold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) is off;
- action limit is **0** (not Tom, a dummy, or an unfinished structure).

It faces you first. The figure plays the attack pose. The world then rolls target-hit and damage the same way your swing does: catalogue **hit ratio** versus your [defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio), then [damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution).

A miss is an empty pose. A land prints **-NPts**. Your armor can soak. Safe-attack does **not** protect you from a creature.

## The wait

The wait is **action time**, shortened by **0–700** ms while the actor is in a hunt (never below **600** ms). [Freeze](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) adds half again.

| Name | Idle wait | Hunt wait (about) |
| --- | --- | --- |
| Slime | **2100** ms | **1400–2100** ms |
| Orc | **1200** ms | **600–1200** ms |
| Skeleton | **800** ms | **600–800** ms |
| Guard-Aresden | **1000** ms | **600–1000** ms |

A land on the creature can delay its next tick (**1-in-3** in the game). That is the “stun” you feel when you keep hitting a Slime.

## What the swing is

Helbreath rolls the catalogue attack dice (Slime **1d4**, Orc **3d3**, Skeleton **5d4**).

Target-hit is **(their hit ratio ÷ your defense) × 50**, clamped **15–99**, the same formula as [hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio). A hit from behind halves your defense in the game.

A planted tower or a Dark-Elf uses a bow or cannon pose instead of a claw. Those still count as this ordinary loop when they are not casting.

## When the loop breaks

| Event | Next state |
| --- | --- |
| Target steps out of reach | [Chase](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-chase) |
| Target dies, leaves, or goes invisible | [Patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol) |
| Danger tile or **2** HP | [Flee](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-flee) |
| About **20** hunt ticks | Patrol |
| You land and steal the target | Still this loop, new target |

A step-back doctrine leaves this loop for two flee ticks, then returns ([creature flee](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-flee)).
