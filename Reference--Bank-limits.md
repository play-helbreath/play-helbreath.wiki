# Bank limits

The warehouse stores items separately from your carried inventory. Its capacity and deposit limits determine what Howard can keep for you.

There is **no** Bank NPC. The vault is Howard in a Warehouse.

## Boundaries

| Boundary | Value |
| --- | --- |
| Rows | **120** |
| Details | This character, not the account, city, or building |
| Maps | All six warehouse interiors share the **same** 120 |
| Merge | **No**. Two Gold deposits stay two rows |
| Weight | Stored piles are **not** Max.Load |
| Families | Any |
| Cost | None |
| Deposit range | Inside a warehouse map, **≤ 8** tiles |
| Retrieve | Whole row. No quantity box |
| Persistence | Stays on logout |

The Helbreath client list is sized **121** so the window can scroll. The player lid is still **120**.

There is no guild warehouse.

## What counts

| In the vault | Counts |
| --- | --- |
| One deposit | One row |
| Partial consume / arrow | One row for that count. The rest stay in the bag |
| Same name already listed | Still a **new** row |
| Farm vs city Howard | Same list |
| Another character on the account | Their own **120** |

A worn piece comes off first, then uses one row.

## Overflow

A refused deposit stays in the bag. It is not deleted.

| Line | When |
| --- | --- |
| **There is no empty space left in warehouse.** | Client: **120** already listed |
| **You cannot deposit items any more.** | The world refused the same full list |
| **Too far to give the item.** | More than **8** tiles |
| **You cannot withdraw the item because your bag is full.** | Bag already holds **50** piles |
| **You can't carry anymore items.** / ** Your bag is full.** | The row would pass Max.Load |

Amount **0**, or a deposit / retrieve sent off a warehouse map, is ignored.

## Related reading

[deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) · [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) · [banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks) · [inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits)
