# Hunger rules

Hunger ranges from **0 to 100** and affects regeneration and combat as it falls. There is no hunger bar. For how to find and use food, see [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger). For per-name dice, see [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food). For the HP clock, see [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration). For the MP clock, see [MP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-regeneration). For the SP clock, see [SP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-regeneration).

The unit is an integer **0–100**.

## Range

| Limit | Value |
| --- | ---: |
| Floor | **0** |
| Ceiling | **100** |
| Character creation / Restart | **100** |

Eating cannot raise hunger above 100 or lower it below 0.

## Drain

Every **60** seconds, while you are alive, the world subtracts **1** (not below **0**). For that wait, see [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence).

Characters **below level 20** and dead characters do not lose hunger.

## Food

Food adds to the count, up to **100**.

Each food has its own recovery dice.

**You ate …**. Potions do not feed. Standing still does not feed. **Create-Food** drops a pile; it is not a hidden fill.

The same bite also adds to stored HP recovery, up to **500**.

## Lines

While you are alive, low hunger produces the following messages:

| Hunger | Line |
| --- | --- |
| **40–31** | No warning during ordinary hunger drain |
| **30–26** | No warning |
| **25–21** | **You are hungry...** |
| **20–16** | **You are very hungry...** |
| **15–11** | **You are starving...** |
| **10–0** | **You are starving to death!!!** |

The first warning appears at **25** hunger in the event list.

## Regen

| Hunger | HP / MP / SP clocks |
| --- | --- |
| **31–100** | Normal gaps (15 / 20 / 10 s) |
| **1–30** | Each clock waits extra **(30 − hunger)** seconds |
| **0** | No regen tick |

At hunger **20** the extra wait is **10** s. At **1** it is **29** s. Pretend-Corpse also pauses regen, even at **100**. Dead characters do not regenerate.

Exact amounts stay on the regen guide.

## Combat

After a swing or spell has already connected, hunger **≤ 10** or current SP **0** can still refuse the land: about **1 in 10**.

## Worked drain

A level-**20** character at **100**, eating nothing:

- Minute **70**: hunger **30**. Silent.
- Minute **75**: hunger **25**. **You are hungry...**
- Minute **90**: hunger **10**. **You are starving to death!!!**
- Minute **100**: hunger **0**. Regen stops.

A character below level **20** does not experience this hunger drain.
