# Shopkeeper services

**ShopKeeper-W** is the Shop counter. The query title is **Shop Keeper**. Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). How the click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). One purchase is [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy). One sale is [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell). Clothes and tools are [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair). How **N Gold** is made is [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices).

**Tom** is a different list and weapon repair. That is the blacksmith guide.

## Where the counter is

You must be **inside** a Shop map. The world ignores a buy or a completed sale on the street.

| City | Farm Shop | City Shop |
| --- | --- | --- |
| Aresden | `gshop_1f` | `gshop_1` |
| Elvine | `gshop_2f` | `gshop_2` |

All four share the same Trade list. The body stands inside; the catalogue name is **ShopKeeper-W**. For the floor list, see [shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shops). Doors and stand tiles are [map shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-shops). Type to floor is [find a shop](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-shop).

A confirmed buy or sale also works on a BlackSmith or Guild Hall map (the world treats those interiors as a shop floor). The Shop lady herself is not there.

## How you use the counter

Left-click the body. Hold Ctrl and the click does nothing.

| Button | What opens |
| --- | --- |
| **Trade** | Stock list (local). No Talk line |
| **Sell** | Empty sell list of up to **12** names. Visual: [sell dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog) |
| **Talk** | Flavor only. **Talking to Shop Keeper...** |

Or drag a bag icon onto her:

| Drop | Buttons |
| --- | --- |
| Onto **ShopKeeper-W** | **Sell** and **Repair** |

Wrong family on **Repair** is **Item Name: You can't repair this item here.** Weapons and armor go to **Tom**.

A skill window already open refuses the query: **Item transaction not finished.**

## Stock

**Trade** shows the Shop contents list. Farm and city Shops use the same file. the games do not include that file, so this page does not invent a full catalogue. For the window, see [shop dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shop-dialog).

For the rows, see [shop inventories](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shop-inventories).

Verified first-hour rows:

| List name | What you receive |
| --- | --- |
| **Baguette**, **Meat**, **Fish** | That eat-type pile. Dice on [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food) |
| **10Arrows** | **Arrow** × 10. Pile dice on [arrows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Arrows) |
| **100Arrows** | **Arrow** × 100 |

A name whose catalogue price is negative is **not for sale**. The Helbreath client will not offer it. The world also ignores that name.

The world does **not** check that the name was on the list. It only requires a shop-floor map and a for-sale catalogue row. The list is what you are meant to click.

Spells, guild papers, and Angel pendants are other counters.

## Buy, sell, repair

| Action | What happens | Details |
| --- | --- | --- |
| Click a stock name, set **Quantity**, **Purchase** | Bag Gold leaves. **You bought a Name with N Gold.** | [Buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) |
| Drag onto the sell list or onto her, confirm | Pile leaves. **You got N Gold.** | [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) |
| Drag clothes, boots, robes, or tools, **Repair** | Endurance fills. **Item Name: repaired.** | [Repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair). Visual: [repair dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Repair-dialog) |

**Quantity** is how many separate purchases you send. It will not pass the free [50 slots](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity).

Travelers can buy. They take half of an already-halved [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) quote.

| Line | When |
| --- | --- |
| **Not enough Gold.** | The bag pile is short |
| **You cannot buy anything because your bag is full.** | No free slot, or the next pile would pass Max.Load |
| **You cannot sell gold.** | Gold is the payout |
| **You cannot sell more than 12 items at the same time.** | Sell list is full |
