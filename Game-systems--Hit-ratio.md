# Hit ratio

**Hit ratio** is your accuracy pool. It is not printed on F5. You feel it as more numbers floating, or more empty poses. How the other side avoids you is [defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio). What happens after a land is [damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution).

This page is what builds your pool, where it is compared, and which swings use it. For exact rebuild order, see [hit formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hit-formula).

## What goes into the pool

Every physical swing starts with **+50**.

Then Helbreath adds:

| Source | When |
| --- | --- |
| The weapon’s related skill mastery | Dagger → Short-Sword, bow → Archery, and so on. Rebuilt when you equip |
| **Hand-Attack** mastery | [Unarmed](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unarmed-combat) only (no weapon skill on the doll) |
| **DEX − 50** | Only when Dexterity is **above 50** ([Dexterity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dexterity)) |
| Item **AR** (attack rating) | Rare **Hitting Probability** and other special-effect gear ([rare items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items)) |
| Super Attack extras | **+100**, plus the family bonuses on the melee and bow pages |
| Dash attack | **+20** in the game |
| Bow weather | Light rain about **−5%**, heavier **−10%**, storm **−25%** of the current pool. Maps: [map weather](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-weather); clocks [weather schedule](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weather-schedule) |

A skill drain that hits the row your weapon uses also subtracts from the stored pool.

## Where it is compared

For the target-hit compare, see [defense formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Defense-formula). The world builds a **target hit** percent:

**(your hit ratio ÷ their defense ratio) × 50**

That percent is clamped **15–99**. A Helbreath swing then rolls **1–100**. If the roll is **at or under** target hit, the swing lands.

Hitting someone from [behind](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements) halves **their** defense first, so target hit goes up. That is not a change to your pool. A creature’s own accuracy is a catalogue hit ratio ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)).

## Which attacks use it

| Action | Uses this pool? |
| --- | --- |
| Unarmed, melee, bow | Yes |
| Super Attack versions of those | Yes, with the extras above |
| Ordinary magic | No. That pool is [magic in combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat) |
| Peace / out of range / no target | No comparison. The swing never gets this far |

A would-be Helbreath land can still fail: hunger **10** or below, or **0** Staminar Point, has a **1 in 10** chance to waste the hit. That is not a hit-ratio change. Eat, or wait for SP.

## What you see

F5 does not show the number. A land is a floating damage figure (and sometimes **Critical!**). A miss is the pose and no number.

Raising the weapon skill, wearing the matching piece, and (in the game) putting Level Up points into Dexterity past **50** are the honest ways to see more lands. Exact tables stay in the [Game Rules Reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables).
