# Item drag-and-drop

This is every **source → target** pair for a bag icon. For the picture itself, see [inventory](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). For confirm boxes, see [inventory dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory-dialog).

For the first-hour move, see [move inventory](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move).

Left-click and hold an F6 icon. It follows the pointer. Release to drop. Worn gear is hidden in the bag; take it off first.

A busy or dim icon will not lift.

## Bag to bag

| Target | Result |
| --- | --- |
| Inside the **170×105** field | Park that icon. Not a merge |
| **Shift**+release | Same-name icons gather on that pixel |
| F6 button **453–486**, **440–475** | Park at a random bag pixel |

Icons may overlap. Last touched is on top.

## Wear

| Target | Result |
| --- | --- |
| Open **F5** window | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) if it can be worn |
| F5 button **425–448**, **440–475** | Same |

You do not aim a slot pixel. The piece goes to its own place. Dropping on your own figure does **not** wear it. A potion or Map is not this target.

## Give and sell

You must already be within **8** tiles.

| Target | Result |
| --- | --- |
| Another player | **Give** / **Exchange**. Then **4** tiles to confirm |
| **Howard** | Warehouse [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) |
| Shop-keeper / **Tom** | Sell / repair ask |
| Any other NPC | One-way give. It can fall at **your** feet |
| Yourself | **You can not give the item to your self.** |
| Bank window | Same deposit field |
| Exchange window | Offer that pile |
| Sell list | Add to the sell row |

Consume or arrow with count **> 1** asks **Decide the quantity.** Amount **0**: **The quantity you enter is not correct.** Too far: **Too far to give the item.** (quantity box uses capital **I**).

A shop already open: **You can not give or drop before the actual Item transaction.**

For owners, see [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) and [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange).

## Craft and upgrade

| Target | Result |
| --- | --- |
| Manufacture / alchemy box | Add that ingredient |
| Gizon / upgrade box | The upgrade target |
| Slate box | A slate corner |

For those windows, see [crafting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crafting-dialog), [upgrade](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Upgrade-dialog), and [slate](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Slate-dialog).

## Ground

Release on empty playfield or dialog art that is not a target above.

| Pile | Box |
| --- | --- |
| Consume / arrow, count **> 1** | **Dropping Gold.** / **Decide the quantity.** |
| Unique pile this session has not skipped | **Are you sure to drop away this item?** |
| Anything else | Goes to **your** tile |

For owners, see [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop).

## Cancel and snap-back

There is no separate cancel key. If the target refuses, the icon returns to its old pixel.

Right-click is not a drop target. It can close an overlapping dialog.
