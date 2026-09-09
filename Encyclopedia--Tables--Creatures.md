# Creatures

This is every named **hunt** creature in the Helbreath creature and NPC catalogue (**47** names). The whole actor file is **115** names ([creature and NPC index](https://github.com/play-helbreath/play-helbreath/wiki/World--Actors)).

For where a name can stand, see [find a creature](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-creature) and [creature locations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-locations). For how a body is created and replaced, see [creature spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-spawns). For what a kill can leave, see [drop tables](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Drop-tables). For shared combat numbers, see [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics). For per-name pools, see [creature statistics (catalogue)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-statistics). For major encounters, see [bosses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bosses). For town folk, see [NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npcs). For how a body is drawn, see [creature sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Creature-sprites).

There is **no** Boss flag on a row. Dummy, Crops, Guards, and war units are not hunt names.

## How to read a row

| Column | What it is |
| --- | --- |
| Type | Appearance number. Two names can share one |
| Size | Target size for *your* weapon dice. **0** small-medium, **1** large, **2** only `Tentocle` |
| Side | **0** Neutral or **10** Wild |
| Element | **1** earth, **2** air, **3** fire, **4** water |

For side plates, see [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships). For element absorb, see [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). For maps, see [find a creature](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-creature).

## Shared appearance

`Orc` and `Orc-Mage` share type **14**. The hover name still differs. The mage row is the caster.

## Neutral

These three do not hunt citizens.

`Cat`, `Rabbit`, `Unicorn`.

`Unicorn` is also a major encounter. A kill drops [rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) by **5**.

## Ordinary wild

Side **10**. They hunt citizens.

`Amphis`, `Barlog`, `Beholder`, `Cannibal-Plant`, `Centaurus`, `Claw-Turtle`, `Clay-Golem`, `Cyclops`, `Dark-Elf`, `DireBoar`, `Ettin`, `Frost`, `Giant-Ant`, `Giant-Crayfish`, `Giant-Frog`, `Giant-Lizard`, `Giant-Plant`, `Hellbound`, `Ice-Golem`, `Liche`, `MasterMage-Orc`, `Minotaurs`, `Mountain-Giant`, `Nizie`, `Orc`, `Orc-Mage`, `Orge`, `Rudolph`, `Scorpion`, `Skeleton`, `Slime`, `Stalker`, `Stone-Golem`, `Tentocle`, `Troll`, `WereWolf`, `Zombie`.

`Ice-Golem` has no live map on this set (unused IceBound table). `MasterMage-Orc` has no box or random row.

## Major encounters

No catalogue Boss bit. Players treat these as the big names ([bosses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bosses)).

`Abaddon`, `Demon`, `Fire-Wyvern`, `Gagoyle`, `Hellclaw`, `Tigerworm`, `Unicorn`, `Wyvern`.

## Identity

| Name | Type | Size | Side | Element | Also called |
| --- | ---: | --- | --- | --- | --- |
| `Abaddon` | 81 | Large | Wild | Air | — |
| `Amphis` | 22 | Small | Wild | Earth | — |
| `Barlog` | 70 | Large | Wild | Fire | — |
| `Beholder` | 53 | Large | Wild | Air | — |
| `Cannibal-Plant` | 60 | Large | Wild | Earth | — |
| `Cat` | 56 | Small | Neutral | Earth | — |
| `Centaurus` | 71 | Large | Wild | Earth | — |
| `Claw-Turtle` | 72 | Large | Wild | Water | — |
| `Clay-Golem` | 23 | Large | Wild | Earth | — |
| `Cyclops` | 13 | Large | Wild | Fire | — |
| `Dark-Elf` | 54 | Large | Wild | Earth | — |
| `Demon` | 31 | Large | Wild | Fire | — |
| `DireBoar` | 62 | Small | Wild | Earth | — |
| `Ettin` | 59 | Large | Wild | Air | — |
| `Fire-Wyvern` | 73 | Large | Wild | Fire | — |
| `Frost` | 63 | Large | Wild | Water | — |
| `Gagoyle` | 52 | Large | Wild | Fire | Gargoyle |
| `Giant-Ant` | 16 | Small | Wild | Earth | — |
| `Giant-Crayfish` | 74 | Large | Wild | Water | — |
| `Giant-Frog` | 57 | Small | Wild | Earth | — |
| `Giant-Lizard` | 75 | Large | Wild | Water | — |
| `Giant-Plant` | 76 | Large | Wild | Earth | — |
| `Hellbound` | 27 | Small | Wild | Fire | — |
| `Hellclaw` | 49 | Large | Wild | Fire | — |
| `Ice-Golem` | 65 | Large | Wild | Water | — |
| `Liche` | 30 | Large | Wild | Water | — |
| `MasterMage-Orc` | 77 | Large | Wild | Fire | — |
| `Minotaurs` | 78 | Large | Wild | Earth | — |
| `Mountain-Giant` | 58 | Large | Wild | Earth | — |
| `Nizie` | 79 | Large | Wild | Water | — |
| `Orc` | 14 | Small | Wild | Earth | — |
| `Orc-Mage` | 14 | Small | Wild | Earth | — |
| `Orge` | 29 | Large | Wild | Air | Ogre |
| `Rabbit` | 55 | Small | Neutral | Earth | — |
| `Rudolph` | 61 | Small | Wild | Fire | — |
| `Scorpion` | 17 | Small | Wild | Earth | — |
| `Skeleton` | 11 | Small | Wild | Earth | — |
| `Slime` | 10 | Small | Wild | Earth | — |
| `Stalker` | 48 | Large | Wild | Earth | — |
| `Stone-Golem` | 12 | Large | Wild | Earth | — |
| `Tentocle` | 80 | **2** | Wild | Earth | — |
| `Tigerworm` | 50 | Large | Wild | Fire | — |
| `Troll` | 28 | Large | Wild | Earth | — |
| `Unicorn` | 32 | Large | Neutral | Air | — |
| `WereWolf` | 33 | Large | Wild | Earth | — |
| `Wyvern` | 66 | Large | Wild | Water | — |
| `Zombie` | 18 | Small | Wild | Earth | — |

**47** hunt names. Size **2** is `Tentocle` only.

## A–Z

Abaddon, Amphis, Barlog, Beholder, Cannibal-Plant, Cat, Centaurus, Claw-Turtle, Clay-Golem, Cyclops, Dark-Elf, Demon, DireBoar, Ettin, Fire-Wyvern, Frost, Gagoyle, Giant-Ant, Giant-Crayfish, Giant-Frog, Giant-Lizard, Giant-Plant, Hellbound, Hellclaw, Ice-Golem, Liche, MasterMage-Orc, Minotaurs, Mountain-Giant, Nizie, Orc, Orc-Mage, Orge, Rabbit, Rudolph, Scorpion, Skeleton, Slime, Stalker, Stone-Golem, Tentocle, Tigerworm, Troll, Unicorn, WereWolf, Wyvern, Zombie.
