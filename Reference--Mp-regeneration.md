# MP regeneration

Living characters recover MP periodically. Magic, equipment, hunger, and status effects affect that recovery.

`÷` is integer divide (floor). The unit is integer Mana Points.

## Cadence

When hunger is **above 30**, the world waits **more than 20** seconds from the last MP clock (`1,000 × 20` ms).

When hunger is **0–30**, it waits extra **(30 − hunger)** seconds on that same clock. Hunger **20** is **+10** s (**30** s total). Hunger **0** is **+30** s, but the raise is skipped.

A potion or spell does **not** reset this clock.

## Who gets a raise

The tick is skipped if any of these is true:

- You are **dead** (killed).
- Hunger is **0**.
- You are using **Pretend-Corpse**.
- Init is not finished.

Empty mana does **not** stop the clock. Current **0** is not death.

## Amount

If current is already at the live maximum, nothing is added.

Otherwise, in order:

1. Roll **1–(MAG + Angel MAG)**. There is **no** VIT-style floor.
2. If item **AddMP** is not 0, add **(AddMP ÷ 100) × total** (rare armor **MP recovery N%**).
3. Add the total to current. Stop at the maximum.

There is no food MP stock and no Blood cut. Memorial rings do not feed this bar.

Create MAG **10** rolls **1–10**.

## Maximum boundary

Current cannot pass the live maximum. A tick at full does nothing and sends no MP notify.

Current **0** only blocks the next spell that costs more than you have. This tick can fill from **0**.

## Worked cases

Well fed, no Angel, no AddMP. Helbreath range;

| MAG (+Angel) | Helbreath roll |
| ---: | --- |
| 10 | **1–10** |
| 12 | **1–12** |
| 14 | **1–14** |
| 200 | **1–200** |

Hunger stretch (same seconds as HP / SP):

| Hunger | Extra | MP gap |
| ---: | ---: | ---: |
| 31–100 | **0** s | **20** s |
| 30 | **0** s | **20** s |
| 20 | **10** s | **30** s |
| 1 | **29** s | **49** s |
| 0 | **30** s | no raise |

## Related reading

[Mana Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mp) · [MP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-capacity) · [hunger rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hunger-rules) · [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration)
