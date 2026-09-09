# Banks

There is **no** Bank NPC. The bank is **Howard** in a Warehouse. The query title is **Warehouse Keeper**. For how you click, see [bank services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#bank). For doors, see [warehouses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Warehouses). For putting a pile in, see [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit). For taking a row out, see [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve). For the window, see [bank dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog).

## Provider

One keeper. Six interiors. One vault per character.

| Who | Tile | Maps |
| --- | --- | --- |
| `Howard` | **(66, 38)** | `wrhus_1`, `wrhus_1f`, `arewrhus`, `wrhus_2`, `wrhus_2f`, `elvwrhus` |

You must be **inside** one of those maps. A street Howard does not store. Deposit still needs **8** tiles (**Too far to give the item.**). For official names and door boxes, see [warehouses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Warehouses).

`arewrhus` and `elvwrhus` are extra city doors, not a second list. Farm and city read the same **120** rows.

There is no city lock. If you can enter, Howard will store or return. Affiliation does not pick a different list.

No other resident name banks. Tom, ShopKeeper-W, William, Kennedy, Gail, and Gandlf do not keep piles.

There is no guild warehouse.

## The vault

| Rule | Value |
| --- | --- |
| Rows | **120**. For limits, see [bank limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Bank-limits) |
| Merge | No. Two Gold deposits stay two rows |
| Weight | Stored piles are not [Max.Load](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) |
| Families | Any |
| Cost | None |
| Details | The character, not the building or the city |
| Persistence | Stays when you log out |

Another character on the same account has their own **120**.

Equipping, selling, and using only see **F6**. Logged-out goods sit here until you click them out.

## Operations

| Action | What happens | Details |
| --- | --- | --- |
| **Deposit** | Bag pile → one vault row. Worn gear comes off first. Consume or arrow with count **> 1** asks how many | [Deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) |
| **Withdraw** | One listed row → bag. The whole row comes out. No quantity box | [Retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) |

| Button | Opens |
| --- | --- |
| **Withdraw** | The warehouse list |
| Drag onto Howard | **Deposit** |
| **Talk** | Flavor only. **Talking to Warehouse Keeper...** |

The list help line is **Either drag an item to restore from bag or click an item to take out on the list.**

## Refuses

| Line | When |
| --- | --- |
| **There is no empty space left in warehouse.** | **120** already listed |
| **You cannot deposit items any more.** | The world refused the same full list |
| **Too far to give the item.** | More than **8** tiles |
| **You cannot withdraw the item because your bag is full.** | Bag already holds **50** piles |
| **You can't carry anymore items.** / ** Your bag is full.** | The row would pass Max.Load |

A deposit or retrieve sent off a warehouse map is ignored.
