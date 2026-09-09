# Guide map

The guide map is a **128×128** telescope of the map you are on. It sits in a corner of the playfield. A pip marks you. Hovering a tile prints that tile, or a building name in town.

Named maps themselves live in the [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps). This page is how to open and read the telescope. The visual guide sits on the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guide-map).

## Open and close

| Client | Open / close |
| --- | --- |
| Helbreath | **Ctrl+M**, or the **Guide Map** line in **F12** |

Helbreath can also open the telescope when you first enter the world. Press the same control again to hide it.

The square snaps to a playfield corner (top or bottom, left or right) so it stays out of the 53-pixel shell. Drag it toward another corner and it jumps.

## Read it

- **Overview** (default): the whole map squeezed into 128 pixels. The pip is your tile scaled onto that square.
- **Zoom** (maximize): a 128-tile window centered on you. The pip is on your real tile inside that crop.

Hover the square. The guide map shows **(-): Minimize map** when you are zoomed, or **(+): Maximize map** when you are not.

Press **+** / **=** to zoom in, **-** to zoom out.

The pointer over the art shows `x, y`. On Aresden, Elvine, and the city farms it can instead name a building (Cityhall, Shop, Blacksmith, Warehouse, Magic Tower, and similar). [Find town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services) turns those names into a first-hour walk.

A hunt-event pip can blink on the telescope for about thirty seconds when the server marks a monster event. That is later event content.

## Walk from the map

**Double-click** a tile on the telescope. The game treats that as a long [click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move) toward that tile.

Tiles within about **30** of a map edge are ignored. Click farther in. Walls and water still stop you; the telescope does not path around them.

Some maps have no telescope art. The window can still open; the picture may be blank. Walk by the playfield instead.
