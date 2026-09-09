# Creature locations

This is **where** each hunt name can appear, by region and condition. For name-first spots and random levels, see [find a creature](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-creature). For box tiles, see [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns). For identity, see [creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creatures).

## How to read a row

| Column | Meaning |
| --- | --- |
| Regions | Families that can host the name |
| Live | A spot or a hosted random table |
| Condition | Unused table, lottery, summon-only, or none |

Summon-Creature rolls are not wild packs ([summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning)).

## Regions

| Family | Maps you walk | Who can stand there |
| --- | --- | --- |
| City and farm | `default`, `aresden`, `elvine`, `arefarm`, `elvfarm` | Slime, Amphis, Giant-Ant, Scorpion, Cat (L1), Stone-Golem (`arefarm` spots) |
| Unicorn field | `areuni`, `elvuni` | L7: Slime, Giant-Ant, Amphis, Orc, Rudolph, Orc-Mage, Troll, Giant-Plant, Cannibal-Plant, rare Unicorn |
| Middleland | `middleland`, `2ndmiddle` | Orc, Scorpion, Skeleton, Zombie, Clay-Golem, Cyclops, Demon, Ettin, Hellclaw, Mountain-Giant, Orge, Stalker, Tigerworm, WereWolf, and the farm leftovers |
| Dungeon | `dglv2`, `dglv4`, `middled1x`, `middled1n` | Skeleton, Orc, Cyclops, Demon (`dglv4`), Rabbit / Stone-Golem (`dglv2`), plus L5 / L8–L10 / L12 tables |
| Tower of Hell | `toh1`, `toh2`, `toh3` | Dark-Elf, Beholder, Gagoyle on `toh3` spots. L13–L15 tables. Rare Hellclaw boxes on `toh3` |
| Icebound | `icebound` | Spots: Wyvern (one), Tigerworm, Beholder, Rabbit, Skeleton, Stone-Golem, DireBoar, Frost. Live random is L14 (Dark-Elf, Beholder, Liche, Demon, Gagoyle), not unused L17 |
| Druncnian City | `druncncity` | Hellclaw spots. L18: rare Hellclaw, Nizie, Claw-Turtle, Stalker, Giant-Crayfish, Giant-Frog. Unlisted boxes become Orc |
| Infernia | `inferniaA`, `inferniaB` | Fire-Wyvern, Demon, Cyclops, Zombie, Centaurus, Claw-Turtle. Liche on `inferniaB` |
| Maze | `maze` | Gagoyle, Giant-Crayfish, Giant-Plant. L19 Minotaurs / Gagoyle |
| Procella | `procella` | Abaddon, Cannibal-Plant, Giant-Lizard, Giant-Plant, Giant-Crayfish, Stalker, Tentocle |
| Abaddon map | `abaddon` | Barlog, Fire-Wyvern, Hellclaw, Tigerworm, Centaurus, Claw-Turtle, Giant-Plant |
| Heldenian field | `BtField` | L20: Fire-Wyvern, Wyvern, Hellclaw, Tigerworm, Demon, Gagoyle, Ettin, Tentocle, Centaurus, Giant-Lizard. Heldenian can pause this refill |

Civic interiors, jails, churches, revival rooms, fight zones, `bisle`, `HRampart`, and `GodH` have no hunt name.

## Every hunt name

