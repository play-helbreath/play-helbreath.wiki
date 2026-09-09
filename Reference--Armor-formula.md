# Armor formula

Armor and shields reduce physical damage after an attack hits. Their protection depends on the equipment and body location struck.

Calculate percentage products before discarding the fractional result. Where a separate integer division is shown, discard its fraction at that step. Absorption reduces a hit's damage; it does not turn a hit into a miss. Final damage has a minimum of **1**.

## Hit location

Helbreath rolls **1–10,000**. There is no “hit in the head” line.

| Roll | Chance | Location | Slot that soaks |
| --- | ---: | --- | --- |
| **1–4,999** | **49.99%** | Body | Body clothes |
| **5,000–7,499** | **25%** | Legs | Pants **+** leggings |
| **7,500–8,999** | **15%** | Arms | Arms |
| **9,000–10,000** | **10.01%** | Head | Helm |

An empty slot soaks **0**. A helm never answers a body roll. Neck, cape, boots, and rings are not on this table.

A full-body costume stores absorb on the full-body seat. The body roll reads the **body** seat only, so that costume does not answer this cut.

## Armor cut

The chosen slot’s absorb is catalogue **e2** (percent). Legs add pants e2 + leggings e2. Cap the percent at **80**.

**Armor cut = floor(percent × incoming power / 100)**. For example, 20% of 20 is 4; the percent is not truncated to zero before multiplication.

## Shield cut

A left-hand shield is a **second** check, not a fifth location.

Stored shield absorb = **listed defense − (listed defense ÷ 3)** (about **⅔**). Cap **80**.

Then roll **1–100**. If the roll is **at or under** F8 **Shield** mastery, **Shield cut = floor(absorb × current incoming power / 100)**.

A two-hand bow has no left hand, so no shield cut. A successful block can chip the shield ([combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability)).

## Who is subtracted

Rare **Physical Absorption** first calculates `floor(absorption percent × power / 100)`, divides that integer by **2**, and discards the remaining fraction. Subtract this reduction before calculating the shield cut; the armor cut was calculated from the earlier incoming power.

Then:

| Who hit you | What leaves |
| --- | --- |
| A player | Incoming − **(armor cut ÷ 2)** − **whole** shield cut |
| A creature | Incoming − **whole** armor cut − **whole** shield cut |

If the result is **≤ 0**, set **1**.

A target that slid one tile already halved raw power ([damage formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Damage-formula) step for **bNearAttack**). That is not a second armor roll.

## Worked cases

Incoming **20**. No AddAbsPD. No shield.

| Slot absorb | Attacker | Armor cut | Final |
| ---: | --- | ---: | ---: |
| 0 | either | **0** | **20** |
| 20% | player | **4** | **18** (`20 − 4÷2`) |
| 20% | creature | **4** | **16** |
| 80% | player | **16** | **12** (`20 − 16÷2`) |
| 80% | creature | **16** | **4** |

Shield absorb **20** (listed defense **30**: `30 − 30÷3`) and a successful Shield roll, no clothes: player attacker, incoming **20** → shield cut **4** → final **16**.

## Related reading

[damage formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Damage-formula) · [armor protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Armor-protection) · [defense formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Defense-formula)
