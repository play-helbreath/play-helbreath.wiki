# Exchange dialog

This is the **two-sided table**. For how a trade settles, see [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange). For one-way hand-off, see [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give).

## How it opens

Open **F6**. Drag a bag icon onto another player (within **8** tiles). Click **Exchange**, not **Give**. You must still be within **4** tiles. Farther: **Too far to exchange item.**

A consume or arrow with count **> 1** asks [how many](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory-dialog).

You cannot trade with an NPC, with yourself, or with someone already trading.

## The table

A wide **520×357** window opens at **100, 30**. Your name is on the left. Their name is on the right.

Each side has **four** icon slots (**My Item** / **Name's item**). Drag more bag piles onto the table. The same bag icon twice cancels both sides.

Hover a pile:

| Line | Meaning |
| --- | --- |
| Name | What is offered |
| Extra name lines | Prefix / suffix |
| **Quantity: N** | Count when it is not **1** |
| **Endurance: N/M** | Current / maximum |

A special piece can print **green**.

**EXCHANGE** stays dark until each side has put at least one pile. A one-way gift uses [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give).

## Help on the table

| What is on the table | The window says |
| --- | --- |
| Only your piles | **Please wait until other player decides to exchange.** Cancel is still available |
| Only their piles | **Other player offered an item exchange.** Drag yours onto a blank, then **EXCHANGE**, or **CANCEL** |
| Both sides have a pile | **The preparation for item exchange has been finished.** Press **EXCHANGE** or **CANCEL**. After **EXCHANGE** you may not be able to cancel |

## Confirm

**EXCHANGE** opens a **270×105** box at **285, 200**:

**Do you really want to exchange?**

| Choice | Result |
| --- | --- |
| Yes (left) | Your side locks. The small box says **Waiting for response...** |
| No (right) | Both windows close. **Item exchange has been cancelled!** |

The table then says **Please wait until Name agrees to exchange.** **CANCEL** is hidden.

The other person can still add piles. Their add does **not** unlock you in the game. When they press Yes, the table as it then stands is what swaps.

## Done

**Item exchanged!**

Offered piles leave. Worn pieces come off first (**Item Name: equipment has been released.**).

| Line | Why |
| --- | --- |
| **Item exchange has been cancelled!** then **Maybe the other side has cancelled the exchange.** | Cancel, refuse, logout, death, or a map change |
| Window closes, nothing moves | Leftover Max.Load cannot take the incoming offer |
