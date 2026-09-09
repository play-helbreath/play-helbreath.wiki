# Spawn probability

A spawn rule chooses which creature can appear and where it will be placed.

## Who may create

A pulse is refused when the map is already at **population cap**, that spot is already at its **max**, or there is no empty name slot. A failed tile check does not raise the live count.

Published ceilings: `default` **50**, `arefarm` **300**, city streets **600**, `middleland` **750**, `dglv2` **999**.

## Spot rows

Every under-cap spot rolls **1d3** on the **> 600** ms pulse. Exactly **2** creates **one** body of that row’s name. For how `1d3` expands, see [dice notation](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Dice-notation).

Expected creates per missing slot are about one every **1.8** s of eligible pulses, after linger.

## Random generator

The map must have `random-mob-generator` on. Helbreath creates **one** master (and sometimes followers) per pulse while live NPCs sit below **population cap − 30**.

The name is **1d100** against that map’s level table ([map-spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns)). Level **1** (`aresden` / `elvine` / `elvfarm`):

| Roll | Name |
| --- | --- |
| **1–19** | Slime |
| **20–39** | Giant-Ant |
| **40–84** | Rabbit |
| **85–94** | Cat |
| **95–100** | Orc |

`default` and `middleland` have no random row. `arefarm`’s row is commented out.

Crusade **stops** Middleland random refill. Heldenian maps skip ordinary refill while that event is on.

## Lottery spots

These still need the **1-in-3** gate.

| Type | Usual | Rare roll |
| --- | --- | --- |
| **50** | Stalker | **1d3600 == 135** → Tigerworm (~**1 / 3600**) |
| **56** | None | **1d3600 == 13** → Hellclaw. A miss creates nothing |
| **49** | None | **1d144000 == 13** → Hellclaw. A miss creates nothing |

A file number that is not on the name list becomes **Orc**.

## Summon-Creature

Not a wild pack. Helbreath rolls **1** through **Magic ÷ 10**, then raises any result below **Magic ÷ 20**. For names **1–10**, see [creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-summons).

**OgrePotion** is always `Orge`. **90** s. No wild refill.

## What is not a name
roll

Mineral veins and fish sprites refill by cap and pulse only ([respawn timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Respawn-timing)). Civic NPC locations (Tom, Howard) load once. A crime Guard is not a spot row.

Event constructors and wipe seeds replace or add to these tables ([Events](https://github.com/play-helbreath/play-helbreath/wiki/Events--README)).

## Related reading

[respawn timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Respawn-timing) · [spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators) · [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns)
