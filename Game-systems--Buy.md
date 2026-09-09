# Buy an item

A **buy** is talking to a merchant and paying bag **Gold** for a listed row. The Shop counter is [shopkeeper services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper). Selling loot is [first sell](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-sell) (the sell guide). Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). This page is one purchase. The visual guide sits on the [shop dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shop-dialog).

You must be **inside** a Shop or BlackSmith. The world ignores a buy on the street.

## How you buy

1. Step into the Shop (`gshop_…`) or BlackSmith (`bsmith_…`).
2. Talk to **ShopKeeper-W** or **Tom**.
3. Helbreath says **Talking to Shop Keeper...** / **Talking to Blacksmith Keeper...** and opens the stock list.
4. Click a name. The card shows **ITEM**, **PRICE** (**N Gold**), **Weight**, and the usual inspect lines (damage, defence, **Available for above …**).
5. Set **Quantity** if you want more than one.
6. Confirm **Purchase**.

## Stock and quantity

Each building has its own list. For rows, see [shop inventories](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shop-inventories). A name whose catalogue price is negative is **not for sale** (the world ignores that click).

**Quantity** is how many **separate** purchases you send. A Dagger × 5 is five icons. Gold, arrows, and other consume piles merge ([item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks)).

Two list names are bundles, not five clicks:

| List name | What lands in the bag |
| --- | --- |
| **10Arrows** | **Arrow** × 10. Pile dice on [arrows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Arrows) |
| **100Arrows** | **Arrow** × 100 |

The card will not let Quantity pass the free [50 slots](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity).

Spells, guild papers, and Angel pendants are other counters, not this stock list.

## Price

The card **PRICE** is an estimate. Charisma cuts the Gold you actually pay ([Charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma): **(CHR − 10) ÷ 4** percent, floor at half the catalogue minus **1**). A Crusade winner’s city can pay a little less; a Heldenian loser can pay double. For exact totals, see [item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices). For those war cuts also, see [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices) and [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards).

Gold comes out of the bag pile. If the pile hits **0**, that icon is gone.

## Success

**You bought a Dagger with 25 Gold.** (the paid amount, after discount). The new icon sits at the usual [bag pixel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering).

## Why a buy can refuse

| Line | Meaning |
| --- | --- |
| **Not enough Gold.** | The bag pile is short |
| **You cannot buy anything because your bag is full.** | 50 slots, or the next pile would pass Max.Load |

A not-for-sale name, a buy sent off a shop map, or a name the catalogue does not know stays silent. The Gold stays.
