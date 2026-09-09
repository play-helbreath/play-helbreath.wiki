# Create-Food magic

**Create-Food** drops one eat-type pile on the target tile. It does **not** put food in the bag and it does **not** raise hunger by itself.

Where the target may land is [tile-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Tile-target-magic). Eating the pile is [hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger). Taking it is [pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up). For dice, see [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food).

## How you learn it

Circle One. [Intelligence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence) **18**. Tower Gold **100**. Mana **18**.

## How you target

Attack mode, a wand or empty hands with no shield, **F7**, click a [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) tile. It is a utility name. You may target it from the `default` pad.

An occupant or a corpse does **not** block the drop. The pile lands under them.

## What appears

| Roll | Helbreath |
| --- | --- |
| Half the targets | **Meat** |
| The other half | **Baguette** |

Always **one** piece. The bag is not checked. A full bag still lets the pile appear; you pick it up later, or you do not.

Helbreath can stack **12** piles on a tile.

The pile is ordinary shop food. Nearby clients see the same drop sprite as any other ground item. The clock is [ground-item expiry](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ground-item-expiry) ([ground-item aging](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging)).

## When nothing appears

| Target | Result |
| --- | --- |
| Wall, water, building, or other closed tile | Silent. Mana gone |
| Helbreath outer **20**-tile rim, or a mineral lock | Silent. Mana gone |
| Empty walkable tile | One **Baguette** or **Meat** |

There is no “cannot place” line. Unwalkable targets are a land, not a cancel ([mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs)).
