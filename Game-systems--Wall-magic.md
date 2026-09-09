# Wall magic

A target that lays a **line of fire** across the ground. For how those tiles look, see [magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects). For the catalogue, see [fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields). Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). Square fields are [field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic). Ice-Storm is [storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic).

## How it sits

The catalogue name is **Fire-Wall**. Click a target. The wall is **perpendicular** to the line from **you** to that target.

It occupies the target and **two** tiles each way along that cross-axis: **five** fire tiles. Facing the target north or south lays the wall **east–west**. Facing it east or west lays the wall **north–south**. A diagonal target lays a diagonal wall.

A tile that already holds a field object is skipped. The rest still land. Walls do not clip the line.

On **aresden**, **elvine**, **arefarm**, and **elvfarm** the cast is refused. Silent. **No mana**. Helbreath lifts that during Crusade.

## While it lives

The tiles stay [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability). This is not a stone wall. Standing on a fire tile, or on a neighbor, takes a fire tick (**1–6** damage).

A tick can kill ([death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution)). Dropping the wall on an innocent can be a [crime](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions).

When the timer ends, the sprites vanish. Shared object rules are [dynamic magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dynamic-effects).
