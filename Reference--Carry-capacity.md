# Carry capacity

Max.Load is the maximum weight your character can carry, calculated from attributes and level.

`÷` is integer divide (floor). Server raw units are hundredths of a kilo. F5 prints kilos (**raw ÷ 100**).

## Formula

**Max raw = (STR + Angel STR) × 500 + level × 500**

Same as **(STR + Angel STR + level) × 500**.

F5 maximum kilos = **(STR + Angel STR + level) × 5**.

Angel Strength is added **before** the × 500. Vitality does not raise this number.

A new character with Strength **14** and level **1** can carry **75** kilos (**7,500** raw).

## What each pile adds

The bag total is the sum of every bag pile, including worn gear. Howard’s warehouse does **not** count.

| Pile | Raw weight |
| --- | --- |
| Equipment, eat, tools, manuals | Listed weight, once (count **1** on the add check) |
| Consume or arrow (not Gold) | Listed weight × count |
| **Gold** | Listed × count, then **÷ 20** |
| Any server result **≤ 0** | Treated as **1** |

**Gold** is catalogue id **90**, listed weight **20**. One hundred coins are **100** raw (**1** kilo): `20 × 100 ÷ 20 = 100`.

Eat rows do **not** merge. Each bottle is its own slot, so “once” and “× count” agree.

The F5 picture uses the same Gold cut. It does **not** apply the server’s floor of **1**, so a tiny remaining load can read **0** kilos while the world still counts **1**.

## When the next pile is refused

**Current + new pile > maximum** fails. Equal is allowed. The source pile is not deleted. Walking and running do **not** slow down.

| Action | Comparison | Result |
| --- | --- | --- |
| Pickup | `>` | **You can't carry anymore items.** |
| Buy | `>` | **You cannot buy anything because your bag is full.** |
| Warehouse retrieve (weight) | `>` | **You can't carry anymore items.** then ** Your bag is full.** |
| Give / receive | `>` | **Name: dropped to the ground. Unable to transfer to you.** |
| Exchange | remaining capacity versus the last incoming pile | The trade closes. Nothing moves |
| Reward Gold | remaining capacity **÷ 2**, then that / unit | Extra reward stays unclaimed |
| Sell (sale Gold) | message strings: coins would not fit | **You can't sell anymore items because your bag is full.** / **Try again after removing weight off your bag.** |

Reward Gold only spends **half** of the remaining carrying capacity. Unit weight is one Gold after the ÷ 20 (listed **20** → **1** raw per coin). A leftover of **100** raw yields at most **50** coins.

A consume merge still has to fit. Free slots do not help.

## How you can be over the cap

A legal pickup never puts you over. Maximum can **fall**:

- You take off an [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) Strength pendant
- You spend Strength on a [state change](https://github.com/play-helbreath/play-helbreath/wiki/Reference--State-change-points)

You still walk and run. You cannot pick up, buy, withdraw, or take a give until current is at or under the new maximum.

A login that finds one pile heavier than the **whole** cap forces that pile’s count to **1**. You do not see a special line.

## Worked cases

| STR (+Angel) | Level | Max raw | F5 kilos |
| ---: | ---: | ---: | ---: |
| 10 | 1 | **5,500** | **55** |
| 14 | 1 | **7,500** | **75** |
| 57 | 19 | **38,000** | **380** |
| 200 | 180 | **190,000** | **1,900** |

`(14 + 1) × 500 = 7,500`. `(57 + 19) × 500 = 38,000`.

| Pile | Listed | Count | Raw | F5 kilos |
| --- | ---: | ---: | ---: | ---: |
| Gold | 20 | 100 | **100** | **1** |
| Gold | 20 | 1 | **1** | **0** |
| Arrow (consume/arrow) | 100 | 10 | **1,000** | **10** |
| Dagger (equip) | 500 | 1 | **500** | **5** |

Gold **1** is **1** raw on the server and **0** kilos on F5 (`1 ÷ 100`). A listed weight of **0** becomes **1** raw on the server and **0** on F5.

## Related reading

[carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) · [weight limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weight-limits) · [inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits) · [Strength](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Strength)
