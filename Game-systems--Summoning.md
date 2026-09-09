# Summoning

**Summon-Creature** is the only summoning-family name ([spell families](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-families)). It makes one allied creature that follows a same-city player. For every follower name, see [creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-summons). Directing it is [follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands).

Shared target rules are [actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic). Wild-kill loot and experience do **not** apply ([creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-summons), [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops), [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)).

## How you learn it

Circle Four. [Intelligence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence) **38**. Tower Gold **1000**. Mana **35**. It is an offensive catalogue name: a caster on a safe tile is refused ([spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting)).

The first Wizard Tower talk sets F8 **Magic** to **20**. You still need that row at **20** or more before a follower will appear.

## How you target

Attack mode, a wand or empty hands with no shield, **F7**, click a **same-city player** (you count). Empty ground, another city, or a creature target spends mana and makes nothing.

A civilian targeting a combatant is skipped ([actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic)).

A [fight zone](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets), or a Heldenian safe window, refuses **before** mana.

## How many

The cap is the caster’s F8 **Magic** ÷ **20**, counted on the **target** (the master), not on you if you target a friend.

| F8 Magic | Followers |
| ---: | ---: |
| 0–19 | None. Mana gone |
| 20–39 | 1 |
| 40–59 | 2 |
| 60–79 | 3 |
| 80–99 | 4 |
| 100 | 5 |

A full cap spends mana and adds nothing.

## Which creature

Helbreath rolls **1** through **Magic ÷ 10**, then raises any result below **Magic ÷ 20**.

| Roll | Name |
| ---: | --- |
| 1 | Slime |
| 2 | Giant-Ant |
| 3 | Amphis |
| 4 | Orc |
| 5 | Skeleton |
| 6 | Clay-Golem |
| 7 | Stone-Golem |
| 8 | Orc-Mage |
| 9 | Hellbound |
| 10 | Cyclops |

So Magic **40** is Giant-Ant through Orc in the game. Magic **100** is Skeleton through Cyclops in the game.

**OgrePotion** (use from the bag; brew on [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy); row on [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions)) targets **you** and forces **Orge**. It still uses the cap and the fight-zone refuse. Heldenian scrolls can force city-named units during that event ([event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items); [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls)).

## Where it stands

Helbreath tries the target square, then nearby walkable tiles ([creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement)). If no square is free, mana is gone and nothing appears.

The creature is the caster’s city. It follows the target master. It does **not** regenerate Hit Point. Whom it hunts is [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships).

For how long the follower lives, see [spell durations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-durations).

## How it ends

| End | What you see |
| --- | --- |
| **Five minutes** | The body dies. No pile. No experience |
| **Orge** from OgrePotion | **90** seconds, then the same |
| Someone kills it | Same. No loot |
| The master leaves or logs out | It stops following and wanders until the timer |
| `/hold` / `/free` / `/tgt` | [Follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands). No dismiss line |
