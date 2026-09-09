# Item drops on death

The [death pose](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution) can also empty a bag slot. This page is which deaths throw a pile, which slots are in the pool, and how many times the world tries. For the ordered try table, see [Death-drop rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Death-drop-rules). Restart target is [Restart after death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart). A caster’s offer is [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection).

## Who never drops

| Who / where | Bag |
| --- | --- |
| [Traveler](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation) | Stays. Warehouse stays too |
| Innocent citizen killed by the same city or a traveler | Stays. The killer takes [PK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-credit) |
| Self, field, or thunder (no player / NPC killer) | Stays ([Thunder floor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-thunder)) |
| [Fight zone](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) and other **no-penalty** maps | Stays. Dying pose only |
| [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) | Stays. [PK-Count](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) can still fall |
| Heldenian or city-war map while that event is on | Stays |

Howard’s warehouse is never in the pool. Bank first if you cannot afford a field death.

## Who does drop

A **citizen** on an ordinary map. How many tries, and what the pool is, depend on the killer and on your [PK-Count](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties). Under level **80**, one try is removed (never below **1**).

| Your standing | Killer | Pool | Tries (≥ 80) | Tries (< 80) |
| --- | --- | --- | --- | --- |
| Innocent | Other-city player | Any bag or worn piece | **2** | **1** |
| Innocent | Creature | Any bag or worn piece | **1** | **1** |
| PK-Count **1–3** | Player or creature | Any bag or worn piece | **3** | **2** |
| PK-Count **4–11** | Player or creature | Any bag or worn piece | **6** | **5** |
| PK-Count **12+** | Player or creature | Any bag or worn piece | **12** | **11** |

The game does **not** define the consume/eat-only flag. An innocent other-city death can throw a weapon or armor. Some other the clients keep only Gold / potions / food on that row.

A comment says summoned creatures should skip the monster-death drop. The game still runs the creature row for every NPC kill.

## How a piece is chosen

Each try rebuilds the pool, then picks **one** slot at random.

That try does **not** drop if:

| Reason | What stays |
| --- | --- |
| The piece is bound to you (city cloak and other ID-stamped gear) | That slot |
| It is a [special-ability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities) piece and the killer did not land an attack special ability | That slot |
| You have a **Lucky** effect and the 1-in-10 skip hits | That slot |

A skipped try is spent. The world does not pick a replacement on that try. An empty pool ends the rest.

A worn piece that does drop is unequipped, then placed. A consume stack that does drop leaves the whole count.

## Zemstone of Sacrifice

If you hold **ZemstoneofSacrifice**, the random table does not run. The stone itself drops, and it loses one charge. Other bag slots stay. A last charge is consumed and does not land as a pile.

## Where it lands

The pile appears on the death tile. Nearby figures see the drop. Anyone who can [pick it up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up) may. Unused piles age out after two minutes ([ground-item expiry](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ground-item-expiry)).

Helbreath can stack more than one sprite on a tile.
