# Give an item

A **give** hands a bag pile to someone else. There is no accept box. If they can hold it, it is theirs. [Drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) is throwing it at your feet. Two-sided trade is [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange). This page is the one-way drag. For every target, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag). The two-sided window sits on the [exchange dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Exchange-dialog).

## How you give

1. Open **F6**.
2. Drag the icon onto a person (or onto **Howard**).
3. You must already be within **8** tiles or the drag does nothing useful.
4. Consume or arrow with count **> 1** asks **Name: give to Recipient.** and **Decide the quantity.**
5. On a player, Helbreath opens **Give** / **Exchange**. Pick **Give**.
6. Confirm only works within **4** tiles of that player. Farther: **Too far to give the item.**

A quantity box that is still 8 tiles away says **Too far to give the Item.** (capital **I**). Amount **0** says **The quantity you enter is not correct.** The world also ignores a zero or negative count.

Dragging onto yourself says **You can not give the item to your self.** A shop or sell window already open says **You can not give or drop before the actual Item transaction.**

**Howard** uses **8** tiles and **Deposit**. That deposit is [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit). Shop-keeper and **Tom** open sell / repair, not give.

## Who can take it

| Recipient | Result |
| --- | --- |
| Another player | The pile enters their bag, or it falls at **your** feet |
| Yourself | Ignored |
| **Howard** | Warehouse [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) |
| **Kennedy** + **GuildSecessionTicket** | Leave if you are a member and not the master ([guild membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership)) |
| Any other NPC | The pile falls at **your** feet |

The target tile must still hold that person when the world applies the give. A stale click drops at your feet.

Helbreath turns those papers into a guild-master question instead of a bag transfer. Those asks, and Kennedy’s secession paper, are [guild membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership). The hall buy is [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services).

A worn piece comes off first (**Item Name: equipment has been released.**), then goes.

## Success

The recipient sees an ordinary obtain: **You got a Dagger.** / **You got 10 Arrow.**

You see:

| What left | Line |
| --- | --- |
| A count (including **1**) | **You gave N Dagger to Name.** |
| Howard | **You gave N Name to Warehouse Keeper.** |
| Empty target name (nobody there) | **You dropped N Name. unable to transfer.** |

Their bag uses the same merge and slot rules as [pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up). They do not choose to accept.

## When they cannot hold it

The pile leaves you and lands on **your** tile.

You see **Name: dropped to the ground. Unable to transfer to Recipient.** or **N Name: dropped to the ground. Unable to transfer to Recipient.**

They see **You can't carry anymore items.** / ** Your bag is full.** ([carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) or [50 slots](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity)).
