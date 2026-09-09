# Mana costs

What a spell **charges** and **when** the blue bar moves. For the bar itself, the maximum, and refills, see [Mana Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mp). For the exact maximum, see [MP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-capacity). Who may click is [magic in combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat). For named Gold and mana, see [spell costs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-costs).

## The number you must have

Start from the spell’s catalogue **ManaCost**. **Magic-Missile** is **8**. **Heal** is **15**. **Recall** is **15**. Higher circles climb into the tens and past **100**.

Then, in the game:

1. **[Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) on**, and the map is **not** a fight zone: add **(cost ÷ 2) − (cost ÷ 10)**. That is about **+40%**. Integer division makes tiny costs a bit steeper (8 becomes **12**).
2. Worn **mana-save** gear then cuts that result by its percent, shared cap **80%**, leftover spend floored at **1**.
3. A running **Mana** [slate](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate) makes the final subtract **0**.

The F7 book shows this computed number. For the book, see [magic dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-dialog). A name whose cost is above current MP will not start. Helbreath blocks the click with no line.

The Helbreath client also adds the safe-attack step **inside a fight zone**. The server does not. You can be short on the book there when the world would have accepted the cheaper charge.

## When the bar moves

| Moment | Helbreath |
| --- | --- |
| You pick a name and wait for a target | No |
| You cancel that target | No |
| Hands, peace, empty book, Inhibition, or a skill | No |
| Current MP below the computed cost | No |
| The target is refused before the cast is accepted (no-attack map, some Heldenian locks) | No |
| The Helbreath success dice misses, or hunger **≤ 10** / **0** stamina wastes the cast | **No** |
| The target is empty or the spell otherwise runs | **Yes**, after the spell resolves |
| Mana slate is up | Charge computed, subtract **0** |

A drop of **10** or more can print **Your MP has been decreased by N points.**

**GM-KILL** has a negative catalogue cost. It is not ordinary player spend. Helbreath refuse a normal click of that row.

## Mana-save pieces

Percents add while worn, then cap at **80%**. The Helbreath book uses the item **name**. For wand dice, see [wands](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Wands):

| About | Names |
| --- | --- |
| **10%** | MagicWand(MS10), WizMagicWand(MS10), MagicNecklace(MS10), BerserkWand(MS.10), KlonessWand(MS.10), ResurWand(MS.10) |
| **15%** | NecklaceOfLiche |
| **20%** | MagicWand(MS20), WizMagicWand(MS20), BerserkWand(MS.20), KlonessWand(MS.20), ResurWand(MS.20) |
| **25%** | DarkMageMagicStaff / StaffW |
| **28%** | DarkMageMagicWand; this client also looks for **DarkMageTempleWand** |
| **30%** | MagicWand(MS30-LLF) |

DK rename after Majestic can stop the **28%** if the name is no longer **DarkMageTempleWand** ([DK items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dk-items)).
