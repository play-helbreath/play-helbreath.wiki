# Target shapes

An attack or spell can affect a single tile, a line, or an area around the selected target.

Facing does **not** rotate these shapes. Walls do **not** clip them.

## Construction

| Shape | How it is built | Inclusive size |
| --- | --- | --- |
| **Self** | Target must be your tile | **1** tile |
| **Actor** | One live occupant on the target tile | **1** tile |
| **Tile** | The ground. Who stands there is not the target | **1** tile |
| **Box** | Target-centered. Catalogue **R**, **S**: every tile **destX ± R**, **destY ± S** | **(2R + 1)** by **(2S + 1)** |
| **Line** | Bolt from **you** toward target. Starts **two** steps out, up to **eight** steps. Each step is a **plus** (that tile and the four cardinals). Stops at target or king-move **1**. Then the target box | Plus tiles, then target **5 × 5** or **7 × 7** |
| **Field** | Target-centered objects that stay and tick | Catalogue box (often **5 × 5**) |
| **Swing** | One target tile. Own tile is **0** and has no swing | **1** tile |
| **Dash** | Exact target **2** cardinal or diagonal | **1** target |

A pair **1, 1** is **3 × 3**. **2, 2** is **5 × 5**. **2, 3** is **5** east–west by **7** north–south. **Detect-Invisibility** uses **± 8** (**17 × 17**), not the catalogue **1, 1**.

Edges are included. Tiles off this map have no occupant.

## Who is inside

| Shape | Occupants |
| --- | --- |
| Self | You only. Anyone else spends mana and does nothing |
| Actor | That live body. **Mass-** names are still one actor |
| Box | Every **live** occupant in the box. You can stand in your own splash. Some names also target-hit the center twice |
| Line | Live occupants on each plus, then the target box |
| Field | Whoever is on a tick tile later |
| Swing | The target body. One-tile follow if they stepped off |

A Helbreath [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) that still has HP is live.

## Worked cases

| You click | Shape | Tiles |
| --- | --- | --- |
| Your figure, Heal | Self | Your tile |
| A neighbor, Energy-Bolt | Box **2, 2** | Target and two tiles each way (**5 × 5**) |
| Empty ground two east, Lightning-Bolt | Line | Plus tiles along the walk, then target **5 × 5** |
| A body two east, dash | Dash | That target only if it is exact **2** |
| Fire-Field target | Field | Target **± 2**, then ticks |

## Related reading

[Range boundaries](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Range-boundaries) · [spell targets](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-targets) · [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection)
