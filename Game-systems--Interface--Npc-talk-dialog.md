# NPC talk dialog

This is the **small query** and the **talk scroll**. For who talks, and what Talk returns, see [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). Service windows sit on their own pages.

## The query

Left-click a civic body (no Ctrl). A **252×87** box parks near the pointer (default **237, 57**).

The title is the keeper name (**Shop Keeper**, **BlackSmith Keeper**, **Warehouse Keeper**, **Cityhall Officer**, **Guildhall Officer**, **Sorcerer**, **Guard**, and the rest).

A skill window already open refuses: **Item transaction not finished.**

Walking does not close it. Changing map does.

**Talk** is hidden while a talk scroll is already open. **Gail** has no Talk button.

| Title | Left | Middle | Right |
| --- | --- | --- | --- |
| Shop / smith | **Trade** | **Sell** | **Talk** |
| Howard | **Withdraw** | — | **Talk** |
| William | **Offer** | — | **Talk** |
| Kennedy | **Trade** | — | **Talk** |
| Gandlf | **Learn** | — | **Talk** |
| Gail | **Trade** | — | — |
| Guard, Unicorn, town folk | — | — | **Talk** |

Left is a **local** window. It does not send Talk.

| Button | Opens |
| --- | --- |
| **Trade** (shop / smith) | [Shop dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shop-dialog) |
| **Sell** | [Sell dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog) |
| **Withdraw** | [Bank dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog) |
| **Trade** (Kennedy) | [Guild dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guild-dialog) |
| **Learn** | Later magic shop |
| **Offer** / Gail **Trade** | Later civic / teleport |

## Drag reuse

Drop a bag icon on a person. Same small box, different buttons:

| Drop on | Buttons |
| --- | --- |
| A player | **Give** / **Exchange** |
| Shop or Tom | **Sell** / **Repair** |
| Howard | **Deposit** |

That is not conversation ([give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give), [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Exchange-dialog), [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog), [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Repair-dialog), [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit)).

## After Talk

The event list prints **Talking to …** The query closes. A **258×339** scroll opens at **337, 57**. You can drag it.

Up to **seventeen** lines show. A rail scrolls the rest. The English lives in the client contents pack (not in the game).

| Buttons | Meaning |
| --- | --- |
| **OK** | Flavor or a refuse page. Close |
| **Accept** / **Decline** | A mission offer. [Quest dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quest-dialog) |
| **Next** | Closes the box |

Shop, smith, warehouse, guild, sorcerer, Unicorn, and the town folk only return flavor. **OK** closes it.
