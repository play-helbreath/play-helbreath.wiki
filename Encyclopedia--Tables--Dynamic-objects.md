# Dynamic objects

A dynamic object is a **temporary sprite on one tile**. The Helbreath list has **14** types (IDs **1–14**). For magic ticks, see [dynamic magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dynamic-effects). For how they look, see [magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects). For field squares, see [fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields).

## Shared rules

| Rule | Value |
| --- | --- |
| One per tile | A second place on that square is skipped |
| Walk | Fire, ice, poison, spikes, and fish do **not** close the tile |
| Lock | **mineral1** / **mineral2** and city flags close the tile until they go. Exact check: [Occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Occupancy) |
| Timer | Timed types last catalogue **Last** plus **1–4** s |
| Rain | Shortens remaining **fire** / **fire3** |
| Permanent | `NULL` last time: minerals and planted flags stay until spent or cleared |
| Sight | Anyone who has the tile in their [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window |
| Leave the map | The object stays on that map |

Crops, ground piles, and Crusade buildings are **not** this list.

## Every type

| ID | Type | What you see | Who places it | How it ends | Details |
| ---: | --- | --- | --- | --- | --- |
| **1** | `fire` | Fire on the ground | **Fire-Field**, **Fire-Wall** | Timer. Rain shortens | [Field](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic), [wall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic) |
| **2** | `fish` | Placed carp / bream sprite | **fish-point** generator | **10** / **20** / **30** min, or a catch | [Event fish](https://github.com/play-helbreath/play-helbreath/wiki/Events--Event-fish) |
| **3** | `fish-object` | Floating-item sprite | Same generator, rare pile | Same | [Event fish](https://github.com/play-helbreath/play-helbreath/wiki/Events--Event-fish) |
| **4** | `mineral1` | Rock vein | **mineral-point** types **1–4** | Hits spent | [Mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining) |
| **5** | `mineral2` | Gem vein | Types **5–6** | Hits spent | [Mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining) |
| **6** | `aresden-flag` | Planted Aresden pole | **AresdenFlag** targeted use | Event clear | [Event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |
| **7** | `elvine-flag` | Planted Elvine pole | **ElvineFlag** targeted use | Event clear | [Event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |
| **8** | `ice-storm` | One storm sprite | **Ice-Storm** | **30** s | [Storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic) |
| **9** | `spike` | Spike tiles | **Spike-Field** | **30** s | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic) |
| **10** | `poison-cloud-begin` | Poison puff start | **Poison-Cloud**, **Cloud-Kill** | **30** s (look stage) | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic) |
| **11** | `poison-cloud-loop` | Poison puff loop | Same | Same | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic) |
| **12** | `poison-cloud-end` | Poison puff end | Same | Same | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic) |
| **13** | `fire2` | Strike-building fire | Crusade meteor on a damaged civic strike | About **50** min | [Events](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) |
| **14** | `fire3` | Shot leftover fire | **Fire-Bow** land (not on a Heldenian-safe refuse) | **4–10** s (**1d7+3**). Rain shortens | [Bows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bows) |

Poison-cloud **10–12** are look stages of one cloud, not three fields.

`fish` is a named carp or bream. `fish-object` is a rare potion, gem, or **+2** weapon sprite. Ordinary water has **no** sprite.

`mineral1` is rock. `mineral2` is gem. Only `middled1x` and `dglv2` grow gems.

A planted pole is map state, not a second bag icon. Refuse: **You can't place flags here!**

## What blocks a walk

| Type | Helbreath |
| --- | --- |
| `mineral1`, `mineral2` | Tile closed until the vein is gone |
| City flags | Same close |
| Fire, ice, poison, spikes, fish | Walkable |
