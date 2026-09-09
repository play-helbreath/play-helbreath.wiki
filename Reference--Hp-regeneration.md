# HP regeneration

Living characters recover HP periodically. Attributes, food recovery, hunger, and status effects change the amount or timing.

`÷` is integer divide (floor). The unit is integer Hit Points.

For the world clock, see [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence).

## Cadence

When hunger is **above 30**, the world waits **more than 15** seconds from the last HP clock (`1,000 × 15` ms).

When hunger is **0–30**, it waits extra **(30 − hunger)** seconds on that same clock. Hunger **20** is **+10** s (**25** s total). Hunger **0** is **+30** s, but the raise is skipped.

A potion, Heal, or Restart does **not** reset this clock.

## Who gets a raise

The tick is skipped if any of these is true:

- You are **dead** (killed).
- Hunger is **0**.
- You are using **Pretend-Corpse**.
- Init is not finished.

Poison does **not** stop the clock. You can rise while **Poisoned**. Poison itself stops at **1** and never does this tick’s job.

## Amount

If current is already at the live maximum, nothing is added. Food **HP stock** is still cleared.

Otherwise, in order:

1. Roll **1–VIT**, then floor at **VIT ÷ 2**.
2. If a worn Blood weapon is on (`N = 5`), cut that roll: **roll − (roll ÷ N)**.
3. Add food **HP stock** (cap **500**).
4. Add worn static stock (`ThirdMemorialRing` **+10**, `5thAnniversary` **+20**, while on).
5. If item **AddHP** is not 0, add **(AddHP ÷ 100) × total** (rare armor **HP recovery N%**).
6. Add the total to current. Stop at the maximum.

Then **HP stock** is cleared, even when you were already full. Static stock is **not** cleared; it is rebuilt from what you are wearing.

Create VIT **10** rolls **5–10** (floor **5**). VIT **12** rolls **6–12**.

## Zero-HP boundary

This tick does **not** kill you. The roll is positive on a legal character (create floor **5**). After the add, current **≤ 0** would be forced to **0**, but a normal raise never gets there.

The tick does **not** run while you are dead, so it cannot fill a corpse. A land that already set current to **0** is [death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution) before the next clock.

A potion that would compute to **0** is floored at **1**. That is a drink floor, not this tick.

## Worked cases

Well fed, no Blood, no stock, no AddHP. Helbreath range;

| VIT | Floor | Helbreath roll |
| ---: | ---: | --- |
| 10 | **5** | **5–10** |
| 12 | **6** | **6–12** |
| 14 | **7** | **7–14** |
| 200 | **100** | **100–200** |

Blood **N = 5** on a floor-**5** roll: `5 − (5 ÷ 5) = 4`.

Hunger stretch:

| Hunger | Extra | HP gap |
| ---: | ---: | ---: |
| 31–100 | **0** s | **15** s |
| 30 | **0** s | **15** s |
| 20 | **10** s | **25** s |
| 1 | **29** s | **44** s |
| 0 | **30** s | no raise |

## Related reading

[Hit Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) · [HP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-capacity) · [hunger rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hunger-rules) · [regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Regeneration)
