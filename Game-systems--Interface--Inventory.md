# Inventory panel

This is the **F6** bag picture. For how to drag, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag). For the first-hour move, see [move inventory](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move). For how to read icons, see [inventory display](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Inventory-display). For how the pictures are drawn, see [item sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-sprites). For worn gear, see [equipment](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment).

![The inventory panel, with Upgrade and Manufacture controls along its lower edge.](https://raw.githubusercontent.com/wiki/play-helbreath/play-helbreath/assets/screenshots/inventory-panel.png)

The inventory panel, with Upgrade and Manufacture controls along its lower edge.

## What you are looking at

Press **F6** or click the Inventory button. A box opens at **380, 210**. You can drag it.

The bag is a small field, not a numbered list. Icons sit at saved pixels. The drop rectangle is about **170×105** (origin **32, 44** inside the frame).

Worn gear is **hidden** here. It still uses a slot. Take it off and the icon returns to that pixel.

There is **no** gold wallet and **no** weight number on this window. Gold is an icon. Load sits on F5.

| You see | What it means |
| --- | --- |
| An icon | A pile you carry and are not wearing |
| Two icons overlapping | Both are there. Last touched is on top |
| A faded / dim icon | Busy or disabled (a use or skill has it) |
| A tinted weapon or armor | Dyed |
| A number on the icon | Consume pile or arrow stack. Helbreath uses commas on large counts |
| No digit on a potion | Eat-type bottles do not merge |

Eat potions stay one icon each. For stacks, see [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks). For where a new pile lands, see [inventory ordering](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering).

## Bottom strips

Hover lights the art.

| Strip | Where | Click |
| --- | --- | --- |
| Gizon | Bottom left **23, 172** | Opens the [upgrade dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Upgrade-dialog) |
| Manufacture | Bottom right **140, 172** | Opens the [crafting dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crafting-dialog) list if you know the skill and have the tool |

No manufacturing skill: **The manufacturing manual is purchasable in Blacksmith.** Hands full or already using a skill also refuse.

## Controls

| Action | Result |
| --- | --- |
| Left-click and hold | Pick up that icon. It follows the mouse |
| Release in the field | Park it there |
| **Shift**+release | Same-name icons gather on that pixel. Not a merge |
| Release outside the bag | [Drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) to the ground |
| Double-click | [Use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) or [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) |
| Drop onto F5 | Equip if it can be worn |
| **F6** / **Esc** | Close |

The cursor can show the item name while you drag. If the icon snaps back, the move did not take.

Icons may overlap. Touch the edge of a buried icon to pull it forward.

## Capacity on this picture

The bag holds **50** piles. A worn piece still counts. A 51st new pile is refused (**You can't carry anymore items.**). Adding more Gold onto Gold you already hold does not need a new slot.

Weight is a second lid ([carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight)). Those kilos are on F5, not here. For fail lines, see [inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity).

## Invalid and busy

| You see | Why |
| --- | --- |
| Dim icon | Use, eat, or a skill has that pile |
| Snap-back | Drop was outside the field, or the move failed |
| Pale-green refuse | Full bag, overweight, dead, or hands not free |
| Icon gone | Worn, dropped, sold, given, or the last count was used |

You cannot use items while dead.
