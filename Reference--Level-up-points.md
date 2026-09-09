# Level-up point table

Ordinary level gains award unspent Level Up points that you can assign to the six attributes.

`÷` is not used here. Every increment is an integer point.

## Formulas

| Name | Result |
| --- | --- |
| Lifetime cap | **70 + 3 × (level − 1)** |
| Server pool | **3 × level − (placed − 70)** |
| Shown unspent points | Server pool **− 3** |

**Placed** is the sum of the six attributes (no Angel). At level **180** the cap is **607**.

Shown unspent points is also **cap − placed**. It cannot go below **0** on the window.

## Award

| Event | Server pool | Shown unspent points |
| --- | --- | --- |
| Create file | **0** | — |
| Enter / character sheet | Recomputed from the server-pool line | That value **− 3** |
| Ordinary level increase | **+3** | **+3** |
| Gizon overflow at **180** | No LU | No LU |
| State-change (later) | **+3** (floor **3**) | Recomputed |

A new level-1 character therefore **shows 0** and cannot click **+**, while the server holds **3**. That phantom **3** is never spendable. The first three you can click arrive when you level increase to **2**.

Unspent points are retained when you log out. A character with more than **200** unspent points may be unable to enter the game; spend points regularly instead of accumulating that many.

## Window

**F5** → **Level Up**. The box says **When level up, your specific stats will be increased by setting.** and **\* Points left:** (green when above **0**).

| Click | Rule |
| --- | --- |
| **+** | **+1** on that row if leftover **> 0** and the placed value is below **200**. Hidden at **200** |
| **−** | **−1** of the planned increment on that row |
| **Ctrl** + **+** / **−** | **5** at a time, only if leftover (or planned) **≥ 5** |
| Planned total | Turns **red** on that row |
| **OK** | Sends only if leftover changed from the value when the box opened. Then closes |
| Left button | Opens state-change when unspent points are **0**, no planned increments, and you hold Gizon. Not an LU spend |

**+** / **−** do nothing while the Majestic statistics box is open. You do not have to spend the whole leftover.

## Spend

**OK** sends six signed increments. A legal spend adds them to the six rows, subtracts their sum from the server pool, and prints **Your stat has been changed.**

Create ceilings (**14**) do not apply. Hit Point, Mana Point, Staminar Point, and carry rebuild from the new attributes.

You cannot spend LU on skills.

## Rejects

| Condition | Result |
| --- | --- |
| Server pool **≤ 0** | **Your stat has not been changed.** |
| Sum of increments **>** server pool | Same failed line |
| Placed + leftover **− 3** already **>** cap | Shrink leftover to **3 + cap − placed** (never below **3**) and fail |
| This spend would push placed past the cap | Failed line |
| Any increment **< 0**, or a row would pass **200** | Silent. No line. Numbers stay |
| Not yet confirmed in the world | Silent |

Helbreath agrees on those rejects.

## Worked cases

| Level | Placed | Cap | Server pool | Shown |
| --- | ---: | ---: | ---: | ---: |
| 1 (create) | 70 | 70 | 3 | 0 |
| 2, unspent | 70 | 73 | 6 | 3 |
| 2, spent 3 | 73 | 73 | 3 | 0 |
| 180, all spent | 607 | 607 | 3 | 0 |
| 180, never spent after create | 70 | 607 | 540 | 537 |

## Related reading

[attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation) · [attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects) · [level-up points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points)
