# Drop an item

A drop puts a bag pile on **your** tile. [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) is how it comes back. How a count splits is [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks). This page is where it lands and what you see.

Piles age out after **two minutes** ([ground-item expiry](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ground-item-expiry); [ground-item aging](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging)). Death drops are [death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops).

## How you drop

1. Open **F6**.
2. Drag the icon **outside** the bag field.
3. If it is consume or arrow and the count is more than **1**, Helbreath asks **Dropping Gold.** / **Decide the quantity.** A unique pile can ask **Are you sure to drop away this item?** For the boxes, see [inventory dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory-dialog). For every target, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag).
4. That many leave. The rest stay on the original icon.

A drop on empty bag space is a [reorder](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering), not a drop.

## Where it lands

Always the tile you stand on. You do not aim a neighbor.

Helbreath can keep **12** piles on that tile. The newest is on top. A 13th drop **deletes** the oldest pile.

Anyone can then [pick it up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up). There is no owner lock.

## What you see

| What left the bag | Line while you are alive |
| --- | --- |
| A partial consume or arrow count | **You threw N Gold away on the ground.** |
| The whole icon | **You threw the Dagger away on the ground.** |

If the piece was worn, Helbreath also prints the release line, then throws it.

A **0**-endurance **ZemstoneofSacrifice** is deleted instead of thrown. That is the death-drop stone, not an ordinary drop.

## What does not drop

| Situation | Result |
| --- | --- |
| Still entering the world | Nothing |
| Quantity **0** or more than you hold | Nothing |

There is no “this map forbids drops” line on an ordinary throw.
