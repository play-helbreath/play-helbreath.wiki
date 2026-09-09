# Quest rewards

The prize is chosen when Talk first offers the row, not when you turn it in. Helbreath rolls **one** of three slots.

## Families in this file

| Slot type | What lands | This catalogue |
| --- | --- | --- |
| **−1** | Fixed experience | Everyday hunts, slot 1 |
| **−2** | Proportional experience | Observe rows, all three slots |
| Item ID **90** | A **Gold** pile | Everyday hunts, slots 2 and 3 |
| **0** or unknown | Contribution only | Crusade type-**10** (never turned in) |

There is no stored prize-Gold wallet on a quest. City hall **Take the Prize Gold.** is [Gold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gold), not this page. These quests do not award weapons or manuals. The bag side of that fact is [quest items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-items).

Contribution is added on every **successful** pay, in addition to the slot.

## How the slot is picked

At offer time Helbreath rolls **1d3**. That type and amount are stored on you until pay or cancel. Decline and Talk again can roll a different slot.

The offer box does not print the prize. You see it after pay: **Prize: Experience N points** or **Prize: N Gold**.

## Experience (−1)

The listed amount enters the experience reserve with the usual experience modifiers. The next **10**-second update can print **Exp has been increased by Npoints.** ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)).

The prize page shows the **listed** amount. The stock can differ:

| Scale | When |
| --- | --- |
| Level **1–80** boost | Same curve as a kill. Level 1 is about **3×** |
| Farm cut | Only if you Talk from `arefarm` / `elvfarm`. William’s hall does not |
| Party split | A confirmed party on the **same** map shares the scaled grant if it is at least **10** ([party experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party-experience)) |

A first-band hunt lists **100**. A later band lists **500**, **1000**, **2000**, and up.

## Proportional experience (−2)

Observe rows store amount **1**. Helbreath rolls **1d(10 × level)**, then multiplies by that amount, then applies the usual experience modifiers. The prize page shows the dice result, not the post-scale stock.

## Gold (item 90)

A successful item pay prints **You got N Gold.** and **Prize: N Gold.** The pile [merges](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) if you already hold Gold.

The receive check still wants a **free** bag slot and enough [carry](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight), even when Gold would merge. Fifty piles or too much weight:

**You cannot carry anymore items.**

The mission stays accomplished. Contribution does not move. Drop or deposit, then Talk again.

First-band Gold slots are **200** or **100**. Later hunts use **400–7000** on those two slots.

## Contribution

The standing catalog is [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution). On a successful pay the row’s contribution is added. First hunts add **2**. Observe rows add **1**. F5 shows the new total.

The English client computes **Contribution ascent to N points.** (or descent) and then inserts a blank line. The number still changes.

A full-bag Gold refuse does **not** add contribution.

## What never pays

| Case | Prize |
| --- | --- |
| Civic **Cancel the Quest.** | None ([cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel)) |
| Catalogue-ID abort | None ([quest invalidation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-invalidation)) |
| Type-**10** Accept | None. The jump is the reward |
| Accomplished but not Talked | Nothing yet. The slot is still stored |

There is no quest Gold in the civic prize-Gold store.
