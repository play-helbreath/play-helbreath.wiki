# Skill mastery

**Mastery** is the percent on each **F8** row. **0** means the skill is not learned. **100** is the ceiling for one row. The F8 system map is [skills](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skills). How to click a use-skill is [use a skill](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-skill). Named rows live in the [skill index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Magic-skills). For per-name ceilings, see [skill mastery catalogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Skill-mastery). For limits, see [mastery limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mastery-limits). The hidden practice count that fills between percents is [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn). For the exact targets, see [skill mastery progression](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-progression).


## How a row becomes non-zero

A new character’s list is all **0**. A skill manual (use the item) prints **Skill(Name): You have learned a new ability! The ability level is N%.** and writes that N. For named rows, see [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals). The first Wizard Tower shop talk sets the Magic skill to **20**.

Mastery **0** never trains. Swinging a Dagger with Short-Sword at 0 does not build mastery. Learn the skill with a ShortSwordManual before practicing it. The first-hour Dagger path is [learn the first magic or skill](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-learn).

## What trains a learned row

Helbreath adds practice when you **succeed** at the matching work, and you are alive:

| Kind | What you do |
| --- | --- |
| Weapon rows (Hand-Attack, Short-Sword, Long-Sword, Fencing, Axe-Attack, Hammer, Staff-Attack, Archery) | Hit with a weapon whose related skill is that row. A kill can add extra practice. Unarmed hits train Hand-Attack — [unarmed combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unarmed-combat). |
| Shield | Take a blow on a shield — [armor protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Armor-protection). |
| Mining / Fishing / Farming | A successful mine, catch, or farm action. |
| Alchemy / Manufacturing | A successful craft. |
| Magic (the F8 skill) | Cast. |
| Magic-Resistance | Resist a spell — [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). |
| Poison-Resistance | Take poison. |
| Pretend-Corpse | A successful pretend. |

A failed use, a dead character, and a **0** row add nothing. You do not spend Level Up points on skills.

When a percent actually rises, Helbreath prints **Skill Name: increased by N%.** and a bubble **Name +N%**. A drop prints **decreased by N%.**

## Why a row stalls

Even with practice, the next percent is refused if:

- The row is already **100**.
- The new percent would pass that skill’s **attribute or level ceiling** (see below). The hidden count stays where it was.
- You are dead.

Ceilings (Angel bonuses count on the matching attribute). The six-attribute table is detailed in [attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects).

| Skills | Ceiling |
| --- | --- |
| Mining, Farming, Hand-Attack, Manufacturing | **2 × STR** |
| Fishing, Archery, Short-Sword, Long-Sword, Fencing, Axe-Attack, Shield, Hammer | **2 × DEX** |
| Alchemy, Pretend-Corpse | **2 × INT** |
| Magic, Staff-Attack | **2 × MAG** |
| Poison-Resistance | **2 × VIT** |
| Magic-Resistance | **2 × level** |

A level-1 traveler with 10–14 DEX cannot push Short-Sword past **20–28**. Raise the attribute (or the level, for Magic-Resistance) if the row stops moving.

## The 700-point bag

All F8 percents together cannot stay above **700**. When a rise would pass that, another learned skill falls. Helbreath prefers the skill you marked as **down-skill** on F8 (the small mark at the right of the row). If that mark is empty or already **0**, it takes another skill at **21+** with the lowest hidden practice.

A marked skill at **20** or below can be dumped all the way to **0**. Above 20 it usually loses **1**.

## What mastery changes

Weapon mastery is part of [hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio). Gathering and production tests compare your percent to the crop, mineral, or recipe. Use-skills at **0** still fail. Exact tables stay in [character tables](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#character-tables).
