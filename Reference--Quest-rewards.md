# Quest rewards

Completed quests pay their listed rewards when you report to the appropriate NPC.

## When the reward is chosen

At offer, Helbreath rolls **1d3**. The selected reward stays fixed until completion or cancellation. Declining and asking again can produce a different reward.

The offer box does not print the prize.

## Completion states

| State | Experience | Gold | Contribution | Hold |
| --- | --- | --- | --- | --- |
| Accomplished, not Talked | — | — | — | Still held |
| Report a fixed experience reward | Listed amount before modifiers | — | Row amount | Cleared |
| Report a rolled experience reward | **1d(10 × level)** × amount before modifiers | — | Row amount | Cleared |
| Report a Gold reward, bag fits | — | Listed count | Row amount | Cleared |
| Report a Gold reward, bag or Max.Load fails | — | **0**. **You cannot carry anymore items.** | **0** | Stays accomplished |
| Civic **Cancel the Quest.** | — | — | — | Cleared |
| Accept a Crusade teleport mission | — | — | Listed **1** is never paid | Never held |

Either city’s William can pay a completed William mission, including one accepted while you were a traveler.

## Experience pay

Experience is credited at the usual **10-second** interval, which can print **Exp has been increased by Npoints.**

The prize page shows the **listed** or **dice** amount, not the post-scale stock.

| Scale | When |
| --- | --- |
| Level **1–80** | **(80 − level) × 0.025 + 1.025**. Level 1 is **3×** |
| Level **81+**, hall Talk | Listed / dice as-is |
| Talk from `arefarm` / `elvfarm`, **81–99** | **÷ 4** |
| Talk from those farms, **100+** | **÷ 10** |
| Party, scaled grant **≥ 10**, same map | Even split plus size bonus ([party experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party-experience)) |

The level / farm curve is the same owner as a kill ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)). William’s city hall is not a farm map.

Observation quests use the rolled experience reward and also grant **1 Contribution**.

## Gold pay

Ordinary hunting quests have two possible Gold rewards. Each pays its listed number of coins.

The receive check wants a **free** bag slot and remaining carrying capacity **even if** Gold would merge.

First band: **200** or **100**. Later bands: **400–18000** on [the catalogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-rewards).

**You got N Gold.** and **Prize: N Gold.**

## Contribution

Added only on a **successful** pay, on top of the slot. Everyday hunts **2–15** by band. Observe **1**. Crusade teleport missions grant no Contribution.

F5 shows the new total. The English client computes **Contribution ascent to N points.** and then inserts a blank line.

## Other rewards

No weapon, manual, or reputation prize. No civic **Take the Prize Gold.** wallet ([gold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gold)).

For Crusade teleport missions, travel to the target location is the reward.

## Repeat

A successful pay clears the hold. Talk again can offer a new matching row ([quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery)). There is no cooldown.

A Gold refuse keeps the same stored slot. Drop or deposit, then Talk again.

## Related reading

[quest rewards (catalogue)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-rewards) · [complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete) · [quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-rewards)
