# Inventory capacity

The bag has two limits. One is **how many different piles** you hold. The other is **how heavy** they are. [Item properties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-properties) are the per-icon numbers. This page is whether the next pile fits.

How F6 looks is [inventory display](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Inventory-display) and the [inventory panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). How a stack merges is [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks).

## Fifty piles

For limits, see [inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits).

Helbreath allow **50** occupied slots. A worn piece still uses one of those fifty even though F6 hides it. A consume or arrow stack is **one** slot no matter how large the count. Eat potions do not merge ([item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks)).

A 51st **new** pile is refused. Adding more Gold onto Gold you already hold does not need a new slot.

Howard’s warehouse is a second list. It does not free these fifty until you deposit.

## Carry weight

[Carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) is the kilo lid. A pickup that would pass Max.Load is refused even if a slot is free.

## What you see when it fails

| Action | Helbreath line |
| --- | --- |
| Pick up | **You can't carry anymore items.** / ** Your bag is full.** |
| Shop [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) | **You cannot buy anything because your bag is full.** |
| Shop [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) (bag already tight) | **You can't sell anymore items because your bag is full.** / **Try again after removing weight off your bag.** |
| Warehouse [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) (50 piles) | **You cannot withdraw the item because your bag is full.** |
| William quest Gold | **You cannot carry anymore items.** Mission stays ([quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-rewards)) |
| Someone [gives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) you a pile | **Name: dropped to the ground. Unable to transfer to you.** |
| Player [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange) (no free slot after swap) | **You can't carry anymore items.** / ** Your bag is full.** (pile at your feet) |

The pile stays on the ground, in the shop, or in the warehouse. It is not deleted.

## What frees a slot

| Action | Slots |
| --- | --- |
| Use or eat the last count | One slot opens |
| Drop, sell, or give the icon | One slot opens |
| Deposit at Howard | One slot opens |
| Wear a piece | Slot count stays **50**; F6 just hides that icon |
| Death drop | One slot can open ([drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)) |

[Release](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Release) puts the icon back in the picture. It does not create a 51st slot.
