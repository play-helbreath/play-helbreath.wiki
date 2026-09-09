# Interface colors

This is what a **tint means**. For the faces, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts). For where a name sits, see [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names). For how a line wraps, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text).

For channel names also, see [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). For who is legal to target, see [hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility).

## What you are looking at

A color is a **code**. The same code can appear in **F9**, on the event stacks, and on a hover line. Read the code, then the words.

Night wash tints the **field**, not these letters ([lighting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Lighting-effects)).

## Channels

Talk and notices share one table. **F9** and the event stacks use these RGB values. F9 say is a touch paler than the stack.

| You see | RGB | Whose line |
| --- | --- | --- |
| White / pale gray | **230, 230, 230** (F9). **225, 225, 225** (stack) | Nearby say |
| Guild green | **130, 200, 130** (F9). **130, 255, 130** (stack) | Guild (`@` / `^`) |
| Shout red | **255, 130, 130** | Shout (`!`) |
| City blue | **130, 130, 255** | Side (`~`) |
| Party gold | **230, 230, 130** | Party (`$`) |
| Whisper gray | **150, 150, 170** | `/to` |
| Pale green | **180, 255, 180** | The game. No speaker name |

Pale green first when something fails. A named line in another tint is still a person.

A leftover Observer on/off can sit white on the **upper** stack. Treat it as the game.

## Hostility

The hover tag, not the body art. For placement, see [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names). For the pair catalog, see [player relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-relationships).

| Tint | RGB | Meaning |
| --- | --- | --- |
| Red | **255, 0, 0** | **(Enemy)**. Other city, a criminal, or a hostile NPC |
| Blue | **50, 50, 255** | **Neutral**. Traveler, or a civilian facing the other city |
| Green | **30, 200, 30** (player standing). **30, 255, 30** (NPC **(Friendly)**) | Same city, or a friendly NPC |
| White | **255, 255, 255** | The name itself. The tag under it carries the code |
| Guild gray | **180, 180, 180** | **Guildmaster** / **Guildsman** line |
| Illusion gray | **150, 150, 150** | **(Unknown)** while confused |

The pointer **shape** agrees with this code ([cursors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors)): sword on Enemy, talk on Neutral or Friendly. Helbreath does **not** paint a colored ring on the target.

## Status and warnings

| Tint | Where | Meaning |
| --- | --- | --- |
| HP red **200, 100, 100** | Shell number | Current HP |
| MP blue **100, 100, 200** | Shell number | Current MP |
| Poison HP tint | Same number, warmer | You are poisoned. **Poisoned** is also written |
| Map gold **200, 200, 120** | Lane under SP | **mapname(x,y)** or **Rest Exp:** |
| Battle gold **200, 200, 25** | Fight-zone box | **This is a battle area** |
| Low-HP warning | Pale-green event | **Warning! HP is very low. Danger!!** Current below **20**. Not a new bar color |
| Using-skill white **235, 235, 235** | Center of the field | A skill is still running |

A short HP trough is the cover growing. It is not a second red.

## Items

| Tint | Where | Meaning |
| --- | --- | --- |
| White **255, 255, 255** | Inspect / drop name | Ordinary pile |
| Special green **0, 255, 50** | Inspect / drop name | Rare prefix, unique, or other special row |
| Gray **150, 150, 150** | Lines under the name | Extra inspect words (limits, second stats) |
| Dim / faded icon | Bag picture | Busy or disabled. A use or skill holds it |

Green on the **name** is not dye. Dye tints the **picture** ([dye](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dye)).

Shop and bank lists are name lists in the dialog face, not this green.

## Selection and disabled

Helbreath selection is the **pointer** and a brighter label, not a highlight box.

| Look | Meaning |
| --- | --- |
| White words on an F12 row | That option is on |
| Gray words | That option is off |
| Darker **disabled** | The row cannot be used now |
| Bright “Next” / “Casting” | The control is live |
| Near-black “Next” / “Casting” | The control is dead |
| Parchment brown **45, 25, 25** | Ordinary dialog body |
| Near-black **4, 0, 50** | Some confirm titles |
| Dim bag icon | That pile is busy |

A focused field on the login and create screens is the caret, not a colored outline.

## Contrast

Dialog letters sit on dark wood or parchment with a one-pixel shadow. Playfield tags sit on the world with the same shadow.

The 640 window does not recolor the shell at night. If a letter is hard to read, it is the art under it, not a second face.
