# Damage formula

Physical attack power starts with a weapon or unarmed roll, then changes through Strength, attack bonuses, and the target's defenses. This page follows the order of those calculations. [Hit and defense](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Defense-formula) determine whether an attack connects; [armor and shields](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Armor-formula) reduce the damage afterward.

Keep separate **S** and **L** values for small-or-medium and large targets. Players use S. The weapon's two rolls can differ even when their listed dice are identical.

Here, **floor(x)** removes the fractional part of a nonnegative number. **round(x)** means `floor(x + 0.5)`. Divisions inside a floor or round retain their fractions until that operation.

## Family start

| Attack | Initial power |
| --- | --- |
| Unarmed | Roll `1d floor(STR / 12)`; use at least **1** power. S and L start with the same result. |
| Melee weapon | Roll the appropriate weapon dice and add their listed bonus, then calculate **round(roll × (1 + STR / 500))**. |
| Bow | Roll the appropriate weapon dice and listed bonus, then add `1d floor(STR / 20)`. |

The melee Strength adjustment keeps the fraction of STR / 500. For example, STR **24** adds **4.8%**, not 4%. Angel Strength does not enter this physical damage calculation. If an unarmed or bow bonus has fewer than one die face, that dice call contributes zero; player attack power is then raised to at least 1.

Creatures begin with their own attack dice. The player-only bonuses below do not apply to ordinary creature swings.

## Ordered adds

For a player attack, apply the following in order:

1. Enforce any minimum and maximum attack power supplied by a custom-made weapon.
2. In **Middleland**, **Middleland 2**, and **Icebound**, increase S by `floor(S / 5)`, then increase L by **floor(the updated S / 5)**. The large-target bonus therefore depends on the small-target roll.
3. Add **5** for the matching warrior Hero set. Apply any applicable named equipment bonuses, such as daytime, nighttime, or reputation bonuses; see [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items).
4. For a **Super Attack**, first add **round(power × level / 100)** to each power value. Then apply the weapon-family Super bonus below.
5. Apply any dash bonus below.
6. Against a player whom [safe-attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) permits you to hit, halve each power value, rounding down. Safe-attack mode can prevent an attack against other players altogether.
7. Apply **Berserk × 2** to an ordinary attack. A Super Attack does not receive this doubling.
8. Add fixed physical damage from equipment.
9. If a melee attack catches a target that has moved to an adjacent tile, halve each power value, rounding down.
10. Against a player, subtract `1d floor(VIT / 10) − 1`, with a separate roll for S and L.
11. Keep player attack power at least **1**. Creature attack power may be **0** at this stage.

Next make the target-hit roll. A successful player attack can still fail with a **1 in 10** chance when hunger is **10 or less** or stamina is empty.

For an attack that connects, continue in this order:

1. Add the [combo bonus](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Combo-rules), including any equipment bonus to consecutive attacks.
2. Add a rare Critical weapon's extra damage if this is a Super Attack.
3. In a fight zone, add **floor(power / 3)**.
4. During Crusade, a soldier attacking a player doubles power at level **80 or below**; adds **floor(7 × power / 10)** at levels **81–100**; or adds **floor(power / 3)** above level **100**.
5. Apply any applicable Justice weapon bonus against a player with negative reputation.
6. Apply [physical absorption, armor, and shields](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Armor-formula) in their stated order.

Because these steps contain rounding, changing their order can change the final damage.

## Super and dash extras

These Super bonuses come **after** the level-based increase. Percentage additions round down.

| Weapon skill | Additional Super damage | Dash damage |
| --- | --- | --- |
| Archery | Add **floor(power / 10)** | None |
| Short-Sword | **Double** power | None |
| Long-Sword | Add **floor(power / 10)** | Add **floor(power / 10)** |
| Axe-Attack | Add **floor(power / 5)** | Add **floor(power / 5)** |
| Hammer | Add **floor(power / 5)** | Add **floor(power / 5)** |
| Staff-Attack | Add **floor(power / 5)** | None |
| Hand-Attack | No family addition | None |

Super Attacks also improve hit rating; see [hit formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hit-formula).

## Worked cases

Unless a row says otherwise, these examples exclude map, Hero, equipment, Super, dash, Berserk, combo, safe-attack, and armor adjustments. A player target with VIT **10** subtracts **0**.

| Setup | Result |
| --- | --- |
| Unarmed, STR **10** | **1** power after the minimum is applied. |
| Unarmed, STR **24** | **1–2** power. |
| Melee roll **10**, STR **50** | `round(10 × 1.1)` = **11**. |
| Melee roll **11**, STR **24** | `round(11 × 1.048)` = **12**. |
| Bow roll **8**, STR **20** | `8 + 1d1` = **9**. |
| Short-Sword Super Attack, level **50**, melee roll **10**, STR **50** | Strength gives **11**; the level bonus adds `round(11 × 0.5)` = **6**; the family doubles **17** to **34**. |
| Middleland, initial S **24** and L **10** | S becomes `24 + floor(24 / 5)` = **28**; L becomes `10 + floor(28 / 5)` = **15**. |

These values are attack power at the stated stage, not guaranteed HP loss. A target can evade the attack or reduce its damage.
