# Majestic

**Majestic** is the Helbreath name for spending [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) on items (and on [state-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points)). The unspent-point total is the same pool. This page is the item-upgrade loop: how you open the window, which door you get, what success and failure look like.

## Open the window

Open the bag with **F6**. Click the **Gizon** strip on the bottom left (the Manufacture strip is the other side). The bag picture sits on the [inventory panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). Helbreath then picks a door from what you are carrying:

- A **Stone of Xelima** or **Stone of Merien** in the bag opens **Normal item upgrade** (stone counts). Those stones and the +N they write are [item upgrades](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-upgrades). Majestic items cannot use this door.
- No stones, unspent points above **0**: **Majestic item upgrade**. Drag from the bag, then press Upgrade. Normal items cannot use this door.
- Neither stones nor leftover: **Stone of Xelima or Merien is not present.**

The two doors are mutually exclusive from this strip. Bank or drop the stones if you meant to spend unspent points.

The Majestic side prints **Item upgrade point: N** (your leftover) and, after you drag a piece, **Needed upgrade point: N**. Too few points turns that second line red and leaves **Upgrade** dead.

## The Majestic loop

1. Earn points after level **180** ([Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon)).
2. Open the bag strip with no Xelima / Merien stones in hand.
3. Drag a Majestic weapon, armor, or **AngelicPandent** from the bag.
4. Press **Upgrade**. The box says **Item upgrade is in process now. Wait a moment...**

Success: **Congratulation! item upgrade has been succeeded.** The item’s +N rises and leftover falls by the full needed cost.

A weapon or armor that is already at **+15** cannot go further: **Upgrading the item is not possible any more.**

A piece that is not a Majestic upgrade target: **Upgrading the item is not possible.**

Not enough leftover: **A point to upgrade items is not present**

A bound Hero cape that is not yours also fails as “not possible.”

## What a step costs

Most Majestic weapons and armor use **(current +N) × (current +N + 6) ÷ 8 + 2**. A fresh +0 step needs **2**. Later steps climb. For exact later values, see [item-upgrade success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-upgrade-success).

**AngelicPandent** rows (STR / DEX / INT / MAG) use a steeper table that starts at **10** and can reach **75**. Those steps succeed only **70%** of the time. A miss still spends **1** point and prints the no-points-style fail. How the pendant itself works is [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel).

**Gail** (the Angel NPC) also charges **5** unspent points to hand you a new Angelic Pendant. That buy is not this upgrade window.

## What Majestic is not

- It is not another level after 180. Experience still clamps.
- It is not the F8 Magic skill.
- State-change uses the same leftover but a different F5 window ([majestic statistics dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Majestic-statistics-dialog)).
- Normal Xelima / Merien upgrade can **destroy** the item on a miss (**Due to the failure of upgrade, the item is gone.**). A paid Majestic weapon or armor step keeps the piece (some first steps **rename** it into the next [DK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dk-items) form). Angel pendant misses keep the pendant.
