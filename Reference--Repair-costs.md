# Repair costs

Repairing an item restores its endurance for a Gold fee based on its value and missing durability.

`÷` is integer divide. `(short)` keeps the low 16 bits of the credit.

## Who quotes

A quote is accepted from **Tom** or **ShopKeeper-W**. Confirm only pays **inside** a Shop or BlackSmith.

| Group | Keeper |
| --- | --- |
| **1–10** (weapons, armor, Hoe, PickAxe, **Arrow**) | **Tom** only |
| **11–13** and **43–50** (clothes, **FishingRod**) | **ShopKeeper-W** only |

A potion stored as group **11** uses the shop door. Most food does not.

Wrong keeper: **Item Name: You can't repair this item here.**

Not in those groups (Santa **15**, bowls, Gold, relics, most food): **Item Name: You don't have to repair this item.**

Kennedy does not repair.

Charisma, Crusade, and Heldenian do **not** change this cost. Rare prefixes do **not** add.

## Formula

**Half** = catalogue **÷ 2**.

| Endurance | Cost |
| --- | --- |
| **0** | Half |
| Some left | Half − credit |
| Full | **0** |

**Credit** = `(short)((remain ÷ max) × 0.5 × catalogue)`.

Max **0** is treated as **1**.

Confirm still prints **Item Name: repaired.** when the cost is **0**.

## Worked Dagger

Catalogue **25**, max **300**. Half **12**.

| Remain | Credit | Cost |
| ---: | ---: | ---: |
| 300 | 12 | **0** |
| 150 | 6 | **6** |
| 1 | 0 | **12** |
| 0 | (broken path) | **12** |

A new Dagger that has not been swung quotes **Cost: 0 Gold**.

## What you pay

The card **Cost: N Gold** is this number. Confirm takes that Gold and writes endurance to the catalogue maximum.

**Not enough Gold.** leaves the piece chipped.

A street confirm is silent. The Gold stays.

There is no quantity box. One icon is one repair.

## Related reading

[repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) · [repair services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Repair-services) · [item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices) · [selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values)
