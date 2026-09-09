# Inventory dialog

This is the **extra boxes F6 can open**, not the bag picture. For the field itself, see [inventory](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). For every target, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag). For where a pile lands, see [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop).

There is **no** inspect window. A name follows the cursor while you drag.

## What can open

| Box | When | Size |
| --- | --- | --- |
| Drop confirm | You throw a unique pile (count **1**) that this session has not skipped | **270×105** |
| Quantity | You throw or give a consume / arrow pile with count **> 1** | **215×87** |
| Majestic / Gizon | Bottom-left strip | Later [upgrade](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Majestic) window |
| Manufacture | Bottom-right strip | Later [manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing) skill window |

Both small boxes appear near the pointer (**about 140 left, 70 up**, not above **y 0**).

## Drop confirm

Helbreath asks:

**Are you sure to drop away this item?**

The item name sits above that line. A special piece prints **green** ([interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors)).

| Control | Result |
| --- | --- |
| Yes (left) | The pile hits your tile. The box closes |
| Cancel (right) | The icon undims. Nothing leaves |
| **No asking for a same item. ON / OFF** | Remembers that **name** for this session |

The first drop of a name always asks. **ON** then skips later drops of that same name (up to **20** names). **OFF** asks every time, even if the name is already on the list.

A stack with more than **1** never uses this box. It uses quantity instead.

## Quantity

** Dropping Name.** **Decide the quantity.** `__________ (0 ~ N)`

Type a number and confirm. That many leave. The rest stay on the icon.

Give uses the same box with **Name: give to Recipient.** ([give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give); [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks)). A [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog) or [bank](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog) stack uses it too.

## The strips

Those two lights sit on the [inventory panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). This page only names the windows they open.

| Strip | Opens | Refuse |
| --- | --- | --- |
| Gizon | Majestic upgrade (stone / Gizon pick) | None on the click. The window can still be empty |
| Manufacture | Skill window, if Manufacturing is learned and you hold the tool | **The manufacturing manual is purchasable in Blacksmith.** Hands full or a skill already running also refuse |
