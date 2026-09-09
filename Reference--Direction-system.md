# Direction system

There is no unfaced stand. **0** is refused.

## The eight values

Clockwise from north. A new character starts facing **5** (south).

| # | Name | Step (ΔX, ΔY) |
| ---: | --- | --- |
| **1** | North | (0, −1) |
| **2** | Northeast | (1, −1) |
| **3** | East | (1, 0) |
| **4** | Southeast | (1, 1) |
| **5** | South | (0, 1) |
| **6** | Southwest | (−1, 1) |
| **7** | West | (−1, 0) |
| **8** | Northwest | (−1, −1) |

The figure’s feet show which one ([movement poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Movement-poses)). Sprites use slot **number − 1**.

Opposite is **+4**, wrapped through **8**: 1↔5, 2↔6, 3↔7, 4↔8.

## From a target tile

The heading to another tile is a **quadrant**, not an angle.

| Target is | Heading |
| --- | ---: |
| Same tile | **0** (refused) |
| Same X, smaller Y | **1** |
| Same X, larger Y | **5** |
| Same Y, larger X | **3** |
| Same Y, smaller X | **7** |
| East and north | **2** |
| East and south | **4** |
| West and south | **6** |
| West and north | **8** |

A target **1** east and **10** north is **2** (northeast), not north. Only a target on your exact row or column is cardinal.

A walk or a click swing uses that heading. A path that is blocked can then try the two neighbors on either side of it (±1, then ±2).

## What else uses it

| Use | Rule |
| --- | --- |
| Rear hit | Your number equals **their** number. Their defense is halved |
| Illusion-Movement | The sent heading is computed **target → you** (the opposite) |
| Talk / some skills | The neighbor at your current number |
| Door / teleport | Stored target facing is one of **1–8** |
| Shove / knock | The target is pushed one step on a heading |

## Worked cases

| You at | Target | Heading |
| --- | --- | ---: |
| (50, 50) | (50, 49) | **1** north |
| (50, 50) | (51, 50) | **3** east |
| (50, 50) | (51, 40) | **2** northeast |
| (50, 50) | (50, 50) | **0** |
| Facing **3**, target facing **3** | A land | Rear |
| Facing **3**, target facing **7** | A land | Front |
