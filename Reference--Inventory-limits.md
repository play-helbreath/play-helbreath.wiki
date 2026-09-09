# Inventory limits

The carried inventory holds up to **50 item slots**, with separate limits for weight and stacking.

A pile is one occupied index. Worn gear still uses one.

## Boundaries

| Boundary | Value |
| --- | --- |
| Occupied indexes | **50** |
| Worn | Still one of the **50**. F6 hides the icon |
| New pile | Needs a free index. A **51st** name is refused |
| Same-name consume / arrow | Count is added. No new index |
| Eat (potion, food) | One index each. They do **not** merge |
| Consume count | No player-facing maximum. Gold can sit in the millions on one icon |
| F6 drop field | X **0–170**, Y **−10–95** (about **170 × 105**) |
| New-icon default | **40, 30** |
| Doll places | **15** body places. They do **not** add bag indexes |
| Reserved empty | None. Release does **not** create a **51st** |

Howard’s warehouse is a second list ([bank limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Bank-limits)).

## What counts

| In the bag | Counts |
| --- | --- |
| Unequipped icon | Yes |
| Worn piece | Yes |
| Consume / arrow stack | **One**, whatever the count |
| Two **RedPotion** | **Two** |
| Cursor drag | Still that same index |
| Warehouse row | No |

A new character uses **6** indexes (Helbreath can add a **7th** cloth or shield). Wearing the Dagger does **not** free one.

## Overflow

A refused **new** pile stays where it was. It is not deleted.

| Action | Line |
| --- | --- |
| Pick up | **You can't carry anymore items.** / ** Your bag is full.** |
| Shop buy | **You cannot buy anything because your bag is full.** |
| Shop sell (bag already tight) | **You can't sell anymore items because your bag is full.** |
| Warehouse retrieve | **You cannot withdraw the item because your bag is full.** |
| William quest Gold | **You cannot carry anymore items.** Mission stays |
| Give | **Name: dropped to the ground. Unable to transfer to you.** |
| Exchange (no free index after the swap) | **You can't carry anymore items.** / ** Your bag is full.** (pile at your feet) |

Weight can refuse first even when an index is free ([carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity)).

## What frees an index

| Action | Indexes |
| --- | --- |
| Use or eat the last count | One opens |
| Drop, sell, or give the icon | One opens |
| Deposit at Howard | One opens |
| Wear | Count stays **50** |
| Death drop | One can open |

## Related reading

[inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity) · [inventory panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory) · [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) · [carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity)
