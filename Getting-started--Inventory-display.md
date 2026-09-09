# Inventory and equipment display

Carried things live in two windows. **F6** is the bag picture. **F5** is the paper doll and the load numbers. Worn gear is on the doll and on your figure in the world. It is **not** drawn in the bag.

How to [drag](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move), [wear](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip), or [use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) an icon is already written. This page is how to read what you see. The visual guide sits on the [inventory panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). For how the pictures are drawn, see [item sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-sprites).

## The bag (F6)

The window is a small field (about **225×185**). Icons sit at saved coordinates inside it, not in a list. Where a new pile lands is [inventory ordering](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering).

| What you see | What it means |
| --- | --- |
| An icon in the field | An item you are carrying and not wearing |
| Two icons overlapping | Both are there. The last one you touched is the one a click hits |
| No icon for a worn Dagger | It is on the F5 doll |
| A faded / dim icon | That item is busy or disabled (a use or skill has it) |
| A tinted weapon or armor | A colored (dyed) piece |
| A number on the icon | A **consume** pile or an **arrow** stack. Helbreath prints large counts with commas |
| Bottom-left / bottom-right strips | Gizon and Manufacture. Leave them for later |

Eat-type potions (**BigRedPotion** and the other starter drinks) do **not** merge. Each bottle is its own icon, and Helbreath does not print a digit on it. Consume piles and arrows do merge and print a count. [Item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) is the rule page.

The bag holds up to **50** different icons. A 51st pickup is refused (**You can't carry anymore items.**). Weight is a second limit: [carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight).

[Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up) is how a ground pile becomes an icon.

## The paper doll (F5)

The visual guide sits on the [equipment panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment). The number columns sit on the [character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog).

The character window is taller (about **270×376**). The left and middle list identity, level, experience, HP / MP / SP as `current/max`, and **load**. The lower right is a body.

Each worn piece is drawn on that body in its place: head, chest, arms, pants, boots, back, neck, two rings, right hand, left hand, or a two-hand / full-body piece. Empty hair and underwear still show from your [appearance](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#appearance) when no helmet is on.

Point at a worn piece to highlight it. While you drag, the cursor can add the item name, **Weight**, and **Endurance**.

The same worn art appears on your figure in the playfield. Other people see that too.

Quest, Party, and Level Up lanes sit on the bottom of F5. They are not the bag.

## Gold and named piles

**Gold** is an item icon in the bag, not a separate wallet. Stacked gold is a consume-type pile, so it can show a count.

Named items live in the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items). The bag only shows the icons you currently hold.
