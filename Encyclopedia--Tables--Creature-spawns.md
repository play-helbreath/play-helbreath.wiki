# Creature spawns

This is how a hunt body is **created** and **replaced**. For shared clocks, see [spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators) and [creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn). For tiles, see [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns). For regions, see [creature locations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-locations). Linger numbers come from [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-statistics). For the create dice, see [spawn probability](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Spawn-probability).

## Shared clocks

| Clock | Helbreath |
| --- | --- |
| Spot / random tick | About **600** ms |
| Spot create | **1-in-3** for **one** body |
| Random create | **One** master per tick while live NPCs sit below **population cap − 30** |
| Corpse linger | Catalogue RegenTime |
| Day-of-week | Hunt rows are **10** (always) |

Spot and random both stop at the map’s the creature population cap. Published ceilings: `default` **50**, `arefarm` **300**, city streets **600**, `middleland` **750**, `dglv2` **999**. Other maps stay on their atlas pages.

The new body is a **new roll**: new HP, new Exp pool, new tile. It is not the same bar coming back.

## Creation kinds

| Kind | What it makes | Refills? |
| --- | --- | --- |
| **Spot** | One catalogue name in a box or waypoint list, with a **max** | Yes, after linger, if under max and map cap |
| **Random** | A map-wide level table (**1–100**) | Yes, until **population cap − 30** |
| **Lottery** | Type **50** Stalker, or type **56** empty, with a rare tick | Same spot clock |
| **Unlisted spot** | File number not on the name list | Becomes **Orc**. Same spot clock |
| **Summon** | Summon-Creature roll **1–10**, or **OgrePotion** | No. Five-minute follower |
| **Civic NPC location** | Tom, Howard, and the other hall names | No. Map load only |
| **Crime Guard** | A Guard on your tile in town | No automatic extra refill |
| **Event** | Constructor, wipe, or mode seed | Event cleanup can linger **0** and skip refill |

Crusade **stops** Middleland random refill (the game’s `middleland` file has no random row). Heldenian can **pause** Battle Field L20.

## Lotteries and leftovers

| Number | Usual | Rare | Where |
| --- | --- | --- | --- |
| **50** | Stalker | Tigerworm, about one in **3600** ticks | Stalker boxes |
| **56** | None | Hellclaw, about one in **3600** ticks | Three `toh3` boxes, max **1** |
| **4**, **7**, **8**, **9** on `dglv2` | — | — | Become Orc |
| **28** on `2ndmiddle` | — | — | Helbreath: Orc. |
| **82** on `druncncity` | — | — | Become Orc |

## Summon rolls

Not a wild pack. The target is a same-city player ([summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning)). For the name list, see [creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-summons).

| Roll | Name |
| ---: | --- |
| **1** | Slime |
| **2** | Giant-Ant |
| **3** | Amphis |
| **4** | Orc |
| **5** | Skeleton |
| **6** | Clay-Golem |
| **7** | Stone-Golem |
| **8** | Orc-Mage |
| **9** | Hellbound |
| **10** | Cyclops |

**OgrePotion** forces `Orge`.

## Every hunt name

