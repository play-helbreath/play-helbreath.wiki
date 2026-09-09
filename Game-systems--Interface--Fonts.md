# Fonts

This is which **face** draws a letter. For what a tint means, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors). For where a name sits, see [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names). For how a line wraps, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text).

For the first-hour places, see [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages).

## What you are looking at

Helbreath mixes one Windows face with three sprite strips. A missing glyph is a **gap**, not another face.

| Face | Where it lives | What you read |
| --- | --- | --- |
| **Comic Sans MS** 16, not anti-aliased | Dialog lists, **F9** History, event stacks, connecting help, aligned titles | Soft round body. A row is about **15** pixels tall |
| **FONT1** (`sprfonts` 0) | “Next”, “Casting”, connecting headlines, leftover dash count | Tight bitmap. `!` through `z` only |
| **SPRFONTS2** (`interface2` 1) | Speech over a body, hover names, **Poisoned**, **-NPts** | Three sizes of the same strip |
| **Digit strip** (`interface2` 0) | HP and MP numbers | `0`–`9` only. `1` is narrower |
| Painted help art | **F1** pages, some New-Dialog titles | Not a live face. You cannot type in it |

Password boxes keep the Comic Sans metrics and draw `*` instead.

## Comic Sans

Most window prose uses this. The client asks Windows for **Comic Sans MS**, height **16**, normal weight, no smoothing.

A plain line can sit one pixel to the right in the same tint. A “shadowed” line stamps a near-black copy down and right, then the color on top.

**Put-aligned** text is the same face, centered or clipped inside a box **15** pixels tall. A long shop or notice line does not wrap; it is cut by that box.

Unknown letters still print if Windows has them. Sprite faces do not get that chance.

## Sprite faces

**FONT1** is `!` through `z` (no space picture). A space, or anything outside that range, is a **5**-pixel hole. Widths are baked; `W` is wide, `i` is not.

**FONT1** with a heavier shadow (the leftover dash count at **380, 454**) is the same glyphs, stamped twice behind.

**SPRFONTS2** is space through `~`. It has **three** banks:

| Bank | You see it as |
| --- | --- |
| 0 | Short speech, and **-NPts** / **Critical!** when the line is safe |
| 1 | Mid speech |
| 2 | Tall speech, the name under the cursor, and **Poisoned** on the HP trough |

Speech over a figure can stack **one to three** lines of that face. Damage floats that fail the letter check fall back to Comic Sans in red.

A second sprite sheet (`sprfonts` 1, **FONT2**) loads. Helbreath live draws do **not** use it. The API that would pick it is unused.

The digit strip is frames **6–15** of the add-on shell art. Width **6**, except **1** is **4**. Only `0`–`9` draw. HP sits at **85, 441**; MP at **85, 463**. SP has **no** number in the game.

## Limits you can see

| Limit | What happens |
| --- | --- |
| Chat draft **63** letters (buffer **64**) | The strip will not take more. Face is Comic Sans |
| Character name **10** letters | Create and select clip there |
| Sprite letter out of range | A 5-pixel gap. No fallback face |
| Aligned dialog box | One 15-pixel row. Extra width is clipped, not wrapped |
| Password field | Same face and width, every letter is `*` |

There is **no** bold or italic live face. A button that looks heavier is a different sprite bank or a brighter tint, not a weight.

Readability is the 640 window: Comic Sans at 16 on the dark panels, and the bitmap strips over the playfield. Night wash tints the world, not the shell letters.
