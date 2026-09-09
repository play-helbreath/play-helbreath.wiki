# Map farms

This is where a seed can plant. How the hoe and the pile work is [farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming). Output to map is [find a resource](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-resource). Doors are [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

A plot is an outdoor tile whose map file marks the farm bit. Helbreath plants on that target tile. It does not also require the farm map name. City dirt that carries the bit is a plot.

## Maps that hold plots

Four of **79** hosted maps. The other **75** have no farm bit. A map may hold **200** live **Crops** bodies.

| Map | Plots | Where they sit |
| --- | ---: | --- |
| `arefarm` | **3315** | Two farm fields |
| `elvfarm` | **2660** | Two farm fields |
| `aresden` | **956** | One city field |
| `elvine` | **1148** | One city field |

Every seed on the [farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) table plants on any of these tiles. There is no map-specific crop. That table has **14** seeds.

You can walk a plot ([map walkability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-walkability)). A crop already on the target refuses (**This is not an area to farm.**).

## Aresden Farm (`arefarm`)

**3315** plot tiles. Two large fields:

| Field | Box | Tiles |
| --- | --- | ---: |
| Northwest | **58–119, 87–132** | **1412** |
| Southeast | **137–225, 155–200** | **1866** |

A **33**-tile pocket sits at **176–183, 191–196**. A few leftover tiles sit next to the southeast field.

The no-attack pad ([map safe zones](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-safe-zones)) is north of the start, not on these fields.

## Elvine Farm (`elvfarm`)

**2660** plot tiles. Two large fields plus a middle strip:

| Field | Box | Tiles |
| --- | --- | ---: |
| Northwest | **49–116, 75–119** | **1458** |
| Southeast | **151–212, 137–191** | **1024** |
| Middle strip | **98–129, 107–127** | **144** |

Smaller pockets sit at **146–150, 179–184**, **44–47, 96–100**, and **179–181, 162–164**.

## Aresden street (`aresden`)

**956** plot tiles. One field at **179–238, 156–199** (**944**), plus a few leftover tiles on the west and north edges of that box.

This is ordinary city dirt, not a civic interior. The street no-attack pads do **not** cover it.

## Elvine street (`elvine`)

**1148** plot tiles. One field at **93–146, 179–227**.

Same rule: Helbreath plants here.

## What you plant

The fourteen seeds share every plot. For the pile name and Farming gate, see [farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming).

WaterMelon, Pumpkin, Garlic, Barley, Carrot, Radish, Corn, CBellflower, Melone, Tommato, Grapes, BlueGrapes, Mushroom, and Ginseng.

## Maps with no plot

Dungeons, Middleland, hunt fields, Icebound, Bleeding Island, civic interiors, fight zones, and event realms have no farm bit.

A seed target there prints **This is not an area to farm.**

`default` has no plot.
