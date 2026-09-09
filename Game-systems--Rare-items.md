# Rare items

A **rare** is an ordinary catalogue weapon or armor that rolled a prefix. Inspect shows a **green** name such as **Critical Dagger** and one or two extra grey lines. It is still a Dagger. It is not a unique catalogue name such as **Excaliber**. For which families take a prefix, see [rare items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Rare-items).

Shop stock, starter kits, and most quest piles are ordinary. They do not come with these prefixes.

## How you tell

Hover or inspect. Helbreath paints the name green when a prefix (or another special mark) is present. Ordinary white is a plain catalogue row.

| Line | What it is |
| --- | --- |
| Green name | The prefix plus the catalogue name (**Agile Rapier**, **Strong Hauberk**) |
| First grey line | What that prefix does (**Attack Speed -1**, **Endurance +14%**) |
| Second grey line | An optional extra, on about **40%** of rares |

The icon and worn sprite also take a tint from the prefix. That tint is not a [dye](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dye) bottle.

**Righteous** prints the green prefix and no first grey line.

A crafted **Completion** or material **Purity** line is not a rare prefix. Those sit on a different mark.

Named catalogue pieces (**Excaliber**, **Blood***, **Merien***, hero and Dark-Knight sets, **AngelicPandent**) can also inspect green. Those families are [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items) and the set guide. A rare is a **prefix on an ordinary Dagger or Hauberk**.

## Prefixes

Weapons roll one of these. Wands always roll **Special**.

| Prefix | Extra line | What Helbreath does when worn |
| --- | --- | --- |
| **Critical** | **Critical Hit Damage+N** | Super Attack lands add N |
| **Poisoning** | **Poison Damage+N** (inspect N is five times the roll) | The land can poison |
| **Righteous** | (none) | Extra damage against a player target whose reputation is below **0** |
| **Agile** | **Attack Speed -1** | Listed Speed falls by **1** (not below **0**) |
| **Light** | **N% light** (N is four times the roll) | Listed weight falls by that percent (not below **1**) |
| **Sharp** | **Damage added** | Weapon dice range **+1** |
| **Strong** | **Endurance +N%** (N is seven times the roll) | Maximum endurance rises by that percent |
| **Ancient** | **Extra Damage added** | Dice range **+2**, and the same endurance raise as Strong |
| **Special** | **Magic Casting Probability+N%** (N is three times the roll) | Spell land chance rises. Wands use this prefix |
| **Mana Converting** | **Replace N% damage to mana** | Armor prefix. Converts some incoming damage to mana loss |
| **Critical** (armor) | **Crit Increase Chance N%** | Armor prefix. Same green word, different extra line |

Armor mostly rolls **Strong** or **Light**. **Mana Converting** and the armor **Critical** are the uncommon armor prefixes.

A second grey line, when present:

| Extra line | Typical home |
| --- | --- |
| **Hitting Probability+N** | Weapons |
| **Consecutive Attack Damage+N** | Weapons. Adds on combo land **2+** ([combo attacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combo-attacks)) |
| **Experience+N%** | Weapons. Fixed **+20%** on this roll |
| **Gold+N%** | Weapons. Fixed **+50%** on this roll |
| **Defense Ratio+N** | Armor ([defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio)) |
| **Poison Resistance+N%** | Armor |
| **HP recovery N%** / **SP recovery N%** / **MP recovery N%** | Armor |
| **Magic Resistance+N%** | Armor |
| **Physical Absorption+N%** / **Magic Absorption+N%** | Armor. A **Cape** can print these and still not apply them |

Harder creatures can roll higher numbers. Slime-tier through Zombie-tier kills cap the roll at **7**.

## Where they come from

A [wild kill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops) can leave Gold, a potion or tablet, or a prefixed weapon, wand, or armor at the killing blow. The prefix roll is that last branch. The catalogue row follows the creature’s tier (a Slime does not drop a **GiantSword**). Who is eligible is [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops).

The pile is a new piece (full endurance, count **1**). Anyone may [pick it up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up). There is no owner window.

Keepers do **not** stock prefixes. [Buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) a Dagger and it is an ordinary Dagger. [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give), [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange), and [warehouse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) move a rare the same as any other icon.

Named necks, manuals, and unique weapons on a creature’s second list are [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items).

## Wear, sale, and loss

Wear gates are the underlying row’s gates ([equipment restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-restrictions)). A **Critical Dagger** still needs the Dagger’s Strength and level. Being rare does not bind the piece to your character IDs.

[Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) weapons and armor add a rare-attribute premium on top of the endurance cut. For the multipliers, see [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices).

A rare [drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops) like ordinary gear. The prefix does not protect it. Bound cloaks and [special-ability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities) pieces use those pages’ skips, not this one. **Lucky** is a death-drop skip, not a prefix.

[Repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) fills current endurance to the (possibly raised) maximum. Login clamps current down if it sits above that maximum.
