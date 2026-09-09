# Majestic statistics dialog

This is the F5 **state-change** box. For what one point does, see [state-change points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points). For the exact 607 gate, see [state-change point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--State-change-points). The unspent-point total is the same [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) pool. Item +N sits on the [upgrade dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Upgrade-dialog).

## How it opens

Open **F5**. Click **Level Up** (**180, 340**). That first box is ordinary [level-up points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points).

The left button opens **this** box only when all of these are true:

- Unspent LU is **0**
- No half-finished + / − on that first box
- unspent Gizon is above **0**

Otherwise the left plate does nothing.

This box is **258×339**. It parks **+10, +10** from the Level Up Settings window. You can drag it.

## What it shows

**You can change 3 stats point for each Majestic Point.**

**\* Majestic Points Left** then the unspent-point total. The number is **green** when it is above **0**. Clicks do **not** spend that number until you confirm.

Six rows:

| Row | Current | Planned |
| --- | --- | --- |
| Strength | Now | After the − seats |
| Vitality | Now | After the − seats |
| Dexterity | Now | After the − seats |
| Intelligence | Now | After the − seats |
| Magic | Now | After the − seats |
| Charisma | Now | After the − seats |

A planned cut turns **red**.

## The − seats

There is **no** leftover **+** art. Hover lights only the **−** plate.

**−** (right of the row) takes one point off that row if:

- A free seat is left (you need **exactly 3**)
- That row is still above **10**

You can take all three from one row, or mix.

The hidden **+** click (left of **−**) only puts a planned cut back. It never adds a new point. **Ctrl** does not move **5** here.

A row already at **10** will not go lower.

## Confirm and close

| Control | Result |
| --- | --- |
| Right button | Sends the three cuts. Only lights once all three seats are filled |
| Left button | Closes. Nothing is sent |
| Right-click the frame | Same as the left plate |

There is no second confirm.

Close without sending does **not** undo the planned cuts. Use **+** first, or the next Level Up Settings still shows them and the Majestic door stays shut.

## After a good send

The event list prints **Your stat has been changed.** One Gizon point is gone. Unspent LU becomes **3**. Spend those on the ordinary Level Up box.

A refuse prints **Your stat has not been changed.** For owners, see [state-change points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points).
