# Item stacks

A **stack** is one bag icon that holds a **count**. For how that icon is drawn, see [item sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-sprites). Two Daggers are two icons. Two piles of **Gold** become one icon. Slot count is [inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity). This page is who may share an icon, how the count changes, and how you take some off.

## Who stacks

Helbreath merge only **consume** and **arrow** rows that share the exact catalogue name.

| Family | Merge on pickup / buy / withdraw | Digit on the icon |
| --- | --- | --- |
| **Gold**, ores, hides, other consume | Yes | Yes. Helbreath can print commas |
| **Arrow**, **PoisonArrow** | Yes | Yes. Dice on [arrows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Arrows) |
| Eat (potions, food) | No. Each bottle is its own slot | No |
| Equipment, tools, manuals, **Map** | No | No |

**RedPotion** is eat. Picking a second one does **not** thicken the first icon. Drag them apart. A use removes that one icon (**You ate RedPotion.**).

## How a merge happens

If you already hold that name, the new count is **added**. No new slot is used. Weight still has to fit ([inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity)). If the extra count would pass Max.Load, the pickup or buy is refused and the pile stays where it was.

If you do not already hold that name, the world needs a free slot. Fifty different piles is the lid, not fifty Gold coins.

There is no player-facing maximum on a consume count. Gold can sit in the millions on one icon.

## How you take some off

You do **not** split a stack by dropping it on empty bag space. That only moves the whole icon ([inventory move](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move)).

When a consume or arrow pile has **more than one**, [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) or give asks:

**Dropping Gold.** **Decide the quantity.** For `__________ (0 ~ N)` The box, see [inventory dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory-dialog).

Give uses **Gold: give to Name.** and the same quantity line. The transfer itself is [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give).

Type how many. That many leave. The rest stay on the original icon. Sell, bank, and trade lists can take a partial count the same way (the commerce guide).

## Overflow and empty

| Situation | Result |
| --- | --- |
| Merge would pass Max.Load | Refuse. The source pile stays |
| No free slot and no same-name pile | **You can't carry anymore items.** |
| Count hits **0** after a use, drop, or sale | The icon is removed. Consume / arrow can print **Item Name: exhausted.** |
| Eat or a one-shot [use](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item) | That icon is removed. Not a stack split |
