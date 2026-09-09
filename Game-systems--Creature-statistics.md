# Creature statistics

Creatures and town NPCs do not have Strength or Dexterity on an F5 sheet. Each name has one catalogue row. That row is the shared pool for health, offense, defense, movement, perception, experience, and a few special traits.

Hunt names sit in [creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creatures). For per-name pools, see [creature statistics (catalogue)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-statistics). Town and event names sit in the [creature and NPC index](https://github.com/play-helbreath/play-helbreath/wiki/World--Actors). How a kill pays you is [creature experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-experience). How a swing lands is [hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio) and [defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio). This page defines the shared numbers.

## What you can see

| In play | What it shows |
| --- | --- |
| Hover name | The catalogue name ([target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect)) |
| [Scan](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Scan-magic) | Current HP and MP on a pale-green line. Stock Helbreath has no Scan book row |
| Floating **-NPts** | Damage after a land ([damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution)) |
| Step and swing tempo | The catalogue action time |
| Body size | Large targets use your weapon’s large dice; some bosses also have reach **2** |

There is no creature F5. A town keeper and a Slime use the same kinds of number. The keeper’s action limit just stops most of them from mattering.

## Shared statistics

| Statistic | What it is | Details |
| --- | --- | --- |
| **Hit Dice** | Seeds spawn HP and later HP ticks | This page; current bar is [Hit Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) / [Scan](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Scan-magic) |
| **Hit ratio** | Accuracy pool against your defense | [Hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio) |
| **Defense ratio** | Evasion pool against your swing | [Defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio) |
| **Attack dice** | Physical power: *N* dice of *M* faces | [Damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution) |
| **Attack range** | King-move tiles it may strike from | [Attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range) |
| **Magic-Resistance** | Catalogue resist pool, not an F8 row | [Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) |
| **Magic level / mana / magic-hit** | Whether it casts, its blue bar, and spell accuracy | [Creature magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-magic) |
| **Absorb** | Percent cut after a land (physical or magic) | [Armor protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Armor-protection), [damage magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-magic) |
| **Element** | Earth, air, fire, or water | [Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) (water ignores ice) |
| **Size** | Small-medium or large target for *your* weapon dice | [Damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution) |
| **Search range** | How far it looks for a hostile target | Perception; chase rules follow |
| **Action time** | Milliseconds between a step or swing | [Attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence) for your side |
| **ExpDice** | Seeds the kill-experience pool | [Experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience) |
| **Bravery** | Catalogue floor plus **0–2** at spawn | Flee and danger checks |
| **Action limit** | Shop, dummy, structure, or ordinary fighter | Town services and structures |
| **Body footprint** | Extra tiles a large boss occupies | [Tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) |

Side (city, wild, or war) is allegiance, not a combat pool ([creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships)).

## Health

Helbreath rolls Hit Point from **Hit Dice** when the actor appears.

| Hit Dice | Spawn HP |
| --- | --- |
| **5** or below | *Hit Dice* d4 + *Hit Dice* |
| **6** or above | **5 × Hit Dice** + 1d(*Hit Dice*) |

A roll of **0** becomes **1**. The same name therefore does not always spawn with the same red number.

Examples from the Helbreath catalogue:

| Name | Hit Dice | Spawn HP |
| --- | --- | --- |
| Slime | **2** | **4–10** |
| Orc | **4** | **8–20** |
| Skeleton | **8** | **41–48** |
| Guard-Aresden | **115** | **576–690** |
| Wyvern | **2500** | **12501–15000** |

Tom’s Hit Dice is **10**. Action limit **2** keeps him from dying, so that pool is not a hunt.

### How a creature heals

Wild creatures use the same **15**-second Hit Point clock as you ([regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Regeneration)). Each tick adds **1d(*Hit Dice*)**. The cap is a *new* **Hit Dice d8 + Hit Dice** roll, not the spawn number. A Slime can therefore heal past the HP it spawned with, or skip a tick when the cap roll is already below its current HP.

A **summon** does not heal. Mana ticks only when Magic level is not **0**: every **20** seconds, **1d(max mana ÷ 5)**, capped at max mana.

## Offense and defense

A creature swing rolls **attack-dice throw** d **attack-dice range**, then compares its catalogue hit ratio to your defense ratio the same way you do:

**(their hit ratio ÷ your defense ratio) × 50**, clamped **15–99**.

Your swing against them uses *their* defense ratio. A hit from [behind](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements) halves that pool in the game. Large targets use your weapon’s large dice.

| Name | Hit / defense | Attack | Reach |
| --- | --- | --- | --- |
| Slime | **30** / **20** | **1d4** | **1** |
| Orc | **70** / **75** | **3d3** | **1** |
| Skeleton | **100** / **80** | **5d4** | **2** |
| Guard-Aresden | **230** / **150** | **3d8** | **5** |
| Wyvern | **1300** / **1000** | **20d18** | **7** |

## Movement and perception

**Action time** is how long the actor waits between one step or swing and the next. Helbreath adds **0–299** ms at spawn. Ice adds **half** again. Day and night can shave the wait, never below **600** ms.

| Name | Action time | Search |
| --- | --- | --- |
| Slime | **2100** ms | **2** (a **5×5** box) |
| Orc | **1200** ms | **5** |
| Skeleton | **800** ms | **5** |
| Guard-Aresden | **1000** ms | **8** |
| Wyvern | **600** ms | **8** |

Search is a square centered on the actor: **(2 × search + 1)** tiles on a side. That is who it may notice ([creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro)), not how far it will chase.

Wyvern, Fire-Wyvern, and Abaddon also take a **3**-tile footprint. Ordinary names occupy one live tile ([tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy)).

## Experience value

**ExpDice** becomes the spawn experience pool. Helbreath rolls **ExpDice d4 + ExpDice**.

| Name | ExpDice | Spawn pool |
| --- | --- | --- |
| Slime | **300** | **600–1500** |
| Orc | **1500** | **3000–7500** |
| Skeleton | **3000** | **6000–15000** |
| Guard-Aresden | **0** | **0** |
| Wyvern | **600000** | **1200000–3000000** |

A **summon** grants **0**. A firm-berserk spawn doubles ExpDice before the pool is rolled.

## Special traits

These sit on the same row. They are not F5 attributes.

| Trait | Player-facing meaning |
| --- | --- |
| **Element** | **1** earth, **2** air, **3** fire, **4** water. Water targets ignore ice. Slime, Orc, and Skeleton are earth. Wyvern is water. Guard-Aresden is air |
| **Absorb** | Positive percent cuts **magic** after a land. Negative cuts **physical**. Wyvern is **80** magic absorb |
| **Magic-Resistance** | Catalogue resist used in target-hit against spells. Slime **5**, Orc **25**, Guard **100**, Wyvern **100** |
| **Magic-hit** | Spell accuracy pool when Magic level is not **0**. Guard **130**, Wyvern **250** |
| **Max mana** | Blue bar for casters. Guard **1000**, Wyvern **16000**. Ordinary farm names are **0** |
| **Bravery** | Catalogue floor plus **0–2**. Used when the actor decides a tile is too dangerous, or whether to [flee](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-flee) at **2** HP |
| **Action limit** | **0** ordinary fighter. **2** stands and will not die (Tom, shopkeepers). **3** practice dummy. **5** structure or crop. **1** can walk and will not die. **4** energy sphere |
| **Day-of-week** | A value **below 10** must match the server weekday or the spawn is refused. **10** or above always appears. Farm names use **10** |
| **Corpse clock** | Catalogue linger before the body is replaced. Slime **5000** ms. Wyvern **60000** ms. The wait itself is [creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn) |
| **Optional spawn gift** | A create flag can add invisibility pierce, protection pierce, extra physical or magic absorb, poison, a blast on death, or a master mark, and then raise the experience pool. Ordinary farm rows do not use these. The list is [creature specials](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-specials) |

Exact drop tables are [monster drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops). Who is eligible is [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops). Neither is these combat numbers.
