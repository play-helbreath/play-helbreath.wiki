# Item durability

**Durability** is the **Endurance** number on a piece. Current is how much life is left. Maximum is the full count a new or repaired piece has. This page is that pair: how you read it, what lowers it, what fills it, and why it matters before it hits **0**. Zero itself is [item depletion](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depletion).

Eat potions, **Gold**, and arrows use a **count**, not this number. Empty-quiver and empty-stack lines are not Tom’s job.

## Where you see it

| Surface | What it prints |
| --- | --- |
| F6 inspect | **Endurance: N** (current only) |
| Tom / shop repair quote | **Endurance: N** |
| [Exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange) hover | **Endurance: current/max** |

A shop buy and a fresh create start at maximum. After [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) the current count is maximum again.

There is no “your Dagger wore down” line on each chip. Open inspect if you want the number.

## Why it matters

Until the count hits **0**, weapon dice and soak do **not** shrink with endurance. The number still matters:

| System | How endurance is used |
| --- | --- |
| [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) weapons and armor | Price scales with remaining / maximum. **0** will not sell |
| [Repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) | Cost is the missing life. Full is **Cost: 0 Gold** |
| Wearing or using | **0** refuses ([item depletion](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depletion)) |

A piece whose **maximum** is **0** never wears and never needs Tom. The starter Dagger is not that kind of piece.

[Rare](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items) **Strong** and **Ancient** change the maximum (**Endurance +N%**). The inspect number is still the current count.

## What lowers it

| Source | What Helbreath does |
| --- | --- |
| A fight land or shield block | [Combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability). Usually **−1**. Weather can add more on swords. Travelers skip this wear |
| A skill tool (**FishingRod**, pickaxe, and the other skill-use tools) | **−1** when the use is accepted, if maximum is not **0**. The last point is spent on that click; the gather does not start |
| Page-Up specials that strip or exhaust | [Special abilities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities). One of them sets the attacker’s weapon to **0** |
| Some hostile magic | Chips worn armor on an enemy-city target |

Warehouse storage does **not** chip or refill. Walking does not chip.

## What fills it

| Action | Result |
| --- | --- |
| [Repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) at Tom or the shop lady | Current becomes maximum |
| Buy or otherwise obtain a new piece | Starts at maximum |
| Login with current above maximum | Helbreath clampss current down to maximum |

Helbreath also restores a **0**-endurance **ZemstoneofSacrifice** to **1** on login so that prize is not left dead.
