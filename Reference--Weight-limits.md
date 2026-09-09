# Weight limits

Max.Load limits carrying weight independently of the inventory’s item-slot count.

Walking and running do **not** slow when you are heavy. Overweight only refuses **new** weight.

## Boundaries

| Boundary | Value |
| --- | --- |
| Max raw | **(STR + Angel STR + level) × 500** |
| F5 kilos | **raw ÷ 100** (max kilos = **(STR + Angel STR + level) × 5**) |
| Pickup / buy / give / retrieve | Current + new **>** max fails. **Equal** is allowed |
| Movement | No speed change |
| Warehouse | Stored piles do **not** count |
| Worn gear | Counts |
| Consume / arrow (not Gold) | Listed × count |
| **Gold** | Listed × count, then **÷ 20** |
| Server floor | Any pile raw **≤ 0** becomes **1** |
| Reward Gold | Only **half** remaining capacity |
| Wear gate | **STR × 100** ≥ listed weight. Not this lid |

Create STR **14**, level **1**: **75** kilos (**7,500** raw).

## Consequences

| Already true | What you can still do |
| --- | --- |
| Current **≤** max | Walk, run, pick up if the next pile fits |
| Current **>** max (cap fell) | Walk and run. No pickup, buy, withdraw, or give |
| Next pile would pass | Source pile stays. Not deleted |
| Login pile heavier than the **whole** cap | That pile’s count becomes **1**. No special line |

| Action | Result |
| --- | --- |
| Pick up | **You can't carry anymore items.** |
| Buy | **You cannot buy anything because your bag is full.** |
| Retrieve (weight) | **You can't carry anymore items.** then ** Your bag is full.** |
| Give | **Name: dropped to the ground. Unable to transfer to you.** |
| Exchange | The trade closes. Nothing moves |
| Sell (sale Gold would not fit) | **You can't sell anymore items because your bag is full.** / **Try again after removing weight off your bag.** |

A consume merge still has to fit. Free slots do not help.

Maximum can **fall** when Angel STR comes off or a state-change cuts Strength. A pickup never puts you over.

## Not this lid

| Rule | Details |
| --- | --- |
| **50** bag piles | [Inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits) |
| **120** warehouse rows | [Bank limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Bank-limits) |
| **STR × 100** to wear | [Equipment restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-restrictions) |
| Ground pile aging | [Ground-item aging](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging) |

## Related reading

[carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity) · [carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) · [inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits)
