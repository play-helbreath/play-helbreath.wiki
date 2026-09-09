# Map structures

This is how **buildings and structures** sit on the field. For ground cues, see [map tiles](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Map-tiles). For named civic doors, see [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings). For how a door fires, see [map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions).

This page is the picture.

## What you are looking at

A house on the street is a **prop**, not a room. The interior is another map. You only see that floor after the door loads.

| Family | What you see | Click / step |
| --- | --- | --- |
| Civic hall / shop / smith / warehouse / church | Outdoor walls and a roof. Telescope name on the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guide-map) | Walk the door strip. Playfield reloads |
| Barrack / jail / revival | Same idea. Some have **no** street door | Death, jail, or an event can drop you inside |
| Stair / dungeon entrance / farm gate | Painted walk-on tiles. Often a strip | Same target for the whole strip |
| Bridge / rampart band | Fortress tiles on the field | Walkable where the bit is open |
| Crusade / Heldenian marker | Tower, gate, collector, ManaStone | Occupancy. Not a civic door |
| Mineral / flag / fish sprite | A [dynamic object](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects) | Mine, plant, or fish — not a map load |

Roofs hide the inside. There is no “lift the roof while you stand in the street.”

South paints in front. A south wall can cover a north neighbor’s feet.

## Doors

A door tile is **walkable**. The target is stored on that square. Several tiles share one target (a wide gate).

Same-game server: the playfield reloads. You face the listed way. Nearby people see you leave.

Dead bodies do not take a door. A trade in progress is cancelled.

## Event structures

Towers and gates are bodies, not roofs. They use creature art ([creature sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Creature-sprites)). For life of a marker, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Structures).

Civic strike footprints can burn (`fire2`). That is leftover fire, not a new hall.
