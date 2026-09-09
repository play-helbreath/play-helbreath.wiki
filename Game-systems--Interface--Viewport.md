# World viewport

This is the **playfield**: the top **640×427** of the live 640×480 window. For how the whole HUD is named, see [the gameplay HUD](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Hud). For how a click is read, see [target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect). For all mouse gestures, see [mouse controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Mouse). For why a figure is on screen at all, see [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility). For the exact **10 × 8** box, see [Visibility](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Visibility).

For the camera, see [camera](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Camera). For the gauges, see [status-bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars).

## What you are looking at

The map around your character fills the top of the window. Ground tiles are **32×32**. About **twenty** tiles fit across. About **thirteen** fit down before the shell.

The bottom **53** pixels are **not** this region. Clicks there hit gauges and buttons, not the world.

You do not see the whole map. The live window is about **ten** tiles east or west of you and **eight** north or south. That is wider than this cut, so a figure can appear at the edge before it is in the middle.

## What the ground shows

Tiles paint first. Then lights, then everything that stands on a tile, then spell and weather effects.

On each tile, south paints in front of north. A tree, wall, or person that is taller than one tile covers the ground behind it. A corpse on a tile lies under a living figure on that same square.

Walls block [steps](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run). They do not hide a person who is still in the awareness window.

| You see | What it is |
| --- | --- |
| Ground art | Walkable or blocked map tiles ([map tiles](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Map-tiles)) |
| Your figure | You. Worn gear sits on [equipment presentation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-presentation) |
| Other people, NPCs, creatures | Named when the pointer sits on them |
| A pile | A ground item. The cursor can become a pickup look |
| Weather / night tint | Rain, snow ([weather effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Weather-effects)), or a darker field. Not fog of war |
| Floating numbers / talk | Hits and speech over the figure |

[Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) can hide a body that is still in range. **Observer** draws no body for other players.

## What sits on top of the world

These are not tiles. They use the same 427-high cut:

| Overlay | Where | Details |
| --- | --- | --- |
| Event lists | Upper left, and lower left near **322** | [Messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages) |
| Chat type-in | Just above the shell, about **414** | [Chat](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat) |
| Names / hover | Next to the pointer | [Inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect) |
| F5–F9 / F12 windows | Over the playfield | [HUD](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Hud) |
| Guide-map square | A playfield corner | [Guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map) |
| **Level Up** | Yellow label on the field | [Level-up points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points) |
| Skill line | **You are using a skill...** | [Skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution) |

A window hides the tiles under its art. Close it when you need the ground.

## What a click means

| Pointer over | Left-click |
| --- | --- |
| Empty ground | [Walk](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) or [turn](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#turn-face) |
| A figure | Talk, or [attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode), after you read the name |
| A pile | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up) when you are next to it |
| A floating window | That window, not the tile under it |
| The shell (y **427** and down) | Not this region |

There is no separate Inspect key. The name **is** the inspect.

## Edges

The playfield stops at the window sides and at y **427**. Sprites and names clip there. The map itself can run past the cut; walk or (later) move the camera to bring more of it in.

A map change reloads this same cut on the target. There is no second load art.

If you die, movement and attack lock.
