# Carry weight

**Load** is how heavy the bag is, including worn gear. Howard’s warehouse does **not** count. [Inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity) is the 50-slot lid. This page is the kilo number on **F5** and what happens when the next pile would pass it.

Walking and running do **not** slow down when you are heavy. Overweight only refuses **new** weight. For limits, see [weight limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weight-limits). For exact raw numbers, see [carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity).

## How F5 prints it

F5 shows **current / maximum** in kilos (**raw ÷ 100**).

Maximum raw weight is **(Strength + Angel Strength + level) × 500**. The kilo cap is therefore **(Strength + Angel Strength + level) × 5**.

A new character with Strength **14** and level **1** can carry **75** kilos (7500 raw).

## What each pile adds

| Pile | Raw weight |
| --- | --- |
| Equipment, eat, tools, manuals | The listed weight, once |
| Consume or arrow (not Gold) | Listed weight × count |
| **Gold** | Listed weight × count, then **÷ 20** |
| Any result of **0** | Treated as **1** on the server |

Worn pieces stay in the total. Drop, sell, give, eat, or deposit to lighten the bag.

The F5 picture uses the same Gold cut. It does not apply the server’s floor of **1**, so a tiny remaining load can read **0** kilos while the world still counts **1**.

## When the next pile is refused

Current + new pile **greater than** maximum fails. Equal is allowed. The source pile is not deleted.

| Action | Helbreath lines |
| --- | --- |
| Pick up | **You can't carry anymore items.** |
| Bank / some notifies | **You can't carry anymore items.** then ** Your bag is full.** |
| Shop [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) | **You cannot buy anything because your bag is full.** |
| Shop [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) (sale Gold would not fit) | **You can't sell anymore items because your bag is full.** / **Try again after removing weight off your bag.** |
| Warehouse [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) (too heavy) | **You can't carry anymore items.** then ** Your bag is full.** |
| Warehouse [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) (50 piles) | **You cannot withdraw the item because your bag is full.** |
| Someone [gives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) you a pile | **Name: dropped to the ground. Unable to transfer to you.** |
| Player [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange) | The trade closes. Nothing moves |

A consume merge still has to fit. Free slots do not help.

Reward Gold only spends **half** of the leftover capacity, so you can still buy after the claim. Extra reward stays unclaimed.

## How you can be over the cap

A pickup never puts you over. Maximum can **fall**:

- You take off an [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) Strength pendant
- You spend Strength on a [state change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points)

You still walk and run. You cannot pick up, buy, withdraw, or take a give until current is at or under the new maximum.

A login that finds one pile heavier than the whole cap forces that pile’s count to **1** (anti-overflow). You do not see a special line.
