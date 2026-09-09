# Sell an item

A **sell** turns a bag pile into **Gold** at **ShopKeeper-W** or **Tom**. The Shop counter is [shopkeeper services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper). Buying stock is [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy). The first-hour walk is [first sell](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-sell). This page is every quote rule and refuse. The visual guide sits on the [sell dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog).

Confirm only works **inside** a Shop or BlackSmith. A quote can be asked from the drag; the world will not pay you on the street.

## How you sell

Drag one icon onto the keeper and click **Sell**, or talk and fill a list of up to **12** names. Stacks ask how many. Confirm **Do you want to sell?** The box can say **Processing the item sale..**

## What the quote is

The card prints **Value: N Gold**. That is the payout, not the [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) **PRICE**.

| Family | How N is made |
| --- | --- |
| Goods (cloth, food, tools, tickets — catalogue groups **11–50**) | Half the catalogue price × count |
| Weapons and armor (groups **1–10**, including **Arrow**) | Half the catalogue price × **remaining endurance / maximum** × count, then a rare-attribute add |

Travelers (no city) take **half of that already-halved** figure. The paid pile is never below **1** Gold and never above **1,000,000**. Which prefixes exist is [rare items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items). For the multipliers, see [selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values).

Consume piles do not lose value from endurance. A weapon or armor at endurance **0** cannot be sold.

## Success

The pile leaves (or the count falls). You get bag Gold: **You got N Gold.** / **You got a Gold.**

## Why a sell can refuse

| Line | Meaning |
| --- | --- |
| **You cannot sell gold.** | Gold is the payout |
| **That is already on the list.** | Same bag slot twice |
| **You cannot sell more than 12 items at the same time.** | List is full |
| **You cannot sell exhausted items.** / **Item Name: You can't sell an exhausted item.** | Weapon or armor at endurance **0** ([item depletion](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depletion)) |
| **Item Name: You can't sell this item here.** | Not a sellable group |
| **Item Name: You can't sell this item.** plus **You should get a citizenship to sell this item.** | Special / quest refuse (and the citizenship pair) |
| **You can't sell anymore items because your bag is full.** / **Try again after removing weight off your bag.** | The Gold payout would not fit |

Relics and similar quest pieces are the “can't sell this item” case.
