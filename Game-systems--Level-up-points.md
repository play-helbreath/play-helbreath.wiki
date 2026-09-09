# Level-up points

Each ordinary [level](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling) adds **3** unspent points. This page is how those points are shown, spent, refused, and saved. For the exact formulas and reject table, see [level-up point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-up-points). The six rows and the lifetime totals are [attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation). Moving already-placed points is the state-change guide.

## How you get them

The pool starts with the leftover from create (usually **0** after you placed the first 10). Every level increase adds **3**. Unspent points stay on the character as the saved **LU** pool. Logging out does not throw them away.

Helbreath also paints a yellow **Level Up** label on the playfield when the leftover is above **0**. F5’s **Level Up** button opens the window. For the button, see [character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog). For the shell icon, see [status indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators).

## The Helbreath window

1. **F5**, click **Level Up**.
2. The box says **When level up, your specific stats will be increased by setting.** and **\* Points left:**
3. Click **+** / **−** on Strength, Vitality, Dexterity, Intelligence, Magic, or Charisma. Hold **Ctrl** to move **5** at a time. A row already at **200** has no **+**.
4. The planned total turns red on that row.
5. **OK** sends the setting if you actually moved a point. The window closes.

You do not have to spend all three. Leftover stays for the next session.

## What a legal spend does

The world adds the six increments, subtracts that sum from the pool, and notifies:

**Your stat has been changed.**

F5 then shows the new six numbers and the new leftover. Hit Point, Mana Point, Staminar Point, and carry update from the new attributes. Create-screen ceilings (**14**) do **not** apply here; the lifetime ceiling **200** does.

## Invalid allocations

| What you tried | What happens |
| --- | --- |
| Confirm with an empty pool | **Your stat has not been changed.** |
| Spend more than the leftover | Same failed line |
| This spend would push the six-stat total past **70 + 3 × (level − 1)** | Failed line |
| The unspent-point pool itself is already too large for that cap | The world shrinks the pool (never below **3**) and fails the spend |
| A row would pass **200**, or a negative increment | Silent. No line. The six numbers stay |

Helbreath agrees on those rejects.
