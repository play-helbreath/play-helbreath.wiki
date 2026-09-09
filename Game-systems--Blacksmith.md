# Blacksmith services

**Tom** is the BlackSmith counter. The query title is **BlackSmith Keeper**. Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). How the click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). One purchase is [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy). One sale is [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell). Weapon and armor repair is [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair). How **N Gold** is made is [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices).

**ShopKeeper-W** is a different list and clothes repair ([shopkeeper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper)).

## Where the counter is

You must be **inside** a BlackSmith map. The world ignores a buy or a completed sale or repair on the street.

| City | Farm smith | City smith |
| --- | --- | --- |
| Aresden | `bsmith_1f` | `bsmith_1` |
| Elvine | `bsmith_2f` | `bsmith_2` |

All four share the same Trade list. The body stands inside; the catalogue name is **Tom**. For the floor list, see [shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shops).

A confirmed buy or sale also works on a Shop or Guild Hall map (the world treats those interiors as a shop floor). Tom himself is not there.

## How you use the counter

Left-click the body. Hold Ctrl and the click does nothing.

| Button | What opens |
| --- | --- |
| **Trade** | Smith stock list (local). No Talk line. Visual: [shop dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shop-dialog) |
| **Sell** | Empty sell list of up to **12** names. Visual: [sell dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog) |
| **Talk** | Flavor only. **Talking to Blacksmith Keeper...** |

Or drag a bag icon onto him:

| Drop | Buttons |
| --- | --- |
| Onto **Tom** | **Sell** and **Repair** |

Wrong family on **Repair** is **Item Name: You can't repair this item here.** Clothes, boots, robes, and tools go to **ShopKeeper-W**.

A skill window already open refuses the query: **Item transaction not finished.**

## Stock

**Trade** shows the smith contents list. Farm and city smiths use the same file. the games do not include that file ([shop inventories](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shop-inventories)). This page does not invent a full catalogue.

The list is weapons, armor, and related shop rows, not the Shop food list. A name whose catalogue price is negative is **not for sale**.

The world does **not** check that the name was on the list. It only requires a shop-floor map and a for-sale catalogue row. The list is what you are meant to click.

## Buy, sell, repair

| Action | What happens | Details |
| --- | --- | --- |
| Click a stock name, set **Quantity**, **Purchase** | Bag Gold leaves. **You bought a Name with N Gold.** | [Buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) |
| Drag onto the sell list or onto him, confirm | Pile leaves. **You got N Gold.** | [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) |
| Drag a weapon or armor, **Repair** | Endurance fills. **Item Dagger: repaired.** | [Repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair). Visual: [repair dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Repair-dialog) |

**Quantity** will not pass the free [50 slots](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity).

Tom repairs catalogue groups **1–10** only. A new Dagger that has not been swung can quote **Cost: 0 Gold**. Confirming still prints the repaired line. Endurance **0** still repairs; it will not [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell).

| Line | When |
| --- | --- |
| **Not enough Gold.** | The bag pile is short |
| **You cannot buy anything because your bag is full.** | No free slot, or the next pile would pass Max.Load |
| **Item Name: You can't repair this item here.** | Clothes or tools on Tom |
| **Item Name: You don't have to repair this item.** | Potions, Map, Gold, relics |
| **You cannot sell exhausted items.** | Weapon or armor at endurance **0** |
