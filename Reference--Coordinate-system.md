# Coordinate system

There is no single world-wide number. The same **(100, 100)** on `aresden` and on `elvine` are different tiles.

## The grid

Each map is a rectangle of integer tiles.

| Axis | Meaning |
| --- | --- |
| **X** | East. **0** is the west edge. X grows to the right on the screen |
| **Y** | South. **0** is the north edge. Y grows down on the screen |
| Origin | **(0, 0)** is the northwest corner of **that** map |

Your own tile is one pair. A neighbor is **X±1** and/or **Y±1**. You cannot stand on a fraction.

Sizes are [map walkability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-walkability). `fightzone4` is **80×80**. A city street is larger.

## What is a legal tile

File bounds:

**0 ≤ X < width** **0 ≤ Y < height**

Outside that rectangle is not a tile.

Helbreath also closes a **20**-tile rim for play:

**20 ≤ X < width − 20** **20 ≤ Y < height − 20**

A file-open tile on that rim still refuses a step. Large fields already paint the rim closed. Small civic rooms stay open in the item listing; the rim is what leaves a floor in the middle.

## How you see a pair

| Surface | What it prints |
| --- | --- |
| Quest target | **Position: X, Y Range: N block** |
| Door target **−1, −1** | Not a hole. The world picks a free start tile |
| Everyday HUD | No live X, Y in the client |

A painted warp stores map name plus that pair ([map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions)).

## Screen

Ground tiles are **32×32** pixels. About **twenty** fit across the 640×427 playfield, about **thirteen** down. The camera keeps you about **ten** tiles from the left and **seven** from the top.

Clicks on the playfield are converted back to a tile. The bottom **53** pixels are HUD, not the world ([world viewport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Viewport)).

## Worked cases

| Written | Meaning |
| --- | --- |
| `aresden` (0, 0) | Northwest file corner. Helbreath play refuses it (rim) |
| `aresden` (20, 20) | First playable tile if the file bit is open |
| `elvine` (20, 20) | A different place. Same numbers, other map |
| Target **−1, −1** | Use that map’s start list |
| (1.5, 10) | Not a tile |
