# State-change points

A **state-change** takes **3** already-placed attributes off the character and puts **3** [level-up points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points) back in the unspent-point pool. You then spend those three the ordinary way. It is not a second Level Up, and it is not the create screen.

Helbreath labels the currency **Majestic Points**. The same saved count is the [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) leftover. This page is only the character-stat change. For the exact gates and reject table, see [state-change point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--State-change-points).

## Who can use it

You need:

- At least **1** Majestic / Gizon point.
- All lifetime attributes placed: **70 + 3 × (180 − 1) = 607**. That means you have finished ordinary leveling and spent the last LU pool.
- Unspent LU **0** and no half-finished Level Up clicks (the Helbreath window will not open the Majestic side otherwise).

## The Helbreath window

1. Open **F5 → Level Up** with leftover **0**.
2. Use the left button. The box says **You can change 3 stats point for each Majestic Point.** and **\* Majestic Points Left**. For the visual guide, see [majestic statistics dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Majestic-statistics-dialog).
3. Click **−** on the rows you want to lower. You must remove **exactly 3** points (three from one row, or a mix). There is no **+** here.
4. Confirm. One Majestic point is consumed.

## What success does

- Those three attributes fall (never below **10**, never above **200**).
- The unspent LU pool gains **3** (or is raised to **3** if it was somehow lower).
- Majestic / unspent Gizon falls by **1**.
- Current Hit Point is cut to the new maximum if Vitality (or the HP formula) dropped it.
- Helbreath re-checks learned spells if Intelligence fell.

The event list prints **Your stat has been changed.** Spend the new three points in the ordinary Level Up window. Until you do, you are no longer at the 607 total, so you cannot state-change again.

## What fails

| What you tried | What you see |
| --- | --- |
| No Majestic / Gizon points | Silent. Nothing is sent. |
| The six stats do not total **607** | Silent on the server. |
| Not exactly three decrements, or a bad row id | **Your stat has not been changed.** |
| A row would fall below **10** or pass **200** | Failed line |
| Guild master Charisma would fall below **20** | Failed line |

A failed change does not spend the Majestic point.

## Distinction from Level Up

| Behavior | Level-up points | State-change |
| --- | --- | --- |
| Currency | Leftover **LU** from ordinary levels | **1** Majestic / Gizon |
| Direction | Adds to a row | Removes from a row, then you add elsewhere |
| When | Any time you have unspent LU | Only at the finished 607 total |
| Window text | **\* Points left:** | **\* Majestic Points Left** |
