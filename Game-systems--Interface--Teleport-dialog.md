# Teleport dialog

This is William’s and Gail’s **target list**. For who may open it, see [teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services). For who sees which row, see [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists). For paying a yellow William row, see [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport).

## How the list opens

**Talk** never opens it.

| Body | Query | Button | Menu line |
| --- | --- | --- | --- |
| **William** | **Cityhall Officer** | **Offer** | **Teleporting to dungeon level 2.** |
| **Gail** | **Heldenian staff officer** | **Trade** | **Teleport to Battle Field** |

William’s line greys unless you are a **citizen**, PK-Count is **0**, and Crusade is off. A grey click can still ask. The world then filters the rows.

Gail’s line stays on the menu. Other Trade lines sit on the [command hall dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Command-hall-dialog).

Both boxes are **258×339** at **337, 57**. You can drag them.

A skill window already open refuses the query: **Item transaction not finished.**

## Waiting and empty

The hall first prints **Now it's searching for possible area** / **to teleport.** / **Please wait for a moment.**

You cannot click those lines.

Empty: **There is no area that you can teleport.**

## The target page

Surviving rows print **Map Name:… Cost: N**. Idle is yellow. Hover is white.

The hall also reminds **Civilians cannot go some area.**

William’s page still prints the dungeon message even when a **0**-Gold row is listed: **Teleporting to dungeon level 2.** / **5000Gold is required** / **to teleport to dungeon level 2.** / **Would you like to teleport?** There is no Yes / No under that ask.

Gail’s target page does not print that header.

Click a yellow row. That click **is** the confirm. The hall closes at once.

William’s click can take Gold. Gail’s click does not. A refused click never takes Gold.

## After the click

Success is a [map transition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions). You vanish here and appear on the target tile.

William refuse lines print on the event list:

| Line | Meaning |
| --- | --- |
| **Your level is too low to go to the area.** | Below the min, or at/over the max |
| **Civilians cannot go to the area.** | Hunter on a forbidden row |
| **Travellers cannot go to the area.** | No city on a forbidden row |
| **Criminals cannot go to the area.** | Flagged on a forbidden row |
| **You may not teleport to the same town.** | Wrong city |
| **You need more gold to teleport.** | Short Gold |
| **..........................** | Heldenian-only row you cannot use |

Gail’s usual wartime refuse is an empty list, not those lines.
