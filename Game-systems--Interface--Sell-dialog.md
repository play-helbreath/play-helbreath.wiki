# Sell dialog

This is how you **sell** a bag pile: the empty list and the one-item quote. For the Trade stock list, see [shop dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shop-dialog). For what **N Gold** is, see [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell).

## Two ways in

Talk to **ShopKeeper-W** or **Tom**. Click **Sell**. Or drag one icon onto the keeper and click **Sell** on the query.

Confirm only pays **inside** a Shop or BlackSmith.

## The list

Talk → **Sell** opens an empty **258×339** list at **170, 70**. You can drag it.

While it is empty:

**Drag the item that you want to sell from your bag. You can sell up to 12 items simultaneously.** **You cannot sell exhausted items.** Click a listed name to take it back. **\* Drop the items to sell here! \***

| Action | Result |
| --- | --- |
| Drop a bag icon on the list | Adds that pile (up to **12**) |
| Drop a stack | [Quantity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory-dialog) first |
| Click a listed name | Removes it. The icon undims |
| **Sell** (left) | Sends the list. The window closes |
| Cancel (right) | Closes. Nothing is sold |

A count above **1** prints **N Name**. A special piece can print **green**. Hover is white.

**Sell** only lights when the list is not empty.

## The quote

Drag onto the keeper, then **Sell**. A **258×339** card opens (default **337, 57**; it can sit on the shop window).

| Line | Meaning |
| --- | --- |
| Name, or **N Name** | What you offered |
| **Endurance: N** | Current life |
| **Value: N Gold** | The payout, not the buy **PRICE** ([selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values)) |
| **Do you want to sell?** | Confirm |

**Sell** (left) sends the confirm. Cancel (right) undims the icon.

After **Sell** the same card says:

** Processing the item sale..** **You cannot give or sell until this finishes.**

Wait. Then **You got N Gold.** (or **You got a Gold.**).

## Refuses

| Line | Why |
| --- | --- |
| **You cannot sell gold.** | Gold is the payout |
| **That is already on the list.** | Same bag slot twice |
| **You cannot sell more than 12 items at the same time.** | List full |
| **You cannot sell exhausted items.** | Weapon or armor at **0** |
| **Item Name: You can't sell this item here.** | Wrong family |
| **You can't sell anymore items because your bag is full.** | The Gold would not fit |

For more refuse lines, see [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell).
