# Item sprites

This is how an **item** is drawn. For how to drag, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag). For the bag field, see [inventory](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). For names, see [items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items).

For worn layers on your figure, see [character sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-sprites). This page is the icon.

## Three pictures

One catalogue row can use three arts.

| Picture | Where |
| --- | --- |
| Ground | `item-ground` on the tile |
| Bag / drag | `item-pack` in F6 and under the cursor |
| Worn | The doll and the playfield stack. Necks and Angels can still use pack frames |

Sprite and frame come from the row. Color tints that same art ([dye](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dye), [rare items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items)).

There is **no** mystery icon. Helbreath never hides a name behind an unidentified box. A rare is still a Dagger picture with a tint and a green name.

## Where you see it

| Context | What you see |
| --- | --- |
| Tile pile | Ground art. Weapons, bows, shields, and axes use one tint table. Other piles use another. Hover flickers the pickup cursor. There is no name on the pile |
| Several piles | Helbreath can stack up to **12** on one tile. Newest on top. |
| F6 bag | Pack icon at a saved pixel. Worn pieces are hidden |
| Count | Consume and arrows print a digit. Helbreath can use commas. Eat bottles do not |
| Busy | The pack icon goes dim while a use or skill holds it |
| Drag | The same pack icon follows the mouse. The cursor can add name, **Weight**, and **Endurance** |
| F5 doll | Worn art on the body, not the bag icon |
| Shop / bank / sell | A name list. Not the bag field |
| Exchange | Bag icons in the four-plus-four slots |

For how stacks merge, see [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks). For how a pile is taken, see [pick up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up).

## Selection

There is no sticky selected-item ring. Click hits the topmost icon under the pointer. Overlapping icons are both there.
