# Mastery limits

Skill mastery is limited by an associated attribute and the overall skill limits.

F8 shows an integer **0–100**. It never prints SSN. The stored percent is that same integer. There is no hidden mastery above **100**.

## Boundaries

| Boundary | Value |
| --- | --- |
| Unlearned | **0**. Never trains |
| First write | **20** (manual, **DilutionPotion**, or first Wizard Tower **Magic**) |
| Displayed / stored ceiling | **100** |
| Attribute / level ceiling | **2 ×** matching attribute, or **2 × level** for Magic-Resistance |
| Bag | Sum of every F8 percent cannot stay above **700** |
| `????` slots | No path. Not a lid |

You never spend Level Up points on a row.

## Per-name ceiling

All **18** named skills use this table. Angel counts on the matching attribute (not Vitality, Charisma, or level).

| Skills | Ceiling |
| --- | --- |
| Mining, Farming, Hand-Attack, Manufacturing | **2 × STR** |
| Fishing, Archery, Short-Sword, Long-Sword, Fencing, Axe-Attack, Shield, Hammer | **2 × DEX** |
| Alchemy, Pretend-Corpse | **2 × INT** |
| Magic, Staff-Attack | **2 × MAG** |
| Poison-Resistance | **2 × VIT** |
| Magic-Resistance | **2 × level** |

A rise that would pass the ceiling is refused. SSN stays where it was. The percent does not move.

A create **10–14** therefore cannot push a matching row past **20–28**. Magic- Resistance at level **1** cannot pass **2**.

Taking Angel off puts those rows back to **2 ×** the bare attribute. A **100** can fall ([Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel)).

## First write vs ceiling

First write does **not** test the **2 ×** ceiling. A `MagicResistManual` at level **1** still writes **20**, past **2 × 1**. Further rises stay refused until the matching attribute or level catches up.

A create **10** STR row can also sit at exactly **20** after the mining manual. The next rise then waits on Strength.

## 700-point bag

The sum of every learned percent cannot stay above **700**. A legal rise that would pass it drains another learned row.

Helbreath prefers the **down-skill** mark. If that mark is empty or already **0**, it takes another skill at **21+** with the lowest SSN.

A marked skill at **20** or below can be dumped to **0**. Above **20** it usually loses **1**.

## Not a mastery lid

| Rule | Details |
| --- | --- |
| Crafting / Contribution | [Crafting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Crafting) |
| Placed attribute **10–200** | [Attribute limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-limits) |
| Character level **1–180** | [Level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits) |
| Skill wait seconds | [Skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays) |

## Related reading

[skill mastery progression](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-progression) · [skill mastery catalogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Skill-mastery) · [skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery)
