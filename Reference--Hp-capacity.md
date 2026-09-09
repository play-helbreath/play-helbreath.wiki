# HP capacity

Maximum Hit Point determines how much HP your character can hold before healing stops.

`÷` is integer divide (floor). The unit is integer Hit Points.

## Formula

**Max HP = 3 × VIT + 2 × level + (STR + Angel STR) ÷ 2**

Then, if a worn Blood weapon is on:

**Max HP = Max HP − (Max HP ÷ N)**

`N` is that weapon’s special-effect number. `BloodSword`, `BloodAxe`, and `BloodRapier` all use **N = 5** (about one fifth off).

A divisor of **0** is ignored (no cut). The value is assigned, not added: two Blood names do not stack.

Angel Strength is added **before** the half. Vitality and Charisma have no Angel term.

F5 prints **current/maximum**. The create-screen preview uses the same line with level **1** (`+ 2` instead of `2 × level`).

## Current vs maximum

Current HP cannot sit above the maximum. A heal, potion, or regen tick that would pass it stops at the cap.

When the maximum falls (you spend Vitality, take off Strength, or put a Blood weapon on), current HP is cut to the new maximum if it was higher.

A potion result that would be **0** or below is floored at **1**. You stay up. That is a current floor, not a change to the maximum.

## Zero-HP boundary

Current HP **0** is death. A land that would go to **−3** becomes **0**, then death. Poison ticks stop at **1** and never do this.

The maximum itself does not fall to 0 on a legal character. Lowest create stack (VIT **10**, STR **10**, level **1**) is **37**. With Blood **÷ 5** that is **30**.

Restart after death fills current to the maximum in the game.

## Worked cases

| VIT | Level | STR (+Angel) | Blood N | Max HP |
| --- | ---: | ---: | ---: | ---: |
| 10 | 1 | 10 | — | **37** |
| 14 | 1 | 14 | — | **51** |
| 12 | 19 | 57 | — | **102** |
| 10 | 1 | 10 | 5 | **30** |
| 200 | 180 | 200 | — | **1,060** |
| 200 | 180 | 200 | 5 | **848** |

`12 × 3 + 19 × 2 + 57 ÷ 2 = 36 + 38 + 28 = 102`.

`1,060 − (1,060 ÷ 5) = 1,060 − 212 = 848`.

## Related reading

[Hit Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) · [death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution) · [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration)
