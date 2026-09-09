# Selling values

Selling an item pays a Gold quote based on its listed value, category, durability, rare properties, and your citizenship. For how you click, see [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell). For the teaching quote, see [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices). For buy totals, see [item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices).

`÷` below means integer division, except for the remaining-durability ratio, which keeps its fraction until the stated truncation. `(int)` drops the fraction.

## Who quotes

**ShopKeeper-W** and **Tom** quote sales. Complete the sale inside an eligible merchant interior.

Both keepers use the **same** number. The shelf does not have to stock the name.

Charisma does **not** change a sale. Crusade and Heldenian do **not** change a sale.

## Family

The catalogue **group** picks the formula.

| Group | Family | Base quote |
| --- | --- | --- |
| **1–10** | Weapons, armor, shields, bows, wands, **Arrow** | Endurance half, then rare adds |
| **11–50** | Cloth, food, potions, tools, tickets, papers | Catalogue **÷ 2** × count |
| Other | Relic and leftovers | No quote. **You can't sell this item here.** |

A negative catalogue price still has a stored size. Sell uses that absolute number.

Gold cannot be sold: **You cannot sell gold.**

## Goods (11–50)

**Quote** = **(catalogue ÷ 2) × count**.

Endurance is ignored. Eat and consume piles use the count you set.

| Sale | Catalogue | Count | Citizen quote |
| --- | ---: | ---: | ---: |
| RedPotion | 20 | 1 | **10** |
| RedPotion | 20 | 2 | **20** |
| Baguette | 5 | 1 | **2** |

## Weapons and armor (1–10)

Need current endurance **> 0**. Endurance **0** is **You cannot sell exhausted items.**

**Life quote** = `(int)((remain / max) × 0.5 × catalogue) × count`.

Here `remain / max` is a fractional ratio: **150 / 300 = 0.5**. Truncate only after multiplying by half the listed value. A maximum durability of **0** is treated as **1**.

Then each present rare word adds on that life quote (primary, then the extra line). Then the traveler cut and the clamp.

| Sale | Remain / max | Catalogue | Citizen quote |
| --- | --- | ---: | ---: |
| Full Dagger | 300 / 300 | 25 | **12** |
| Half Dagger | 150 / 300 | 25 | **6** |
| Full Arrow × 10 | 10 / 10 | 1 | **1** (floor) |

`Arrow` is group **4**, not goods. Full life on price **1** is `(int)0.5 = 0`, then the floor **1** for the whole pile.

## Rare add

Only groups **1–10**. Each word:

1. **Raw** = `(int)(life quote × multiplier × (100 + grade %) ÷ 100)`
2. **Add** = raw − (raw **÷ 3**)
3. Life quote += add

That is “keep about **two thirds** of the raised figure.”

### Prefix multiplier

| Prefix | Multiplier |
| --- | ---: |
| **Light** / **Strong** | 2 |
| **Agile** | 3 |
| **Critical** (weapon) | 4 |
| **Sharp** | 5 |
| **Poisoning** | 6 |
| **Righteous** | 15 |
| **Ancient** | 20 |
| Other primary (wand **Special**, leftover curse) | 1 |

### Extra-line multiplier

| Extra line | Multiplier |
| --- | ---: |
| **Poison Resistance** / **Gold+N%** | 2 |
| **Hitting Probability** / **Defense Ratio** / HP, SP, MP recovery / **Magic Resistance** | 4 |
| **Physical Absorption** / **Magic Absorption** / **Consecutive Attack** / **Experience+N%** | 6 |

For what the words *do* when worn, see [rare items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items).

### Grade percent

The stored grade is **1–13**. Slime-tier through Zombie-tier kills cap the roll at **7**.

| Grade | Percent |
| ---: | ---: |
| 1 | 10 |
| 2 | 20 |
| 3 | 30 |
| 4 | 35 |
| 5 | 40 |
| 6 | 50 |
| 7 | 100 |
| 8 | 200 |
| 9 | 300 |
| 10 | 400 |
| 11 | 500 |
| 12 | 700 |
| 13 | 900 |

Full Dagger (**12**) with **Light** grade **1**: raw **26**, add **18**, quote **30**.

No prefix: no add.

## Traveler and clamp

After the family formula (and rare adds):

1. Traveler (side **NONE**): quote **÷ 2**.
2. If quote **≤ 0**: **1**.
3. If quote **> 1,000,000**: **1,000,000**.

A citizen full Dagger is **12**. A traveler is **6**.

Hunters keep the citizen quote.

## What the card prints

**Value: N Gold** is this quote. Confirm pays that same *N* (**You got N Gold.**).

Exceptionally large durability-adjusted values can differ between the displayed quote and the paid amount. This discrepancy is unconfirmed in ordinary sales.

A quote can be asked from a street drag. Confirm on the street is silent.

## Weight refuse

The overweight lines are **You can't sell anymore items because your bag is full.** / **Try again after removing weight off your bag.**

A sale quote can report a weight refusal even when the character is below Max.Load. The conditions behind that message are uncertain; use the displayed merchant response rather than assuming that every refusal means you are overweight.
