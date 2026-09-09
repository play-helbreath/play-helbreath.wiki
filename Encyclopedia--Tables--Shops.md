# Shops

This is every **shop-floor** map the game hosts (**10** interiors). For buttons, see [shopkeeper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper) and [blacksmith](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith). For doors, see [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings). For stand tiles, see [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs). For type to floor, see [find a shop](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-shop).

Shop and smith inventories are unconfirmed. A listed price does not establish that an item is sold; consult [shop inventories](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shop-inventories) for transaction and pricing information.

## How to read a row

| Column | Meaning |
| --- | --- |
| Floor | Interior map name |
| Kind | Shop, BlackSmith, or Guild Hall |
| Keeper | Who stands inside. **—** means no Trade body |
| City | Street map the door is on |

You must walk inside. A street click does not open **Trade**. Travelers can buy. Sell quotes are worse for town **NONE**. A catalogue price below **0** is **not for sale**. Uniques are not stocked.

A confirmed buy or sale also works on a BlackSmith or Guild Hall floor. The Shop lady is not in those rooms.

## Shop (**4**)

**ShopKeeper-W**. Query title **Shop Keeper**. One Trade list on all four floors. Repair is clothes and the rod ([repair services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Repair-services)).

| Floor | Street | Official name |
| --- | --- | --- |
| `gshop_1` | `aresden` | Aresden Shop |
| `gshop_1f` | `arefarm` | Aresden Shop |
| `gshop_2` | `elvine` | Elvine Shop |
| `gshop_2f` | `elvfarm` | Elvine Shop |

Confirmed shelf names: **Baguette**, **Meat**, **Fish**, **10Arrows**, **100Arrows**.

## BlackSmith (**4**)

**Tom**. Query title **Black Smith**. One Trade list on all four floors. Repair is weapons and armor ([repair services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Repair-services)). The smith contents file is missing.

| Floor | Street | Official name |
| --- | --- | --- |
| `bsmith_1` | `aresden` | Aresden Blacksmith |
| `bsmith_1f` | `arefarm` | Aresden Blacksmith |
| `bsmith_2` | `elvine` | Elvine Blacksmith |
| `bsmith_2f` | `elvfarm` | Elvine Blacksmith |

## Guild Hall (**2**)

**Kennedy** is not a keeper. The world still treats these interiors as a shop floor for a completed purchase or sale. For buttons, see [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Guild-services).

| Floor | Street | Official name |
| --- | --- | --- |
| `gldhall_1` | `aresden` | Aresden Guildhall |
| `gldhall_2` | `elvine` | Elvine Guildhall |

## Who has no shop

Hunt fields, dungeons, Middleland, Icebound, Bleeding Island, fight zones, Heldenian war maps, and Apocalypse floors. Wizard Tower, warehouse, city hall, and command hall do not sell.

`default` has no keeper. Walk a farm first ([town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services)).
