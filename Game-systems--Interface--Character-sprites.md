# Character sprites

This is how a **player figure** is built on the playfield. For the five body rows, see [base appearance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Appearance). For which gear paints, see [equipment presentation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-presentation).

For the create preview, see [character appearance](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#appearance).

Walk, swing, hit, and death frames sit later. This page is the stack.

## What you are looking at

One body, eight facings. There is no unfaced stand.

| Part | What it is |
| --- | --- |
| Body type | Male **1–3** or female **4–6**. That is sex plus skin |
| Underwear | Cloth under later pants |
| Hair | Cut and tint. A helm hides the cut |
| Armor layers | Arms, pants, boots, chest, helm, cape |
| Hands | Weapon and shield only while [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-mode) has them drawn |
| Tints | Hair tint, and dye on that worn layer |

Rings and most neck pieces stay on the [F5 doll](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment). They do not redraw this figure. An [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) stands beside you.

Sex-locked `(M)` / `(W)` art follows the current body.

## Facing

North, northeast, east, southeast, south, southwest, west, northwest. The same stack is used; some angles put the **weapon or cape behind** the body so it does not cover the torso.

A city side does **not** recolor the body. Clothes do.

## Layer order (typical)

Bottom to top, when the weapon is in front:

1. Underwear
2. Hair (if no helm hide)
3. Boots, or boots first when a skirt is on
4. Pants
5. Arms / sleeves
6. Body
7. Chest armor (unless **SantaCostume** hides it)
8. Helm
9. Shield
10. Cape (facing can move this earlier)
11. Weapon

Peace puts the weapon away. The body still stands.

## When a layer is gone

| You see | Why |
| --- | --- |
| No hair | A helm is on. The cut is still saved |
| No underwear | Pants hide it |
| Empty chest | Nothing in that slot, or Santa hides ordinary armor |
| Empty hands | Peace, or nothing held |
| No body | [Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) ([aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects)), or [Observer](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Camera) |
| Someone else’s body | [Polymorph](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) until it ends |

Nearby players see a legal equip or a potion cycle at once. A refused equip leaves the old picture.
