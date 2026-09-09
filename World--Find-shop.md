# Find a shop

This is every counter that sells. For the name index, see [shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shops). For buttons and prices, see [shopkeeper services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper) and [blacksmith services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith). Doors are [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings). Stand tiles are [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs).

A **Shop** is **ShopKeeper-W** on a `gshop_*` floor. A **BlackSmith** is **Tom** on a `bsmith_*` floor. Both are shop floors for a completed purchase or sale.

## Every vendor floor

Eight hosted maps. Farm and city share one list per keeper.

| Type | Who | Maps | Region | Door hover |
| --- | --- | --- | --- | --- |
| Shop | ShopKeeper-W | `gshop_1`, `gshop_1f` | Aresden city / farm | **Shop** |
| Shop | ShopKeeper-W | `gshop_2`, `gshop_2f` | Elvine city / farm | **Shop** |
| BlackSmith | Tom | `bsmith_1`, `bsmith_1f` | Aresden city / farm | **BlackSmith** |
| BlackSmith | Tom | `bsmith_2`, `bsmith_2f` | Elvine city / farm | **BlackSmith** |

You must walk inside. A street click does not open **Trade**. Travelers can buy. Sell quotes are worse for town **NONE**.

Guild Hall is also a shop-floor map for a completed purchase or sale. **Kennedy** is not a keeper ([guild services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Guild-services)).

## What they stock

The games do not ship the Shop or smith contents files. Do not treat the item index as a shelf list. For deals, see [shop inventories](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shop-inventories).

| Counter | Confirmed names | Repair |
| --- | --- | --- |
| ShopKeeper-W | **Baguette**, **Meat**, **Fish**, **10Arrows**, **100Arrows** | Clothes and tools |
| Tom | Purchase availability is unconfirmed | Weapons and armor |

A catalogue price below **0** is **not for sale**. Uniques are not stocked ([unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items)).

How a name enters the bag besides Trade is [find an item source](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-item).

## Who has no shop

Hunt fields, dungeons, Middleland, Icebound, Bleeding Island, fight zones, Heldenian war maps, and Apocalypse floors. Wizard Tower, warehouse, city hall, and command hall do not sell.

`default` has no keeper. Walk a farm first ([town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services)).
