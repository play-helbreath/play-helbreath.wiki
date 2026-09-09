# Dynamic magic effects

Rules that Fire-Field, Fire-Wall, Ice-Storm, and the other ground objects share. For how they look, see [magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects). For the type list, see [dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects). For named footprints, see [field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic), [wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic), and [storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic).

## What is shared

| Rule | Helbreath |
| --- | --- |
| One object per tile | A second place on that square is skipped |
| Town / farm maps | **aresden**, **elvine**, **arefarm**, **elvfarm** refuse the cast (no mana), except during Crusade |
| Fire on unwalkable ground | The fire tile is not placed |
| How long | Catalogue **Last** seconds, plus **1–4** extra seconds |
| Rain on fire | Shortens the remaining fire time |
| Who sees it | Anyone who has the tile in their [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window |
| Tick cadence | About every **3** seconds |
| You leave the map | The object stays on that map |

The tiles stay [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability). Fire, poison, ice, and spikes are not walls.

Leaving, logging out, or changing maps does **not** pick the object up. Coming back, it is still there if the timer has not run out.

## What a tick does

Each cadence, every live occupant in that object’s tick box can lose Hit Point. Named dice stay on the field / wall / storm pages. A tick can kill ([death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution)). Hold-Person can fall off. Paralyze usually does not (Ice-Storm).

Poison-Cloud and Cloud-Kill can also apply poison ([resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance)). Ice-Storm can freeze.

When the timer ends, nearby clients lose the sprite. There is no extra event-list line.
