# Map buildings

This is every named civic building and its interior map. For how a doorway looks, see [map structures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Map-structures). How a doorway feels is [map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions). Exact tiles are [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). Who stands inside is [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs). Shop floors are [map shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-shops). Hall buttons are [map services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-services).

Hover the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map) on a city or farm. The telescope prints a short name. The official name is what the client uses once you are inside. For first-hour walks, see [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services).

## How to read a row

| Column | Meaning |
| --- | --- |
| Telescope | Hover name on the street or farm |
| Official | Name while you stand inside |
| Door map | Outdoor map that holds the doorway |
| Interior | Map you load |
| Who | Counter you came for |

A building with **no street door** is still listed. You reach it by death, jail, or an event, then walk out.

Guild Hall, Command Hall, and the Wizard Tower have **no** farm copy. Shop, BlackSmith, and Warehouse do.

## Aresden Farm (`arefarm`)

| Telescope | Official | Interior | Door tiles | Who |
| --- | --- | --- | --- | --- |
| **Shop** | Aresden Shop | `gshop_1f` | **59–64, 69–70** | **ShopKeeper-W** |
| **BlackSmith** | Aresden Blacksmith | `bsmith_1f` | **63–75, 86–93** | **Tom** |
| **Warehouse** | Aresden Warehouse | `wrhus_1f` | **34–40, 88–90** | **Howard** |
| **Barrack** | Aresden Barrack 1 | `arebrk11` | **53–55, 132–133** | — |
| **Dungeon** | Middleland Dungeon | `middled1n` | **78–80, 69–71** | — |

The farm **Dungeon** hover is the entrance to `middled1n`, not the city dungeon. Elvine Farm has no matching entrance.

## Elvine Farm (`elvfarm`)

| Telescope | Official | Interior | Door tiles | Who |
| --- | --- | --- | --- | --- |
| **Shop** | Elvine Shop | `gshop_2f` | **88–93, 178–179** | **ShopKeeper-W** |
| **BlackSmith** | Elvine Blacksmith | `bsmith_2f` | **111–123, 186–193** | **Tom** |
| **Warehouse** | Elvine Warehouse | `wrhus_2f` | **66–72, 195–197** | **Howard** |
| **Barrack** | Elvine Barrack 1 | `elvbrk12` | **95–97, 148–149** | — |

The telescope still paints a **Dungeon** box at about **130–150, 195–215**. There is **no** painted dungeon door on this farm. Walk the city dungeon from `elvine` instead.

Elvine Farm doors the **12** barracks, not `elvbrk11`.

## Aresden street (`aresden`)

| Telescope | Official | Interior | Door tiles | Who |
| --- | --- | --- | --- | --- |
| **Cityhall** | Aresden Cityhall | `cityhall_1` | **135–146, 122–129** | **William** |
| **Shop** | Aresden Shop | `gshop_1` | **126–131, 166–167** | **ShopKeeper-W** |
| **BlackSmith** | Aresden Blacksmith | `bsmith_1` | **157–169, 194–201** | **Tom** |
| **Warehouse** | Aresden Warehouse | `wrhus_1` | **101–107, 183–185** | **Howard** |
| **Warehouse** | Aresden Warehouse | `arewrhus` | **217–223, 132–134** | **Howard** |
| **Magicshop** | Magic Tower | `wzdtwr_1` | **55–57, 117–118** | **Gandlf** |
| **GuildHall** | Aresden Guildhall | `gldhall_1` | **112–114, 96–97** | **Kennedy** |
| **Command Hall** | Command Hall | `CmdHall_1` | **94–103, 159–161** | **Gail** |
| **Church** | Aresien Church | `cath_1` | **185–187, 92–93** | — |
| **Dungeon** | Aresden Dungeon | `aresdend1` | **78–80, 209–211** | — |

`arewrhus` is a second Warehouse door, not a second vault ([warehouses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Warehouses)).

Gate labels that are **not** interiors:

| Telescope | Leads to |
| --- | --- |
| **The entrance to the Farm** | `arefarm` west edge |
| **The entrance to the Middle Land** | two north doors onto `middleland` |
| **The entrance to the Hunt-Zone** | south door onto `huntzone2` |

## Elvine street (`elvine`)

| Telescope | Official | Interior | Door tiles | Who |
| --- | --- | --- | --- | --- |
| **Cityhall** | Elvine Cityhall | `cityhall_2` | **135–146, 126–133** | **William** |
| **Shop** | Elvine Shop | `gshop_2` | **225–230, 151–152** | **ShopKeeper-W** |
| **BlackSmith** | Elvine Blacksmith | `bsmith_2` | **229–241, 106–113** | **Tom** |
| **Warehouse** | Elvine Warehouse | `wrhus_2` | **197–203, 127–129** | **Howard** |
| **Warehouse** | Elvine Warehouse | `elvwrhus` | **87–93, 174–176** | **Howard** |
| **Magicshop** | Magic Tower | `wzdtwr_2` | **180–181, 76–77** | **Gandlf** |
| **GuildHall** | Elvine Guildhall | `gldhall_2` | **76–78, 140–141** | **Kennedy** |
| **Command Hall** | Command Hall | `CmdHall_2` | **213–222, 87–89** | **Gail** |
| **Church** | Eldiniel Church | `cath_2` | **131–133, 76–77** | — |
| **Dungeon** | Elvine Dungeon | `elvined1` | **258–260, 81–83** | — |

Gate labels that are **not** interiors:

| Telescope | Leads to |
| --- | --- |
| **The entrance to the Farm** | `elvfarm` west edge |
| **The entrance to the Middle Land** | two south doors onto `middleland` |
| **The entrance to the Hunt-Zone** | north door onto `huntzone1` |

## Barracks

Farm door only. Then a short chain. Level cap **50**.

| City | Farm door | Chain |
| --- | --- | --- |
| Aresden | `arebrk11` | `arebrk11` ↔ `arebrk12`; `arebrk11` ↔ `arebrk21` ↔ `arebrk22` |
| Elvine | `elvbrk12` | `elvbrk12` ↔ `elvbrk11` ↔ `elvbrk21` ↔ `elvbrk22` |

Official names collapse to **Barrack 1** / **Barrack 2** per city. They are not shops.

## Interiors you leave, not enter

| Official | Interior | How you arrive | Exit |
| --- | --- | --- | --- |
| Revival Zone | `resurr1` | Aresden death restart | Sixteen pads back to `aresden` start |
| Revival Zone | `resurr2` | Elvine death restart | Sixteen pads back to `elvine` start |
| Aresden Jail | `arejail` | City PK / enemy-city death | Forced recall. No painted door |
| Elvine Jail | `elvjail` | Same, Elvine side | Forced recall. No painted door |

Neither jail nor revival zone has a telescope box on the street.

## Other named structures

| Place | What it is | Interior |
| --- | --- | --- |
| `HRampart` northwest door | Fortress labelled **Gail** | `GodH` at **(455, 204)** |
| `middleland` entrance | Field dungeon | `middled1x` |
| `middleland` Tower door | Tower of Hell | `toh1` |
| `middleland` Icebound door | Frost field | `icebound` (no civic hall) |

Crusade constructs and strike buildings are event objects, not these interiors ([event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures)).

Middleland itself has **no** civic building.