| Name | Regions | Live | Condition |
| --- | --- | --- | --- |
| `Abaddon` | Procella | Yes | Shard kill line on any Abaddon |
| `Amphis` | City/farm, Middleland, Unicorn L7 | Yes | Summon roll **3** |
| `Barlog` | Abaddon map | Yes | — |
| `Beholder` | ToH, Icebound | Yes | — |
| `Cannibal-Plant` | Procella, Unicorn L7 | Yes | — |
| `Cat` | City L1 | Random only | Neutral. |
| `Centaurus` | Infernia, Abaddon map, Maze L19, Heldenian L20 | Yes | — |
| `Claw-Turtle` | Infernia, Abaddon map, Druncnian L18 | Yes | — |
| `Clay-Golem` | Middleland | Yes | Summon roll **6** |
| `Cyclops` | Middleland, Dungeon, Infernia | Yes | Summon roll **10** |
| `Dark-Elf` | ToH | Yes | — |
| `Demon` | Middleland, `dglv4`, Infernia, Heldenian L20 | Yes | — |
| `DireBoar` | Icebound spots | Spots only | Random is unused L17 |
| `Ettin` | Middleland, Heldenian L20 | Yes | — |
| `Fire-Wyvern` | Infernia, Abaddon map, Heldenian L20 | Yes | — |
| `Frost` | Icebound spots | Spots only | Random is unused L17 |
| `Gagoyle` | ToH, Maze, Heldenian L20 | Yes | — |
| `Giant-Ant` | Farm, Middleland, Unicorn L7 | Yes | Summon roll **2** |
| `Giant-Crayfish` | Maze, Procella, Druncnian L18 | Yes | — |
| `Giant-Frog` | — | Random only | L6, L12, L16, L18 |
| `Giant-Lizard` | Procella, Heldenian L20 | Yes | — |
| `Giant-Plant` | Maze, Procella, Abaddon map, Unicorn L7 | Yes | — |
| `Hellbound` | — | Random only | L4–L6, L8–L10, L13. Summon roll **9** |
| `Hellclaw` | Middleland, Druncnian, Abaddon map, rare ToH, L18/L20 | Yes | Type **56** lottery |
| `Ice-Golem` | — | No | Unused IceBound L17 only |
| `Liche` | Infernia B, dungeon L9–L10 / L14 | Yes | — |
| `MasterMage-Orc` | — | No | No box or table |
| `Minotaurs` | Maze L19 | Random only | — |
| `Mountain-Giant` | Middleland | Yes | — |
| `Nizie` | Druncnian L18 | Random only | — |
| `Orc` | Middleland, Dungeon, Druncnian | Yes | Unlisted spot numbers become Orc. Summon roll **4** |
| `Orc-Mage` | — | Random only | L6, L7. Summon roll **8** |
| `Orge` | Middleland | Yes | **OgrePotion** forces this summon |
| `Rabbit` | Dungeon, Icebound, city L1 | Yes | Neutral |
| `Rudolph` | Unicorn L7, hunt L16 | Random only | Also unused L17 |
| `Scorpion` | City/farm, Middleland | Yes | — |
| `Skeleton` | Middleland, Dungeon, Icebound | Yes | Summon roll **5** |
| `Slime` | `default`, city/farm | Yes | Summon roll **1** |
| `Stalker` | Middleland, Procella, Druncnian L18 | Yes | Type **50** can rare-tick Tigerworm |
| `Stone-Golem` | Farm, Middleland, Dungeon, Icebound | Yes | Summon roll **7** |
| `Tentocle` | Procella, Heldenian L20 | Yes | — |
| `Tigerworm` | Middleland, Icebound, Abaddon map, Heldenian L20 | Yes | Rare Stalker-box tick |
| `Troll` | — | Random only | L6, L7. |
| `Unicorn` | Unicorn field L7 | Random only | Neutral. Kill **−5** rating |
| `WereWolf` | Middleland | Yes | — |
| `Wyvern` | Icebound, Heldenian L20 | Yes | One Icebound body |
| `Zombie` | Middleland, Infernia | Yes | — |

**47** names. `Ice-Golem` and `MasterMage-Orc` have no live map on this set.

## Event presence

Apocalypse extra boxes sit on the otherworld maps above. Heldenian can **pause** the Battle Field L20 refill. Crusade stops Middleland random refill. For those clocks, see [event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-event) and [map event roles](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-event-roles).

The marked Apocalypse boss (type **71** on `abaddon`) is not a hunt-name marker ([bosses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bosses)).
