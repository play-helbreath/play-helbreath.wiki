# Wands

Wands are right-hand weapons that use Staff-Attack and allow spell casting while equipped. Many reduce mana costs; some provide a different defensive or magical ability. Keep the left hand free when casting.

A wand is also a stick ([melee weapon combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Melee-weapon-combat)). For mana-save percents, see [mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs). For **ResurWand** granting Resurrection, see [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection).

## How to read a row

| Column | Meaning |
| --- | --- |
| S-M | Small-or-medium target dice |
| MS | Mana-save percent while worn, cap **80%** with other pieces |
| Spd | Listed card speed. Live wait is **78 + 12×live** ms per frame ([weapon speeds](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-speeds)) |
| Wt | Weight units; the Strength requirement is weight ÷ **100**, rounded down |
| End | Maximum endurance |
| Lv | Minimum equipment level; **0** means no level requirement |
| Price | Listed valuation in Gold; this does not establish shop stock |

The large-target throw reuses the mana-save number; range is **0**. No wand has a gender gate. `DarkMageMagicStaffW` is a second sprite, not a (W) wear rule.

`MagicWand(M.Shield)` adds **30** body soak while worn (not mana-save). `KlonessWand` adds about **5–8** attack when [rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) is above **0**. `ResurWand` grants **Resurrection** while equipped, provided its additional attribute requirements are met. `BerserkWand` saves mana; the game has no extra berserk from the name.

## Catalogue

| Name | S-M | MS | Spd | Wt | End | Lv | Price | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [BerserkWand(MS.10)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Berserkwand-ms-10) | 1d6 | 10 | 1 | 1000 | 5000 | 100 | 12000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Berserkwand-ms-10#availability) |
| [BerserkWand(MS.20)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Berserkwand-ms-20) | 1d6 | 20 | 1 | 1000 | 5000 | 100 | 12000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Berserkwand-ms-20#availability) |
| [BlackMageTemple](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Blackmagetemple) | 1d6 | 28 | 3 | 1000 | 30000 | 120 | 6000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Blackmagetemple#availability) |
| [DarkMageMagicStaff](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Darkmagemagicstaff) | 1d6 | 25 | 3 | 1000 | 30000 | 0 | 6000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Darkmagemagicstaff#availability) |
| [DarkMageMagicStaffW](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Darkmagemagicstaffw) | 1d6 | 25 | 3 | 1000 | 30000 | 0 | 6000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Darkmagemagicstaffw#availability) |
| [DarkMageMagicWand](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Darkmagemagicwand) | 1d6 | 28 | 1 | 1000 | 30000 | 120 | 6000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Darkmagemagicwand#availability) |
| [KlonessWand(MS.10)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Klonesswand-ms-10) | 1d6 | 10 | 1 | 1000 | 5000 | 120 | 14000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Klonesswand-ms-10#availability) |
| [KlonessWand(MS.20)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Klonesswand-ms-20) | 1d6 | 20 | 1 | 1000 | 5000 | 120 | 14000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Klonesswand-ms-20#availability) |
| [MagicWand(M.Shield)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-m-shield) | 2d4 | — | 1 | 1000 | 5000 | 0 | 8200 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-m-shield#availability) |
| [MagicWand(MS0)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms0) | 2d4 | 0 | 1 | 1000 | 1200 | 30 | 1000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms0#availability) |
| [MagicWand(MS10)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms10) | 2d4 | 10 | 1 | 1000 | 2400 | 40 | 2500 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms10#availability) |
| [MagicWand(MS20)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms20) | 2d4 | 20 | 1 | 1000 | 3600 | 50 | 5000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms20#availability) |
| [MagicWand(MS30-LLF)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms30-llf) | 2d4 | 30 | 1 | 1000 | 4800 | 0 | 10000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Magicwand-ms30-llf#availability) |
| [ResurWand(MS.10)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Resurwand-ms-10) | 1d6 | 10 | 1 | 1000 | 5000 | 100 | 10000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Resurwand-ms-10#availability) |
| [ResurWand(MS.20)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Resurwand-ms-20) | 1d6 | 20 | 1 | 1000 | 5000 | 100 | 10000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Resurwand-ms-20#availability) |
| [WizMagicWand(MS10)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Wizmagicwand-ms10) | 1d6 | 10 | 1 | 1000 | 3600 | 90 | 5500 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Wizmagicwand-ms10#availability) |
| [WizMagicWand(MS20)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Wizmagicwand-ms20) | 1d6 | 20 | 1 | 1000 | 3600 | 95 | 6000 | [Availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Wizmagicwand-ms20#availability) |

Prices above are listed valuations. Follow each **Availability** link for confirmed acquisition methods and any shop restriction.

## Acquisition

**MagicWand(M.Shield)** and **MagicWand(MS30-LLF)** can be obtained from the creature rewards on their entries ([unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items)). **KlonessWand** is the same family. Dark-Mage staff and wand, and **BlackMageTemple**, are [DK items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dk-items). Ordinary **MagicWand(MS0/10/20)** and **WizMagicWand** have listed valuations; their shop availability is unconfirmed ([find an item source](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-item)). **BerserkWand** and **ResurWand** are not for sale.

Tom repairs these rows ([repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair)). ShopKeeper-W refuses them.
