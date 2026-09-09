# SP capacity

Maximum Staminar Point determines how much SP your character can store for running, attacks, and other actions.

The catalogue spelling is **Staminar Point**. The unit is integer points.

## Formula

**Max SP = 2 × (STR + Angel STR) + 2 × level**

There is no Blood-style cut on this maximum. Vitality does not raise it (Vitality only feeds the regen tick).

F5 prints **current/maximum**. The create-screen preview uses the same line with level **1** (`2 × STR + 2`).

## Current vs maximum

Current SP cannot sit above the maximum. A green potion or regen tick that would pass it stops at the cap.

When the maximum falls (you spend Strength, or Angel comes off), current SP is cut to the new maximum if it was higher.

## Insufficient-SP movement

Current SP **0** does not kill you. You still walk, swing, and cast.

Each accepted **run** step costs **1**. When current is **0**, a run click becomes a walk. Shift or Helbreath **Ctrl+R** does not borrow from Hit Point.

A firm-stamina window lets a run step cost **0** for a short time. That is not a larger maximum.

Some shouts and later combat checks also want a few points on the bar. Those spends are not this capacity.

## Worked cases

| STR (+Angel) | Level | Max SP |
| --- | ---: | ---: |
| 10 | 1 | **22** |
| 14 | 1 | **30** |
| 57 | 19 | **152** |
| 200 | 180 | **760** |

`57 × 2 + 19 × 2 = 114 + 38 = 152`.

Lowest create stack (STR **10**, level **1**) is **22**. A Warrior template with more Strength simply holds a longer bar; a run still costs **1**.

## Related reading

[Staminar Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp) · [running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) · [SP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-regeneration)
