# Player exchange

An **exchange** is a two-sided trade. Both of you put piles on a table, then both must agree. [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) is one-way and has no accept box. This page is the negotiated window. The visual guide sits on the [exchange dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Exchange-dialog).

## How you start

1. Open **F6**.
2. Drag an icon onto the other player (within **8** tiles).
3. Consume or arrow with count **> 1** asks how many.
4. Pick **Exchange**, not **Give**.
5. You must still be within **4** tiles. Farther: **Too far to exchange item.**

You cannot trade with an NPC, with yourself, or with someone who is already trading. A partner in combat mode (weapon drawn) or standing in a fight zone also refuses. The window does not open. Helbreath often still prints the two cancel lines below.

## The table

Each side may offer up to **4** piles. The window labels **My Item** and **Name's item**. Hover a pile to see its name, **Quantity: N**, and **Endurance: current/max**.

Drag more bag icons onto the table. Consume and arrow piles ask how many. The rest stay in the bag. The same bag icon twice cancels both sides.

The Helbreath **EXCHANGE** button stays dark until each side has put at least one pile. A one-way gift uses [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give).

## Confirm and cancel

**EXCHANGE** opens **Do you really want to exchange?**

| Choice | Result |
| --- | --- |
| Yes | Your side is locked. **Please wait until Name agrees to exchange.** |
| No / **CANCEL** before that Yes | Both windows close |

After you lock, Helbreath hides **CANCEL**. The other person can still add piles. Their add does **not** unlock you. When they press Yes, the table as it then stands is what swaps.

**CANCEL** before you lock, or the other person’s cancel, closes both sides.

## Success

**Item exchanged!**

Offered piles leave your bag (or a consume/arrow count shrinks). Incoming consume and arrow merge if you already hold that name ([item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks)). Worn pieces come off as they leave (**Item Name: equipment has been released.**).

## When it fails

| Line | Meaning |
| --- | --- |
| **Too far to exchange item.** | More than **4** tiles when you pick **Exchange** |
| **Item exchange has been cancelled!** then **Maybe the other side has cancelled the exchange.** | Cancel, refuse, logout, death, or a map change |
| Window closes, nothing moves | Either remaining carrying capacity cannot take the incoming offer |

Helbreath checks remaining carrying capacity against only the **last** pile each person offered, not the sum. A later pile that will not fit still cancels. Extra earlier piles are not added into that check. If a new unique pile still has no free slot after the swap starts, that pile drops at the receiver’s feet (**You can't carry anymore items.** / ** Your bag is full.**). See [carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) and [inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity).
