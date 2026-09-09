# Pick up an item

A ground pile is not yours until it is in the bag. How to click is [pick up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up). This page is range, who may take it, and every common refuse. For how a pile is drawn, see [item sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-sprites).

[Drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) is how a bag pile reaches the ground. Piles age out after **two minutes** ([ground-item expiry](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ground-item-expiry); [ground-item aging](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging)).

## How Helbreath takes a pile

The world only lifts what is **under your feet**. Click your own figure, or your own tile, while a sprite sits there. You play a short bend-down pose (**600** ms). For that lock, see [action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence).

An adjacent pile is a walk first, then that same click. Anyone standing on the tile can take it. There is no owner lock.

You cannot pick up while dead. Helbreath also clears a running skill when the pickup goes through.

## What leaves the ground

One click takes **one** pile — the whole count. Consume and arrow piles [merge](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) if you already hold that name. Eat potions do not.

Helbreath can keep up to **12** piles on one tile. The newest sits on top. A 13th drop **deletes** the oldest. Click again if another sprite remains. Piles are not [occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Occupancy).

Helbreath merges. Weight is still checked.

## Success

The pile leaves the ground. **You got a Map.** or **You got 10 Arrow.** (count **1** uses **a**; more uses the number). F6 shows the icon at **40, 30** unless it merged.

## When it fails

The pile stays. A click farther than one tile is a walk, not a pickup.

| Why | What you see |
| --- | --- |
| 50 slots full and no merge | **You can't carry anymore items.** then ** Your bag is full.** |
| The extra weight would pass Max.Load | Same two lines. [Carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) |
| Dead | Nothing. Restart first |
| Empty tile / already taken | The pose can still play. No **You got** |

[Inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity) is the slot lid.
