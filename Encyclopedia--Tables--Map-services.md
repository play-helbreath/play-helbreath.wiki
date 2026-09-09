# Map services

This is every non-shop civic counter. Shop Trade is [map shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-shops). Stand tiles are [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs). Doors are [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings). For first-hour walks, see [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services).

A service is a named body inside a hall. The street does not open the query. Name to map is [find an NPC](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-npc). Action to hall is [find a service](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-service). Name to every button is [NPC services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-services).

## What each counter does

| Service | Who | Maps | Stand tile | Details page |
| --- | --- | --- | --- | --- |
| Civic rights, hunts, target list | William | `cityhall_1`, `cityhall_2` | **(45, 43)** | [City hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall), [quests](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services), [teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters) |
| Weapon and armor repair | Tom | `bsmith_1`, `bsmith_1f`, `bsmith_2`, `bsmith_2f` | **(49, 33)** | [Blacksmith](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith) |
| Bank / warehouse piles | Howard | `wrhus_1`, `wrhus_1f`, `arewrhus`, `wrhus_2`, `wrhus_2f`, `elvwrhus` | **(66, 38)** | [Banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks), [warehouses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Warehouses) |
| Guild papers | Kennedy | `gldhall_1`, `gldhall_2` | **(42, 44)** | [Guild services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Guild-services) |
| Heldenian target | Gail | `CmdHall_1`, `CmdHall_2` | **(57, 50)** | [Teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters), [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall) |
| Learn magic | Gandlf | `wzdtwr_1`, `wzdtwr_2` | **(49, 33)** | [Wizard tower](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wizard-tower) |
| Clothes and tool repair | ShopKeeper-W | the four Shop floors | **(59, 42)** | [Shopkeeper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper) |

Target names, Gold, and landing tiles are [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports). This page is only who opens a list.

## Farm versus city

Farms have Shop, BlackSmith, and Warehouse only.

| Need | Farm maps | City-only maps |
| --- | --- | --- |
| Buy / sell / cloth repair | `gshop_1f`, `gshop_2f` | `gshop_1`, `gshop_2` |
| Weapon repair | `bsmith_1f`, `bsmith_2f` | `bsmith_1`, `bsmith_2` |
| Bank | `wrhus_1f`, `wrhus_2f` | `wrhus_1`, `arewrhus`, `wrhus_2`, `elvwrhus` |
| Citizenship, hunts, targets | — | `cityhall_1`, `cityhall_2` |
| Guild | — | `gldhall_1`, `gldhall_2` |
| Heldenian target | — | `CmdHall_1`, `CmdHall_2` |
| Learn magic | — | `wzdtwr_1`, `wzdtwr_2` |

`default` has none of these. Walk a farm first.

Two city Warehouse doors share one Howard list (`wrhus_*` and `arewrhus` / `elvwrhus`).

## Maps with no civic service

Churches have no priest. Revival rooms and jails have no counter. Barracks have dummies, not Tom. Hunt fields, dungeons, Middleland, fight zones, and event realms have no hall.

Guard Talk is not a service window ([guard dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue)).
