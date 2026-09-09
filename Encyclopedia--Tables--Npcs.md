# NPCs

This is every **resident** NPC in the Helbreath creature and NPC catalogue (**13** names). For hunt names, see [creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creatures) (**47**). The whole actor file is **115** names ([creature and NPC index](https://github.com/play-helbreath/play-helbreath/wiki/World--Actors)).

For where they stand, see [find an NPC](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-npc) and [NPC locations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-locations). For tiles, see [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs). For buttons, see [map services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-services) and [NPC services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-services). For quest stages, see [NPC quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-quests). For talk, see [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue) and [NPC dialogue (catalogue)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-dialogue). For how a body is drawn, see [creature sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Creature-sprites).

War units, ManaStone, Dummy, and Crops are [event actors](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event).

## How to read a row

| Column | What it is |
| --- | --- |
| Type | Appearance number. The three Guards share **21** |
| Side | **0** Neutral, **1** Aresden, **2** Elvine |
| Limit | Action limit. **2** stands and will not die. **6** street wander. **0** can fight |
| Opens | Service owner |

All **13** have Chat **1**. They open Talk or a service button. Hunt rows are Chat **0**.

## Civic counters

One body per listed hall. Farm rooms use the same stand tile as the city room. Churches have **no** marker.

| Name | Type | Side | Limit | Also called | Opens |
| --- | ---: | --- | ---: | --- | --- |
| `ShopKeeper-W` | 15 | Neutral | **2** | shopkeeper | [Shop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper) |
| `Gandlf` | 19 | Neutral | **2** | Gandalf | [Wizard tower](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wizard-tower) |
| `Howard` | 20 | Neutral | **2** | banker | [Banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks) |
| `Tom` | 24 | Neutral | **2** | blacksmith | [Blacksmith](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith) |
| `William` | 25 | Neutral | **2** | Cityhall Officer | [City hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall) |
| `Kennedy` | 26 | Neutral | **2** | guild officer | [Guild](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Guild-services) |
| `Gail` | 90 | Neutral | **2** | command officer | [Command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall) |

Map load plants them. They do not refill ([creature spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-spawns)).

## Guards

Type **21**. They stand in street boxes, not a hall. Talk is [guard dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue). Combat is [guard protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-protection).

| Name | Side | Limit | Where |
| --- | --- | ---: | --- |
| `Guard-Aresden` | Aresden | **0** | `aresden` street boxes. Crime marker on your tile |
| `Guard-Elvine` | Elvine | **0** | `elvine` street boxes. Crime marker on your tile |
| `Guard-Neutral` | Neutral | **0** | `default` farm-road exits. Crime marker on your tile |

Magic level is **−10**. They still cast a short Lightning list ([creature magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-magic)).

## Town folk

Street wanderers. Action limit **6**. Talk titles only. No shop button.

| Name | Type | Side | Maps |
| --- | ---: | --- | --- |
| `McGaffin` | 67 | Neutral | `aresden`, `elvine` |
| `Perry` | 68 | Neutral | `aresden`, `elvine` |
| `Devlin` | 69 | Neutral | `aresden`, `elvine` |

## A–Z

Devlin, Gail, Gandlf, Guard-Aresden, Guard-Elvine, Guard-Neutral, Howard, Kennedy, McGaffin, Perry, ShopKeeper-W, Tom, William.

**13** resident names.
