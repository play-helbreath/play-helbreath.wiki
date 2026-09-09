# SP regeneration

Living characters recover SP periodically. Strength, equipment, hunger, and status effects affect that recovery.

The catalogue spelling is **Staminar Point**. `÷` is integer divide (floor).

## Cadence

When hunger is **above 30**, the world waits **more than 10** seconds from the last SP clock (`1,000 × 10` ms).

When hunger is **0–30**, it waits extra **(30 − hunger)** seconds on that same clock. Hunger **20** is **+10** s (**20** s total). Hunger **0** is **+30** s, but the raise is skipped.

A potion or run step does **not** reset this clock.

## Who gets a raise

The tick is skipped if any of these is true:

- You are **dead** (killed).
- Hunger is **0**.
- You are using **Pretend-Corpse**.
- Init is not finished.

Walking and running do **not** stop the clock. A run can spend **1** on a step in the same window this tick adds.

## Amount

If current is already at the live maximum, nothing is added.

Otherwise, in order:

1. Roll **1–(VIT ÷ 3)**. Create VIT **10** is **1–3**.
2. If item **AddSP** is not 0, add **(AddSP ÷ 100) × total** (rare armor **SP recovery N%**).
3. Add the level band: **+15** at level **≤ 20**, **+10** at **≤ 40**, **+5** at **≤ 60**, else **+0**.
4. Add the total to current. Stop at the maximum.

There is no food SP stock and no Blood cut. Strength does not change the roll (it only builds the cap).

## Movement-use boundary

Each accepted **run** step costs **1**. Walk costs **0**. When current is **0**, a run click becomes a walk. This tick can refill from **0**; the next run step then spends again.

Helbreath **Ctrl+R** and Shift do not borrow from Hit Point. A firm-stamina drink can skip the run spend for a few seconds; that is a potion clock, not this tick.

Current **0** does not kill you.

## Worked cases

Well fed, no AddSP.

| VIT | Level | Helbreath dice | Band | Helbreath total |
| ---: | ---: | --- | ---: | --- |
| 10 | 1 | **1–3** | **+15** | **16–18** |
| 12 | 19 | **1–4** | **+15** | **16–19** |
| 12 | 21 | **1–4** | **+10** | **11–14** |
| 12 | 41 | **1–4** | **+5** | **6–9** |
| 12 | 61 | **1–4** | **+0** | **1–4** |
| 200 | 180 | **1–66** | **+0** | **1–66** |

Hunger stretch:

| Hunger | Extra | SP gap |
| ---: | ---: | ---: |
| 31–100 | **0** s | **10** s |
| 30 | **0** s | **10** s |
| 20 | **10** s | **20** s |
| 1 | **29** s | **39** s |
| 0 | **30** s | no raise |

## Related reading

[Staminar Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp) · [SP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-capacity) · [running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) · [hunger rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hunger-rules)
