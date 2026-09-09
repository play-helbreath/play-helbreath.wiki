# Displayed names

This is **where a name sits** and what can hide it. For tints, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors). For the pair catalog, see [player relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-relationships). For why a body is on screen, see [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility). For the exact window, see [Visibility](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Visibility).

For the first-hour hover, see [target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect).

## What you are looking at

Helbreath writes a name when you **point**. There is no sticky plate and no Inspect key. Move off the body and the lines go.

| Kind | Where it sits | How long |
| --- | --- | --- |
| Player | On that figure, while pointed | Until the pointer leaves |
| NPC / creature | Same | Same |
| Ground pile | Beside the pointer, not on the tile | While pointed |
| Worn / bag icon | Beside the pointer while you drag or hover the icon | Same |
| Location | Shell lane **mapname(x,y)**. Telescope labels on the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guide-map) | Always on the shell. Telescope while that map is open |
| Your own card | **F5** name row | While the sheet is open |

Empty ground has **no** name.

## Players

Up to **10** letters. That is the create limit and the compare width.

Point at a body:

1. **Name** in white. Can add **, Party Member**. **Berserk** / **Frozen** can suffix the same line.
2. Optional guild line in gray: **Name Guildmaster** or **Name Guildsman** ([guild names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-names)). Up to **20** letters on the guild itself.
3. Standing in the hostility tint: **Traveller**, **Aresden / Elvine Civilian / Combatant / Criminal**, or **Criminal**.

You can point at **yourself**. Standing is green unless you are PK (red). **F5** repeats the name, standing, and **Criminal (n)**.

## Hidden and swapped

| State | What the name does |
| --- | --- |
| Out of the view window | No body. No name |
| Invisibility | Enemies see **no** body, so they cannot point. You and friends still can |
| Illusion | Other name becomes **?????** |
| Crusade, other-city player | Can print the object id instead of the name |
| Crusade NPC id **10000+** | **Mercenary** |
| Confused / illusion-owner | NPC standing becomes **(Unknown)** gray |

A vanished name is not a logout. Walk closer.

## NPCs and creatures

The catalogue name (ShopKeeper-W, Howard, a Slime) in white, plus **(Enemy)** / **Neutral** / **(Friendly)** in the hostility tint.

A third line can name a gift: **Clairvoyant**, **Poisonous**, **Explosive**, and the other specials ([creature specials](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-specials)).

Observer Mode can add a blue extra line on that hover.

## Items

No name on the ground picture. Point at the pile (or a bag / worn icon) and the inspect block follows the pointer:

| Line | Tint |
| --- | --- |
| Display name | White, or special green **0, 255, 50** |
| Extra words | Gray **150, 150, 150** |

Shop, bank, and sell windows are **name lists**, not this hover block. Dye tints the icon, not the letters.

## Locations

The shell lane is **mapname(x,y)** in gold unless **Ctrl** or a hover on that strip switches it to remaining experience.

The telescope writes civic labels on the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guide-map). **F5** can show a location string on the sheet.

Those are map and hall names, not player names.

## Clipping

| Surface | Cut |
| --- | --- |
| Character name | **10** letters |
| Guild name | **20** letters. `_` shows as a space |
| Chat draft | **63** letters. Not a name plate |

A sprite letter that the face lacks is a gap ([fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts)). It does not become `?` except the Illusion token.
