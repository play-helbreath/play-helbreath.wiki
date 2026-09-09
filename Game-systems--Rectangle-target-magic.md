# Rectangle-target magic

How large the target-centered box is. Who is eligible inside it is [area-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Area-target-magic). Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). For the shape catalog, see [Target shapes](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Target-shapes).

## How to read the box

The target tile is the **origin**. The catalogue range pair is how many tiles **east or west** and **north or south** from that target.

A pair **R** and **S** includes every tile from `destX − R` through `destX + R` and `destY − S` through `destY + S`. That is **(2R + 1)** by **(2S + 1)** tiles. The target is in the middle. Edges are included.

The box is axis-aligned to the map. Facing does **not** turn it. Walls do **not** clip it. Tiles off this map simply have no occupant.

Click empty ground or a figure. The target is still that tile. There is no second confirm and no drawn outline.

## Catalogue boxes

| Names | Pair | Inclusive box |
| --- | --- | --- |
| Celebrating-Light, Confuse-Language, Armor-Break | 1 and 1 | **3 × 3** |
| Energy-Bolt, Fire-Ball, Fire-Strike, Triple-Energy-Bolt, Tremor, Energy-Strike, Lightning-Strike, Meteor-Strike, Chill-Wind, Ice-Strike, Mass-Chill-Wind, Mass-Ice-Strike, Confusion, Mass-Confusion, Illusion, Illusion-Movement | 2 and 2 | **5 × 5** |
| Mass-Fire-Strike | 2 and 3 | **5** east–west by **7** north–south |
| Staminar-Drain, Staminar-Recovery, Great-Staminar-Recov., Mass-Magic-Missile, Mass-Illusion, Mass-Illusion-Movement | 3 and 3 | **7 × 7** |
| Detect-Invisibility | **8** and **8** (not the catalogue 1, 1) | **17 × 17** |
| GM-KILL | 9 and 9 | **19 × 19** |

**Energy-Strike** and the other splash-only names still use their catalogue pair. They do not grow a second target hit ([area-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Area-target-magic)).

A later name whose pair you do not see here still follows the same **(2R + 1) × (2S + 1)** count.

## What fails

A target the shared rules refuse never opens a box ([spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting)). An accepted target with nobody in the box still spends mana.

The box is not a Fire-Wall or a Lightning-Bolt line ([line-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Line-target-magic)).
