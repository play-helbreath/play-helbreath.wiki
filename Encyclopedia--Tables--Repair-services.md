# Repair services

This is every repair counter. For how you drag and confirm, see [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair). For the cost card, see [repair dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Repair-dialog). For what endurance means, see [item durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability). For how **N Gold** is made, see [repair costs](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Repair-costs).

## Providers

Only two bodies repair. You drag the icon onto the keeper, then confirm **inside** a Shop or BlackSmith. A street confirm is ignored.

| Keeper | Floors | Query |
| --- | --- | --- |
| **Tom** | `bsmith_1`, `bsmith_1f`, `bsmith_2`, `bsmith_2f` | **BlackSmith Keeper** |
| **ShopKeeper-W** | `gshop_1`, `gshop_1f`, `gshop_2`, `gshop_2f` | **Shop Keeper** |

For doors, see [shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shops). For stand tiles, see [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs).

Guild Hall is a shop floor for a buy or sale. **Kennedy** does not repair. William, Howard, Gail, and Gandlf do not repair.

## What Tom takes

Catalogue groups **1–10** only.

| Family | Details |
| --- | --- |
| Weapons | [Weapons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Weapons) |
| Tom mail | [Armor](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Armor) |
| Shields (group **5**) | [Shields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shields) |
| Bows | [Bows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bows) |
| Wands (group **8**) | [Wands](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Wands) |
| **Hoe**, **PickAxe** | [Tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools) |

Wrong family: **Item Name: You can't repair this item here.**

## What ShopKeeper-W takes

| Family | Groups | Details |
| --- | --- | --- |
| Clothes, robes, boots, capes | **11–13** | [Clothing](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Clothing) |
| **FishingRod** | **43** | [Tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools) |

**SantaCostume** is group **15**. It is not on this list.

**AlchemyBowl**, **ManufacturingHammer**, and **CraftingVessel** are type-**10** windows. A mix does not chip them. They are not a repair job.

## What neither takes

Potions, **Map**, **Gold**, arrows, relics, and other non-wear piles: **Item Name: You don't have to repair this item.**

A piece whose maximum endurance is **0** never wears and never needs a keeper.

## Cost and result

Confirm fills current endurance to the catalogue maximum.

| Condition | Gold |
| --- | --- |
| Full endurance | **0**. Confirm still prints **Item Name: repaired.** |
| Some chips | Half the catalogue price minus **(current / maximum) × half the catalogue price** |
| Endurance **0** | Half the catalogue price |

A new Dagger that has not been swung quotes **Cost: 0 Gold**. Endurance **0** still repairs. It will not [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell).

**Not enough Gold.** leaves the piece chipped.