| Name | How it appears | Linger | Refill |
| --- | --- | --- | --- |
| `Abaddon` | Procella spots | **60** s | Spot. Mode wipe can linger **0** |
| `Amphis` | City/farm/Middleland spots. L4, L7, L12, L16. Summon **3** | **5** s | Spot and random |
| `Barlog` | Abaddon-map spots | **10** s | Spot |
| `Beholder` | ToH / Icebound spots. L13–L15, L19 | **10** s | Spot and random |
| `Cannibal-Plant` | Procella spots. L6, L7 | **10** s | Spot and random |
| `Cat` | L1 only | **5** s | Random. Neutral |
| `Centaurus` | Infernia / Abaddon spots. L19, L20 | **10** s | Spot and random |
| `Claw-Turtle` | Infernia / Abaddon spots. L18 | **10** s | Spot and random |
| `Clay-Golem` | Middleland spots. Several L4–L16. Summon **6** | **10** s | Spot and random |
| `Cyclops` | Middleland / dungeon / Infernia spots. Summon **10** | **10** s | Spot and random |
| `Dark-Elf` | `toh3` spots. L13–L15, L19 | **10** s | Spot and random |
| `Demon` | Middleland / `dglv4` / Infernia spots. L14, L15, L20 | **60** s | Spot and random |
| `DireBoar` | Icebound spots | **10** s | Spot. Random is unused L17 |
| `Ettin` | Middleland spots. L6, L20 | **10** s | Spot and random |
| `Fire-Wyvern` | Infernia / Abaddon spots. L20 | **60** s | Spot and random |
| `Frost` | Icebound spots | **10** s | Spot. Random is unused L17 |
| `Gagoyle` | ToH / Maze spots. L14, L15, L19, L20 | **60** s | Spot and random |
| `Giant-Ant` | Farm / Middleland spots. L1 and several later. Summon **2** | **5** s | Spot and random |
| `Giant-Crayfish` | Maze / Procella spots. L18 | **10** s | Spot and random |
| `Giant-Frog` | Random only (L6, L12, L16, L18) | **10** s | Random |
| `Giant-Lizard` | Procella spots. L20 | **10** s | Spot and random |
| `Giant-Plant` | Maze / Procella / Abaddon spots. L7 | **10** s | Spot and random |
| `Hellbound` | Random only. Summon **9** | **10** s | Random |
| `Hellclaw` | Middleland / Druncnian / Abaddon spots. Rare `toh3` **56**. L18, L20 | **60** s | Spot, lottery, random |
| `Ice-Golem` | Unused L17 only | **10** s | No live generator |
| `Liche` | `inferniaB` spots. L9, L10, L14 | **10** s | Spot and random |
| `MasterMage-Orc` | — | **10** s | No generator |
| `Minotaurs` | L19 only | **10** s | Random |
| `Mountain-Giant` | Middleland spots. L6 | **10** s | Spot and random |
| `Nizie` | L18 only | **10** s | Random |
| `Orc` | Middleland / dungeon / Druncnian spots. Unlisted numbers. L1, L5, L7. Summon **4** | **5** s | Spot and random |
| `Orc-Mage` | L6, L7. Summon **8** | **5** s | Random |
| `Orge` | Middleland spots. L6, L9, L10, L13. **OgrePotion** | **10** s | Spot and random |
| `Rabbit` | Dungeon / Icebound spots. L1 | **5** s | Spot and random. Neutral |
| `Rudolph` | L7, L16; unused L17 | **10** s | Random |
| `Scorpion` | City/farm/Middleland spots. L5, L6 | **5** s | Spot and random |
| `Skeleton` | Middleland / dungeon / Icebound spots. Summon **5** | **5** s | Spot and random |
| `Slime` | `default` and city/farm spots. L1, L7, L12, L16. Summon **1** | **5** s | Spot and random |
| `Stalker` | Middleland / Procella spots. L18. Type **50** lottery | **10** s | Spot and random |
| `Stone-Golem` | Farm / Middleland / dungeon / Icebound spots. Summon **7** | **10** s | Spot and random |
| `Tentocle` | Procella spots. L6, L19, L20 | **10** s | Spot and random |
| `Tigerworm` | Middleland / Icebound / Abaddon spots. L20. Type **50** rare | **60** s | Spot, lottery, random |
| `Troll` | L6, L7 only | **10** s | Random. |
| `Unicorn` | L7 rare only | **60** s | Random. Neutral. No box |
| `WereWolf` | Middleland spots. L6 | **10** s | Spot and random |
| `Wyvern` | Icebound one-body spot. L20 | **60** s | Spot and random |
| `Zombie` | Middleland / Infernia spots. Several L5–L16 | **5** s | Spot and random |

**47** names. Dummy boxes are training bodies, not this table ([find a creature](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-creature)).

## Who does not refill

| Actor | After death |
| --- | --- |
| Summon | Gone. No generator |
| Civic NPC location | Gone if it can die. Map load does not refill |
| Crime Guard | Not a spot row |
| Event unit after the mode ends | Linger **0**, no refill |
| `Ice-Golem` / `MasterMage-Orc` | No live generator on this set |
