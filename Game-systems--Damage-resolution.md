# Damage resolution

A swing that already [landed](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio) still has to become Hit Point loss. A miss never reaches this page. How [armor](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) picks a piece to soak is the combat guide. This page is the order after a land, and what you see. For exact raw cases, see [damage formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Damage-formula).

## The order

1. Start from the attack’s power.
2. Helbreath adds bonuses.
3. Cuts come off (safe-attack, Vitality, armor).
4. The world floors the result.
5. That number leaves the target’s [Hit Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp).
6. Nearby figures see a floating label.

If hunger is **10** or below, or Staminar Point is **0**, a Helbreath land still has a **1 in 10** chance to waste here. Eat, or wait for SP.

## Base power

The first number is the attack you already chose:

| Attack | Helbreath start |
| --- | --- |
| [Unarmed](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unarmed-combat) | **1–(STR ÷ 12)**, at least **1** |
| [Melee](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Melee-weapon-combat) | Weapon dice + bonus, then **+(STR / 5)%** |
| [Bow](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ranged-attacks) | Weapon dice + bonus + **1–(STR ÷ 20)** |

Players and small-or-medium creatures use the **small** dice. **Large** creatures use the large dice. That is why the same Dagger does not always print the same number.

A creature’s swing uses its catalogue dice instead of a player weapon ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)).

## Bonuses

These sit on top of that start. They do **not** change target hit.

| Bonus | When |
| --- | --- |
| Super Attack extras | Super is on and a charge is left. Family extras stay on the melee and bow pages |
| **Berserk** × **2** | Ordinary swing only. Super is **not** doubled. The flag is [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) |
| Dash extras | A dash attack |
| Combo | Successive lands add a little. The chain is [combo attacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combo-attacks) |
| Item physical add | [Rare](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items) / add-effect gear |
| **middleland**, **2ndmiddle**, **icebound** | **+20%** |
| Fight zone | About **+⅓** |
| [Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) | **Half** against a legal target |

## Cuts

| Cut | When |
| --- | --- |
| Target slid one tile | Half. Helbreath still follows the object one square |
| [Vitality](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Vitality) absorb | Helbreath: **(1–(VIT ÷ 10)) − 1**. |
| Armor and shield soak | [Armor protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Armor-protection). Player swings keep at least **1** |
| Extra physical absorb | Rare **Physical Absorption** ([rare items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items)) |

A player swing cannot finish below **1**. A creature swing can finish at **0** (a dummy poke).

A target that slid farther than one tile is a miss, not a cut. That is still [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection).

## What you see

The target’s red number drops. Nearby clients float a label:

| Field the world sent | Label |
| --- | --- |
| A positive amount | **-NPts** (death: **-NPts!**) |
| Not a positive amount | **Critical!** |

Ordinary first-hour lands print **-NPts**. **Critical!** is the client’s label when that field is not a positive number (a death with **0**, or a wrapped / negative short). The letters get larger around **12** and again around **40**.

A hit of **40** or more ( **60** in a fight zone) can shove the target one tile. The target also gets an HP notify. Every **15** lands on a Helbreath target can bank a Super Attack charge.

A change of **10** or more also prints **HP has been decreased by Npoints.** on the target.

Zero Hit Point is death . Exact tables stay in the [Game Rules Reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables).

For how the target flinches, see [damage poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Damage-poses). For where **-NPts** sits among other confirms, see [action feedback](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Action-feedback).
