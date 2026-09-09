# Crusade strategic flags

Crusade does **not** use a flag objective. The win is the other city’s four strike halls ([Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade)). For structures, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). For occupy poles, see [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag) and [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items). For heldenian plants, see [Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags).

## What Crusade does not do

There is no Crusade button that plants **AresdenFlag** or **ElvineFlag**. Constructors place towers. Commanders set marks and recall walkers. Those marks are not flags.

Gail’s **Taking Flags** is still in the Command Hall. It spends EK for a bag icon. That buy is not a Crusade duty tool.

## What happens if you plant

In the game a targeted use plant runs only while Heldenian is on ([event structure life](https://github.com/play-helbreath/play-helbreath/wiki/Events--Structures)). Crusade does not arm that path. Heldenian also refuses to start while Crusade is on.

A refused plant prints **You can't place flags here!** The bag icon stays.

Heldenian type **1** plants only on `BtField`. Type **2** plants on `GodH` ([Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags)).

## Middleland leftover tiles

`middleland` stores three `strategic-point` rows. They do not change Crusade halls, mana, or meteors.

| # | Tile | Weight |
| --- | --- | ---: |
| **1** | **(176, 224)** | **2** |
| **2** | **(456, 213)** | **1** |
| **3** | **(275, 286)** | **1** |

Side starts at **0**. `2ndmiddle` repeats the same three rows as comments. They are not live.

Middleland's [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag) locations do not support an active scoring contest.

For tiles, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources).

## What people mix up

| Thing | What it is |
| --- | --- |
| Strike halls | Civic footprints. Meteor HP. Not poles |
| ESG / GMG / ManaStone | Initial structures ([Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures)) |
| Commander overlay dots | Teleport / construct marks and constructor structures. Later map-status page |
| Heldenian **Aresden Flags:** | Death counts on the overlay. Not poles ([event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring)) |
| Occupy poles | Dynamic objects **6** / **7**. City flags, not a guild plot |

Mode end does not take a bag flag out of inventory ([event cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Cleanup)).
