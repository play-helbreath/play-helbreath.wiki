# Skill mastery progression

Eligible skill use earns SSN toward the next mastery percentage. Attributes and skill limits can stop further growth.

`÷` is integer divide. F8 shows an integer **0–100**. It never prints SSN.

## First write

A new list is all **0**. **0** never trains.

| How | Result |
| --- | --- |
| Skill manual (or **DilutionPotion**) on a **0** row | Write **20** |
| First Wizard Tower talk | F8 **Magic** **20** |

You never spend Level Up points on a row. The six `????` slots have no path.

## SSN target

After a successful use, Helbreath adds practice to that row’s SSN. Typical add is **1**. Combat rows (Magic, Hand-Attack, Archery, Short-Sword, Long-Sword, Fencing, Axe-Attack, Hammer, Staff-Attack) **double** that add. A fish catch can add the fish’s difficulty. A weapon kill can add extra dice.

Dead, **0**, or a failed use add nothing.

Let **N** be the current percent. The next target is `_iCalc(N+1)`:

| Next percent | Target |
| --- | --- |
| **1–50** | The next percent itself |
| **51–100** | **(next × next) ÷ 10** |

SSN must be **greater than** the target. Then mastery tries **+1**.

| Rise | Target |
| --- | ---: |
| 19 → 20 | **20** |
| 49 → 50 | **50** |
| 50 → 51 | **260** |
| 79 → 80 | **640** |
| 99 → 100 | **1,000** |

If the rise is allowed, SSN becomes **0** and the list prints **Skill Name: increased by 1%.** A bubble **Name +1%**. If the rise is refused, mastery stays and SSN goes **back** to the value before that add.

## Ceilings

For limits, see [mastery limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mastery-limits).

A row cannot pass **100**. It also cannot pass its attribute or level ceiling (Angel counts on the matching attribute):

| Skills | Ceiling |
| --- | --- |
| Mining, Farming, Hand-Attack, Manufacturing | **2 × STR** |
| Fishing, Archery, Short-Sword, Long-Sword, Fencing, Axe-Attack, Shield, Hammer | **2 × DEX** |
| Alchemy, Pretend-Corpse | **2 × INT** |
| Magic, Staff-Attack | **2 × MAG** |
| Poison-Resistance | **2 × VIT** |
| Magic-Resistance | **2 × level** |

All **18** named skills use this table. There is no other ceiling family.

## 700-point bag

The sum of every F8 percent cannot stay above **700**. A legal rise that would pass it drains another learned row.

Helbreath prefers the **down-skill** mark. If that mark is empty or already **0**, it takes another skill at **21+** with the lowest SSN.

A marked skill at **20** or below can be dumped to **0**. Above **20** it usually loses **1**.

## Related reading

[skill mastery catalogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Skill-mastery) · [skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery) · [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn)
