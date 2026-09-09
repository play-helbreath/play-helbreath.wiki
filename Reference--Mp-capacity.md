# MP capacity

Maximum Mana Point determines how much MP your character can store for magic.

`÷` is integer divide (floor). The unit is integer Mana Points.

## Formula

**Max MP = 2 × (MAG + Angel MAG) + 2 × level + (INT + Angel INT) ÷ 2**

There is no Blood-style cut on this maximum. Mana-save gear and the Mana slate change the **cost**, not the cap.

F5 prints **current/maximum**. The create-screen preview uses the same line with level **1** (`+ 2` instead of `2 × level`).

## Current vs maximum

Current MP cannot sit above the maximum. A blue potion or regen tick that would pass it stops at the cap.

When the maximum falls (you spend Magic or Intelligence, or Angel comes off), current MP is cut to the new maximum if it was higher.

## Insufficient-MP boundary

Current MP **0** does not kill you. You walk and swing as usual.

A spell starts only when current MP is **at least** the computed cost ([mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs)). **Magic-Missile** needs **8** on the raw catalogue (more with safe-attack). Short MP:

- Helbreath blocks the click. No line.

The bar is not spent on a refused click.

## Worked cases

| MAG | Level | INT (+Angel) | Max MP |
| --- | ---: | ---: | ---: |
| 10 | 1 | 10 | **27** |
| 14 | 1 | 14 | **37** |
| 10 | 19 | 20 | **68** |
| 200 | 180 | 200 | **860** |

`10 × 2 + 19 × 2 + 20 ÷ 2 = 20 + 38 + 10 = 68`.

Lowest create stack (MAG **10**, INT **10**, level **1**) is **27**. Circle 1 already asks for **8–18**.

## Related reading

[Mana Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mp) · [mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs) · [MP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-regeneration)
