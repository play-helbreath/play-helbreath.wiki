# Warehouses

A warehouse is a civic **interior**, not a second vault. For howard’s **120** rows, see [banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks). For how you click, see [warehouse services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#warehouse). For door boxes also, see [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings).

## The six interiors

Every floor is **100 × 100**. Howard stands at **(66, 38)**. You land at **(69, 43)** (or **(56, 36)** / **(59, 36)** from a street door). The telescope name is **Warehouse**.

| Official name | Map | Street | Door tiles |
| --- | --- | --- | --- |
| Aresden Warehouse | `wrhus_1f` | `arefarm` | **34–40, 88–90** |
| Aresden Warehouse | `wrhus_1` | `aresden` | **101–107, 183–185** |
| Aresden Warehouse | `arewrhus` | `aresden` | **217–223, 132–134** |
| Elvine Warehouse | `wrhus_2f` | `elvfarm` | **66–72, 195–197** |
| Elvine Warehouse | `wrhus_2` | `elvine` | **197–203, 127–129** |
| Elvine Warehouse | `elvwrhus` | `elvine` | **87–93, 174–176** |

`arewrhus` and `elvwrhus` are extra city doors, not a larger vault. Farm and city read the same list.

There is no farm-only hall rule. Shop and BlackSmith also have farm copies. Guild Hall does not.

There is no guild warehouse.

## What the building is

| Rule | Value |
| --- | --- |
| Keeper | `Howard` only. Query **Warehouse Keeper** |
| Vault | One list per character. Not the building’s |
| Shop floor | No. Not among the **10** [shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shops) |
| Safe pad | Whole interior (`no-attack-area` **−10**) |
| Day | Fixed day. No TIMECHANGE |
| Level gate | None |
| City lock | None on Howard. Wrong-city stay is still [forced home](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |

The list is the character’s. It is not the city’s or the guild’s. Another character on the same account has their own **120**.

No other resident stands here.

## Exits

The painted stair is **53–55, 33–34** on every floor.

| Map | Street land |
| --- | --- |
| `wrhus_1` | `aresden` **(107, 186)** |
| `arewrhus` | `aresden` **(222, 136)** |
| `wrhus_2` | `elvine` **(203, 130)** |
| `elvwrhus` | `elvine` **(92, 177)** |
| `wrhus_1f` | `arefarm` **(38, 92)** |
| `wrhus_2f` | `elvfarm` **(71, 199)** |

`wrhus_1f` also paints **61, 34–35** back to `arefarm` **(34, 90)**. `wrhus_2f` has no matching extra pad.

For exact tiles, see [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

## Crusade

City strike row **4** is the main warehouse door (`wrhus_1` at **(107, 183)**, `wrhus_2` at **(204, 127)**). Farm copies and `arewrhus` / `elvwrhus` are not on that list.
