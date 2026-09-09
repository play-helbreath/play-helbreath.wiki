# Strength

**Strength** (STR) increases carrying capacity, maximum HP, maximum stamina, and physical attack power. It also determines whether you can equip heavy items and reduces weapon attack time. See [attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation) for how to increase it.


## Gauges

| Gauge | Strength’s share |
| --- | --- |
| Hit Point maximum | **STR ÷ 2** (plus Vitality’s larger share and **2 × level**) |
| Staminar Point maximum | **2 × STR** (plus **2 × level**). Exact cases on [SP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-capacity) |

These formulas determine the corresponding maxima shown on the HUD. [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) Strength is added to STR before the HP and stamina calculations. For the formulas, see [attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects). Exact combat tables stay in the rules reference.

More stamina means more [run](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) steps before the [Staminar Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp) bar empties. More Hit Point is a smaller slice than Vitality gives; consider Vitality when maximum HP is your main priority.

## Carry and heavier gear

The bag’s carry cap is **(STR + Angel STR + level) × 500**. See [carrying weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) for inventory management. For exact raw cases, see [carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity). Gold from a sale can fail if the coins would pass that cap.

An item cannot remain equipped if its weight is more than **STR × 100**. The shop prints the same gate in gold-weight units: **\*Your STR should be at least N to use this item.** N is the item’s weight ÷ 100.

Some armor adds an explicit minimum Strength requirement in addition to its weight requirement. If you do not meet both requirements, the item cannot remain equipped.

The starter **Dagger** is well under a create-minimum STR of 10. The Warrior template begins with **14 Strength**, which helps support heavier weapons and shields.

## Hitting things

| How you hit | What Strength does |
| --- | --- |
| Bare hands | Attack roll **1–(STR ÷ 12)**, at least **1**. |
| Sword / mace | **round(weapon roll × (1 + STR / 500))**, retaining fractions until the final rounding. |
| Bow | Extra **1–(STR ÷ 20)** on the shot. |

Weapon **Speed** on the shop card also shrinks as STR rises (**STR ÷ 13** off the listed speed). Each effective-speed step shortens each attack frame by **12 ms** ([weapon speeds](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-speeds)).

## Thresholds worth planning

| STR | Why it matters |
| ---: | --- |
| 10 | Minimum at creation. Dagger and first-hour carry. |
| 14 | Maximum at creation. Warrior / Priest start. |
| 12, 24, 36… | Unarmed dice steps. |
| 13, 26, 39… | Another point off weapon speed. |
| Weight ÷ 100 | Shop / equip floor for that piece. |
| 200 | Lifetime ceiling. |

Creation limits Strength to **14**. Later Level Up points (3 per level) are how STR climbs toward a two-handed or a heavy shield.
