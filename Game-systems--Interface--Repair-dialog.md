# Repair dialog

This is the **cost card** after you pick **Repair**. For who repairs what, and what **N Gold** is, see [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair). For the **Sell** quote on the same card, see [sell dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog).

## How it opens

There is **no** repair list. Talk → **Trade** or **Sell** is a different window.

Drag one bag icon onto **Tom** or **ShopKeeper-W**. Click **Repair** on the query.

Confirm only pays **inside** a Shop or BlackSmith.

A skill window already open refuses the query: **Item transaction not finished.**

## The card

A **258×339** card opens (default **337, 57**; a repair first-open sits on the Trade window at **70, 50**). You can drag it.

The header is **Repair**, not **Sell**.

| Line | Meaning |
| --- | --- |
| Name | The piece you offered |
| **Endurance: N** | Current life, not the maximum |
| **Cost: N Gold** | What you pay. **0** is still a confirm ([repair costs](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Repair-costs)) |
| **Do you want to repair?** | Confirm |

A special piece can print **green**.

| Control | Result |
| --- | --- |
| **Repair** (left) | Sends the confirm |
| Cancel (right) | Closes. The icon undims. Nothing is paid |

After **Repair** the same card says:

** Processing the item repair...** **You cannot give or sell until this finishes.**

Wait. Then **Item Name: repaired.** Endurance is full.

You cannot close the card while that wait is up.

## Refuses

These print on the event list. The cost card does not open.

| Line | Why |
| --- | --- |
| **Item Name: You don't have to repair this item.** | Not a repairable kind |
| **Item Name: You can't repair this item here.** | Wrong keeper |
| **Not enough Gold.** | The bag pile is short (after confirm) |

Tom takes weapons and armor. The shop lady takes clothes, boots, robes, and **FishingRod**. For the split, see [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair).
