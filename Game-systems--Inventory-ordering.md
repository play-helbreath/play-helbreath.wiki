# Inventory ordering

**F6** is a picture, not a numbered list. Each pile has a saved pixel inside a small field. How to drag is [inventory move](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move). This page is where a pile appears, how overlap works, and what stays after you log out.

There is **no Sort** button. You arrange by dropping icons. For the **50**-pile lid, see [inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits).

## The field

Helbreath clamps a drop to about **170 × 105** pixels: X from **0** to **170**, Y from **−10** to **95**. You cannot place an icon outside that rectangle and keep it in the bag.

Worn gear is hidden here. It still owns a pixel. Take it off and the icon comes back at that spot.

## Where a new pile appears

| How you get it | Where the icon sits |
| --- | --- |
| Login, after the saved list arrives | Last written pixel for that pile |
| Pickup or shop buy, **new** name | Default corner **40, 30** |
| Pickup or shop buy, same name already in the bag (eat potions, two Daggers) | The **same** pixel as that existing icon |
| Consume or arrow you already hold | Count is added. No new icon. See [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) |
| Warehouse [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve), new name | **40, 30** |
| Warehouse [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve), same name already | **One** pixel down and right of that existing icon |

A fresh character, or a pile that has never been dragged, stacks on **40, 30**. Drag them apart so you can see each one.

## How you move one icon

1. Left-click and hold.
2. Drag inside F6.
3. Release.

The pile stays where you drop it. The world stores that pixel. [Character saving](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Character-saving) writes it on logout, so the next login puts the icon back there.

Release outside the bag is a [drop](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move) to the ground, not a reorder.

## Shift-gather

Hold **Shift** when you release on the bag. Every other bag icon with the **same name** jumps to that same pixel. Two **RedPotion** bottles become one visible pile (they still occupy two slots). This is **not** a merge.

## Overlap and who a click hits

Icons may sit on top of each other. The last one you touched is drawn on top and is the one the next click hits. Touch the edge of a buried icon to pull it forward.

## After other actions

| Action | Picture |
| --- | --- |
| Wear a piece | Icon leaves F6. Pixel is remembered |
| Take it off | Icon returns to that pixel |
| Use, drop, sell, or give the last of a pile | That icon is gone |
| Relog | Saved pixels. Empty list slots pack to the front; the picture does not auto-arrange |
