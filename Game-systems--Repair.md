# Repair an item

A **repair** pays bag **Gold** to fill **Endurance** back to maximum. Tom’s counter is [blacksmith services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith). Clothes and tools are [shopkeeper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper). What that number is for every family is [item durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability). How combat chips a weapon is [combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability). The first-hour walk is [first repair](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-repair). For the provider list, see [repair services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Repair-services). This page is who repairs what and what it costs. The visual guide sits on the [repair dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Repair-dialog).

You must confirm **inside** a Shop or BlackSmith.

## How you repair

1. Drag the icon onto **Tom** or **ShopKeeper-W**.
2. Click **Repair** (the smith also offers [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell)).
3. Read **Endurance: N**, **Cost: N Gold**, **Do you want to repair?**
4. Confirm. The box can say **Processing the item repair...**

Success: **Item Dagger: repaired.** Endurance is full.

## Who repairs what

| Kind | Keeper |
| --- | --- |
| Weapons, armor, and shields (groups **1–10**) | **Tom** only. Shield names on [shields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shields) |
| Clothes, boots, robes (groups **11–13**) and **FishingRod** (group **43**) | **ShopKeeper-W** only. Cloth names on [clothing](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Clothing) |

Wrong keeper: **Item Dagger: You can't repair this item here.**

Not a repairable kind (potions, Map, Gold, relics): **Item Name: You don't have to repair this item.**

## Cost

| Condition | Gold |
| --- | --- |
| Full endurance | **0** (confirm still prints repaired) |
| Some chips | Half the catalogue price minus the remaining-life credit |
| Endurance **0** | Half the catalogue price |

The remaining-life credit is **(current / maximum) × half the catalogue price**. A new Dagger that has not been swung quotes **Cost: 0 Gold**.

**Not enough Gold.** leaves the piece chipped.
