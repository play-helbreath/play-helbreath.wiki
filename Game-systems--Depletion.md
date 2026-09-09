# Item depletion

A piece is **depleted** when its **Endurance** current count is **0**. How it got there is [item durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability). This page is what that zero does, family by family. Filling it is [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair).

A consume or arrow pile that prints **Item Name: exhausted.** (period, no bang) ran out of **count**. The icon is erased. That is [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks), not this page.

## What you see at endurance 0

When the last point is spent, Helbreath prints **Item Name: exhausted!** and plays a short break sound. If the piece was worn, it comes off the doll. The icon stays in the bag at **Endurance: 0**.

Trying to put it back on: **The item is exhausted. Fix it to use it.**

Trying to use a skill tool: **You can't use this item because it is exhausted.**

A piece whose **maximum** is **0** never reaches this state from wear.

## Family by family

| Family | At endurance **0** |
| --- | --- |
| Held weapon or bow | Off the doll. The next swing is [unarmed](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unarmed-combat). A bow will not fire. Tom can repair it. Groups **1–10** will not [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) |
| Shield, metal armor, helm | Off the doll. That slot’s soak is gone. Tom can repair it. Will not sell |
| Clothes, boots, robes (groups **11–13**) | Off the doll if it was worn. Shop lady can repair it. It **can** still sell (half catalogue; endurance is not the lid) |
| Skill tools (rod, pickaxe, and the other skill-use tools) | Last accepted use spends the point and does **not** start the gather. Shop lady can repair it. It can still sell |
| Jewelry and other worn rows that chip | Off the doll. Repair follows the same keeper table as [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) |
| **ZemstoneofSacrifice** | Login restores **1**. A live [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) of a **0** stone deletes it instead of throwing it |

For the fight-only table (what a land loses while the piece is off), see [depleted combat equipment](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depleted-combat-equipment).

Eat, one-shot use, targeted use, **Map**, and **Gold** do not live on this endurance-zero path. Their last use prints **You ate**, **You used**, or a count **exhausted.** and removes the icon.

An erase of some other family can print **Item Name: was broken.** That icon is gone. It is not a Tom repair.

## What you can still do

The bag still holds the icon. You may [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) it, [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) it, or [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange) it. Warehouse storage does not fill it.

Do not drop a **0** **ZemstoneofSacrifice** to “reset” it.

## How to fix it

1. Keep the icon.
2. Drag it onto **Tom** (weapons and armor **1–10**) or **ShopKeeper-W** (clothes and tools).
3. Confirm. Endurance **0** costs half the catalogue price. Success: **Item Name: repaired.** Current is maximum.

Wrong keeper: **Item Name: You can't repair this item here.**
