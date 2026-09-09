# Heldenian summon scrolls

This is **how you get and use** a Heldenian **SummonScroll**. For the hire budget, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points). For the click, see [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall). For the body, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units). For catalogue rows, see [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls).

## How you get one

Walk a Command Hall. **Gail**. **Trade**. **Hire a soldier**. Heldenian must be on.

| Menu | Bag name | Spend |
| --- | --- | ---: |
| **Sorceress** | **SummonScroll(SOR)** | **2000** |
| **Ancient Temple Knight** | **SummonScroll(ATK)** | **3000** |
| **Elf Master** | **SummonScroll(ELF)** | **1500** |
| **Dark Shadow Knight** | **SummonScroll(DSK)** | **3000** |
| **Heavy Battle Tank** | **SummonScroll(HBT)** | **4000** |
| **Barbarian** | **SummonScroll(BAR)** | **3000** |

For seed, dull lines, and a full bag, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points).

The icon is bound to your three character IDs and stamped with that Heldenian. [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) can still move it. A bound piece skips the death pool ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)). Use does **not** check those stamps.

## How you use it

Double-click in **F6**. It is not a targeted use. **You used SummonScroll(…).** The icon is gone even when no body appears.

The target tile is **your** tile. You become the master if that tile holds a same-city player (you count).

The click runs **Summon-Creature** with a forced name:

| Scroll | Extra | File body |
| --- | ---: | --- |
| **SummonScroll(SOR)** | **9** | `Sor-Aresden` / `Sor-Elvine` |
| **SummonScroll(ATK)** | **10** | `ATK-Aresden` / `ATK-Elvine` |
| **SummonScroll(ELF)** | **11** | `Elf-Aresden` / `Elf-Elvine` |
| **SummonScroll(DSK)** | **12** | `DSK-Aresden` / `DSK-Elvine` |
| **SummonScroll(HBT)** | **13** | `HBT-Aresden` / `HBT-Elvine` |
| **SummonScroll(BAR)** | **14** | `Bar-Aresden` / `Bar-Elvine` |

File spelling `ATK-Evline`. For stats, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units).

It is **not** [Summon-Creature](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) dice. You do **not** `/hold` it.

## When a body appears

All of these must hold:

- Heldenian **fight** is on (prep and the post-end safe window do not)
- Your city is **1** or **2**
- F8 **Magic** is **20** or more, and that target is under the **Magic ÷ 20** follower cap (**1–5**)
- [Intelligence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence) **38**
- At least **35** MP
- An attack-enabled map, not a safe tile
- Empty hands, or a wand in the right hand
- Not a booked [fight zone](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zones)

**Maximum hiring number: 5** is that Magic-**100** cap. Held icons are not counted.

## Silent spends

The icon still leaves when:

- the fight is not on
- you are a traveler
- the cap is full, or Magic is under **20**
- INT or MP is short
- you stand on a safe or no-attack tile (a Command Hall)
- a fight zone or the Heldenian safe window refuses the summon
- a leftover hunger / **0** SP roll fails the cast

The world does not print a hire-refuse line for those.
