# Shop inventories

This is every **shop-to-item** deal. For floors, see [shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shops). For how you click, see [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) and [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell). For quotes, see [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices). For charged totals, see [item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices).

Complete shop inventories are unconfirmed. A listed price does not establish that a shop sells the item.

## How a deal is allowed

You must be **inside** a shop-floor map (`gshop_*`, `bsmith_*`, or `gldhall_*`). A street click does not buy or pay.

| Direction | World check | List |
| --- | --- | --- |
| Buy | Inside a shop, enough Gold and inventory space | Select an item from **Trade**, then confirm the purchase |
| Sell | Shop floor, a sellable group, and a bag icon | No shelf. Up to **12** names |

A negative catalogue price is **not for sale**. The Helbreath client will not offer it. The world also ignores that buy.

Farm and city shops share the same shop selection, and farm and city smiths share the same smith selection. Guild Halls do not offer a Trade menu.

<a id="confirmed-shop-buys-5"></a>

## Food and arrow purchases

These food and arrow purchases have defined transaction behavior, but their presence in the **Trade** menu is unconfirmed. The listed base prices are before Charisma and war adjustments.

| List name | You receive | PRICE | Count |
| --- | --- | ---: | ---: |
| Baguette | `Baguette` | **5** | 1 |
| Meat | `Meat` | **10** | 1 |
| Fish | `Fish` | **30** | 1 |
| **10Arrows** | `Arrow` × **10** | See below | Pack |
| **100Arrows** | `Arrow` × **100** | See below | Pack |

**10Arrows** and **100Arrows** are **not** catalogue rows. `Arrow` costs **1**. The Helbreath pack-card **PRICE** is unconfirmed.

For dice, see [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food) and [arrows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Arrows).

**Quantity** is how many separate purchases you send. It will not pass the free [50 slots](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity).

## Tom buys

**Unconfirmed.** Tom's full inventory is not known. Do not treat the weapon or armor index as Tom’s shelf.

Check Tom's **Trade** menu for available equipment. A listed item price alone does not establish that Tom sells it.

## Not as Trade stock

These have a shop **price** or a message describing them as purchasable. They are **not** confirmed shelf rows.

| Name | Why it is not listed |
| --- | --- |
| `MagicNecklace(DF+10)` / `(DM+1)` / `(MS10)` / `(RM10)` | Craft starters. Purchase availability is unconfirmed |
| `AlchemyManual` / `ManufacturingManual` | Bowl / anvil refuse text only |
| `AresdenMinePotion` / `ElvineMinePotion` | Priced. Purchase availability is unconfirmed |
| Ordinary +0 weapons, Tom mail, shop clothes | Priced. Purchase availability is unconfirmed |
| `PoisonArrow` | NFS **5** |
| Named uniques | Keepers do not stock them |

## What you can sell

Any of the **10** shop floors will quote a bag icon that passes these filters. The keeper does not have to stock that name.

| Filter | Result |
| --- | --- |
| **Gold** | **You cannot sell gold.** |
| Groups **1–10**, endurance **0** | **You cannot sell exhausted items.** |
| Not a sellable group | **You can't sell this item here.** |
| Relic / special refuse | **You can't sell this item.** |
| Sell list already has **12** | **You cannot sell more than 12 items at the same time.** |
| Gold payout will not fit | Bag-full / weight lines |

| Family | Quote |
| --- | --- |
| Groups **11–50** | Half the catalogue price × count |
| Groups **1–10** | Half the catalogue price × remaining / maximum endurance × count, then a rare add ([selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values)) |

Travelers take **half of that already-halved** figure. Paid Gold is never below **1** and never above **1,000,000**. Charisma does **not** change a sell quote.

## Buy refuses

| Line | Meaning |
| --- | --- |
| **Not enough Gold.** | The bag pile is short |
| **You cannot buy anything because your bag is full.** | No free slot, or the next pile would pass Max.Load |

A not-for-sale name, a buy off a shop map, or an unknown catalogue name stays silent.

## Not a shop inventory

| Deal | Details |
| --- | --- |
| Clothes / tool / weapon repair | [Repair services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Repair-services) |
| Wizard Tower study | [Learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic) |
| Kennedy papers | [Guild services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Guild-services) |
| Gail’s Angel | [Angel items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Angel-items) |
| William teleport Gold | [Teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists) |
| Hero hall clothes | [Hero items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Hero-items) |
