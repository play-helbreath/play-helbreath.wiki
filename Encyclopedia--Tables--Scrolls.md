# Scrolls

This is every named **Scroll** in the Helbreath item catalogue (**9** names). Double-click prints **You used …** and spends the icon.

How a home jump lands is [recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall). How invisibility looks is [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects). How Detect-Invisibility clears a box is [area-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Area-target-magic). For heldenian soldier hire and use, see [Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls). For bodies, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units). Arena and island tickets are not scrolls. Names sit on the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items).

Helbreath MAGIC scrolls cancel invisibility, then run the kind in **e1**.

## How to read a row

| Column | Meaning |
| --- | --- |
| Does | What the click tries to do |
| Kind | Catalogue MAGIC number (**e1**) |
| Extra | **e2** when the kind needs it |
| Price | Catalogue Gold. Negative is **not for sale** |

| Kind | Meaning |
| ---: | --- |
| **1** | Recall home |
| **2** | Invisibility (**60** s) |
| **3** | Detect-Invisibility |
| **5** | Summon-Creature (Heldenian override) |

## Catalogue

| Name | Does | Kind | Extra | Price |
| --- | --- | ---: | ---: | ---: |
| `DetectInviScroll` | Reveal a **17 × 17** | 3 | — | 330 |
| `InvisibilityScroll` | Hide **60** s | 2 | — | 560 |
| `RecallScroll` | Jump home | 1 | — | 120 |
| `SummonScroll(ATK)` | Hire Ancient Temple Knight | 5 | **10** | **300** NFS |
| `SummonScroll(BAR)` | Hire Barbarian | 5 | **14** | **300** NFS |
| `SummonScroll(DSK)` | Hire Dark Shadow Knight | 5 | **12** | **300** NFS |
| `SummonScroll(ELF)` | Hire Elf Master | 5 | **11** | **300** NFS |
| `SummonScroll(HBT)` | Hire Heavy Battle Tank | 5 | **13** | **300** NFS |
| `SummonScroll(SOR)` | Hire Sorceress | 5 | **9** | **300** NFS |

NFS is **not for sale**. The number is the absolute catalogue price.

**RecallScroll** will not fire for **10** seconds after you take a hit ([recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall)). Enemy-town and no-recall maps still spend it.

**DetectInviScroll** is the original spelling. The spell name is **Detect-Invisibility**. A traveler cannot run that reveal ([area-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Area-target-magic)).

**SummonScroll** names are bound Heldenian hires. They force city-named war units, not the ordinary Summon-Creature table ([war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units)).

Eat bottles **InvisibilityPotion** and **OgrePotion** use the same MAGIC kinds ([potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions)). They are not scrolls.

## Acquisition

The starter bag writes **RecallScroll** ([starting out](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-out)). Recall, Invisibility, and Detect list a shop price; Complete shop inventories are unconfirmed ([find an item source](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-item)). **SummonScroll** names come from Gail’s **Hire a soldier** during Heldenian ([Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls)).
