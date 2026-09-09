# Equipment presentation

Worn gear is drawn on your figure and on the **F5** doll. How you [put it on](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) is already written. The visual guide sits on the [equipment panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment). For the playfield stack, see [character sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-sprites). For bag and ground pictures, see [item sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-sprites). [Base appearance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Appearance) is the body underneath. This page is which piece paints which layer, and when other people see the change.

## What each slot paints

| Slot | What the world shows |
| --- | --- |
| Head | Helmet. Hides the saved haircut while it is on |
| Body | Chest armor or robe |
| Arms | Gloves / hauberk sleeves |
| Pants | Trousers. Hide underwear cloth |
| Boots | Shoes |
| Back | Cape or mantle, drawn over the body |
| Right hand | One-hand weapon |
| Left hand | Shield |
| Two-hand | A weapon that fills both hands and **hides the shield** |
| Full body | **SantaCostume**. Ordinary robes are body. Conflicts are [equipment positions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-positions) |
| Neck | Pendant. Most neck pieces are F5-only; an [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) also adds the follower |
| Fingers | Rings. F5 doll; they do not redraw the playfield body |

Sex-locked `(M)` / `(W)` art follows the current body. A piece that cannot stay on is taken off; the layer goes empty.

## Color

A dyed or catalogue-colored piece tints **that** layer. The bag icon uses the same tint. How you apply a dye is [dye](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dye). Taking the piece off takes the tint with it.

Special glows (hero sets, some dark-knight weapons, Berserk) sit on top of these layers. For status auras, see [aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects).

## When it updates

Helbreath refresh the figure as soon as a legal equip or release finishes. People on the same screen see the new weapon, helm, or empty hands without a relog. A refused equip leaves the old picture.

Logging out keeps the worn set. The next login rebuilds the same layers from the saved bag.
