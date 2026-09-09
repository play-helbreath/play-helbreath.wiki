# Crafting success

Crafting describes ingredient combinations and quality calculations. Successful recipe production is unavailable during ordinary play.

There is no F8 skill requirement. These rules apply when the recipe is available; normal availability of the listed vessel recipes is unconfirmed. An unavailable recipe reports **There is not enough material.**

## Order of checks

1. At least the first ingredient slot is filled. Empty later slots stay empty.
2. The six ingredient slots are sorted by item ID (high first) and matched as an **exact** twelve-cell list (ID, count, six times).
3. No match → **There is not enough material.** Parts stay.
4. A necklace is in a ingredient slot and contribution is under **10** → **There is not enough Contribution Point.** Parts stay.
5. Roll **1d100**. If the roll is **greater than** the row’s Difficulty, the mix fails. For how `1d100` expands, see [dice notation](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Dice-notation).

Listed rows use Difficulty **70**: success on **1–70**, fail on **71–100**.

The last matching row wins if two lists were identical.

## Failure

**Crafting failed.** Contribution does not move.

| Part | On a miss |
| --- | --- |
| **StoneOfMerien** | Always gone |
| Equip piece or material ware | Gone if **1d100 < Risk** |
| Stacked gem (consume) | Stays |

The loss check is strict: **1d100 < Risk**. Risk values **10**, **20**, **30**, and **40** therefore mean **9%**, **19%**, **29%**, and **39%** loss chances for each eligible part after the mix has already failed. Risk **0** means no such loss. Necklace steps use risks 10–40; Magin jewels use 30; plain wares use 0.

## Success

**Item manufacture success!** Every ingredient slot is spent (stacked gems lose their count; other parts are gone). A necklace also spends **10** contribution.

Exp stock gets **2d100** (**2–200**). It does not raise an F8 percent. City War rates can still multiply that stock ([event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-rewards)).

If the bag or Max.Load cannot take the piece, it lands at your feet and you see **You cannot carry anymore items.** Parts and contribution are already gone.

## Purity

| Mix | Purity written |
| --- | --- |
| Necklace (needs **10** contribution) | **0**. No purity field |
| Plain ware (no purity inputs) | **20 + 1d80** (**21–100**) |
| Magin jewel (wares with purity) | Mean of those purities, then **80%** of the mean plus **1d(the leftover 20%)** |

**StoneOfMerien** is treated as purity **100** when it is counted. Stacked gems and consume piles are not.

A non-zero purity stores that number on the piece. Max life is **300**.

## What is not in the roll

No Alchemy or Manufacturing mastery. No Charisma. No tool endurance spend. The vessel stays.


## Related reading

[crafting recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Crafting-recipes) · [crafting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Crafting)
