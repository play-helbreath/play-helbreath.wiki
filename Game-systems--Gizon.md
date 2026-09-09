# Gizon

**Gizon** is the leftover point pool you start earning after ordinary [levels](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling) stop at **180**. The Helbreath windows also call the same number **Majestic Points**. How those points move three placed stats is [state-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points). For the exact 607 gate, see [state-change point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--State-change-points). The item-upgrade loop is [Majestic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Majestic). The visual guide sits on the [upgrade dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Upgrade-dialog).

## How you enter

Stay at level **180** ([level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits)) and keep earning [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience). When the total would have been enough for level **181** (**122,919,139**; every row is [experience and level table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Experience-levels)), Helbreath:

1. Clamp experience back to the level-180 total (**119,633,989**).
2. Add **1** Gizon, unless you already hold **150**.
3. Notify **Item upgrade is possible.**

You do not gain another ordinary level. You do not get **3** LU from that overflow. The yellow **Level Up** label does not come back from Gizon itself.

A new character starts at **0**. The count is saved with the character.

## How you spend

| Spend | Cost | What you get |
| --- | --- | --- |
| State-change | **1** | Remove 3 placed attributes, refund 3 LU |
| Majestic item upgrade (F6 bag → Gizon strip) | The recipe’s Majestic cost (often more than 1) | A stronger or changed item |
| Gail’s Angelic Pendant | **5** | A new **AngelicPandent** (STR / DEX / INT / MAG) |

A refused state-change or a refused Majestic upgrade (not possible / not enough leftover) does not take the point. An Angel pendant miss still spends **1**.

## Limits

- Floor **0**. You cannot go negative.
- Ceiling **150**. Extra overflow after that is wasted.
- You can hold Gizon before you have spent every LU point. You cannot **state-change** until the six attributes total **607**.
- Logging out keeps the leftover.
