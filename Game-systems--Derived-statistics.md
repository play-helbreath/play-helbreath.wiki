# Derived statistics

The six attributes you click are the inputs. Almost everything else you feel in play is a **derived** number: the world (or the F5 sheet) computes it from attributes, level, gear, and skills. You do not spend points into Hit Ratio.

How those six are assigned is [attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation). Exact rounding and full combat tables belong in the [Game Rules Reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README). For the six-row dependency table, see [attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects). For rebuild formulas, see [derived-stat formulas](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Derived-stat-formulas). This page is the map: what each secondary value is, what feeds it, and what it changes.

[Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) Strength, Dexterity, Intelligence, and Magic are added to that attribute **before** these formulas.

## How derivation works

1. **Base** — attributes and level (and sometimes a skill mastery).
2. **Gear** — a worn piece can add defense, hit, absorb, or a floor that unequips you.
3. **Compare** — two derived numbers meet in a roll (your hit ratio against their defense ratio).
4. **Floor / cap** — many results cannot be 0, and some cannot pass 99.

A derived value is not a second pool to spend. Changing Strength rebuilds stamina, carry, and part of Hit Point at once.

Creatures do not derive these from attributes. Their catalogue row is [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics).

## Resource maxima

These are the right-hand **N/M** numbers on F5. For the sheet, see [character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog). Current bars and empty-bar behavior are the later HP / MP / SP pages.

| Statistic | Inputs | What it changes | Exact table |
| --- | --- | --- | --- |
| Max Hit Point | Vitality, Strength, level | How large the red bar can be | [HP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-capacity) |
| Max Mana Point | Magic, Intelligence, level | How large the blue bar can be | [MP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-capacity) |
| Max Staminar Point | Strength, level | How far you can [run](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) | [SP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-capacity) |

Helbreath agrees on the three maxima:

- HP: **3 × VIT + 2 × level + STR ÷ 2**
- MP: **2 × MAG + 2 × level + INT ÷ 2**
- SP: **2 × STR + 2 × level**

Regen *amounts* (how much comes back per tick) are also derived. For the HP tick, see [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration). When all three clocks fire is [regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Regeneration).

## Capacity

| Statistic | Inputs | What it changes | Exact table |
| --- | --- | --- | --- |
| Max.Load (F5) | Strength, level | How much the bag may weigh | [Carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity) |
| Single-item wear floor | Strength, item weight | Whether that piece stays on | [Limits and matrices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#limits-and-matrices) |

F5 prints load as **current ÷ 100** over **(STR + Angel STR + level) × 5**. That is the same cap as the server’s raw **(STR + Angel STR + level) × 500**. A sale that would add overweight Gold fails. [Carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) is the rule page.

A worn piece also needs **STR × 100** ≥ its raw weight (the shop’s “STR should be at least N” line is weight ÷ 100). Clothes can add a second attribute floor. For details, see [Strength](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Strength).

## Offensive

| Statistic | Inputs | What it changes | Exact table |
| --- | --- | --- | --- |
| Hit ratio | +50, weapon skill, DEX over 50 | How often a swing is offered a hit | [Hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio) |
| Target hit ratio | Your hit ratio vs their defense | The actual land chance (15–99) | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Unarmed power | Strength | Bare-hand roll, at least 1 | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Armed STR bonus | Strength, weapon dice | Extra melee (**STR / 5%**, retaining fractions) | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Bow STR dice | Strength | Extra **1–(STR ÷ 20)** | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Weapon speed | Item speed, Strength | Faster swings (**STR ÷ 13** off) | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Magic-hit add | Magic over 50 | Extra chance a spell connects | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Spell scale | Magic | Many damages rise by **MAG ÷ 3.3%** | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Cast-success add | Intelligence over 50 | Extra chance the spell finishes | [Economy and probability](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#economy-and-probability) |

## Defensive

| Statistic | Inputs | What it changes | Exact table |
| --- | --- | --- | --- |
| Defense ratio | Dexterity × 2, then armor / shield | Harder to land on you | [Defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio) |
| Vitality absorb | Vitality | A little off incoming melee (and some magic) | [Combat tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables) |
| Magic resist | Magic-Resistance skill, MAG over 50, items | Spells miss or weaken | [Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) |

Defense ratio cannot sit at 0 (minimum **1**). Helbreath Vitality absorb is a small dice;

F5 does not print hit ratio or defense ratio. You see them as more hits landing or more swings missing.

## Economy and other

| Statistic | Inputs | What it changes | Exact table |
| --- | --- | --- | --- |
| Shop discount | Charisma | Buy price **(CHR − 10) ÷ 4%**, never at or below half | [Economy and probability](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#economy-and-probability) |
| Summon points | Charisma × 300 | How much summon work you can hold | [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points) |

Sell quotes and repair costs are item-derived, not character-derived. For they, see [sell](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-sell) and [repair](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-repair).

Level, experience, next-experience, enemy kills, contribution, and criminal count on F5 are **stored** character state, not rebuilds from Strength. How the experience number rises is [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience). Crossing a threshold is [leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling). For the Next number for every level, see [experience and level table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Experience-levels).

## Where you read them

**F5** Character Info: name, contribution / criminal, city, level, experience, next experience, HP / MP / SP current and max, Max.Load, enemy kills, the six attributes (Angel totals in blue).
