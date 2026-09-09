# Teleporters

A teleporter is a **service** that moves you without a painted stair. For lands and William rows, see [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports). For how the hall click feels, see [teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services). For target-first lookup, see [find a teleport route](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-teleport).

## Providers

Only two bodies open a target list. Everything else is a ticket, a spell, or a forced jump.

| Who | Query | Button | Maps | Tile |
| --- | --- | --- | --- | --- |
| `William` | **Cityhall Officer** | **Offer** | `cityhall_1`, `cityhall_2` | **(45, 43)** |
| `Gail` | **Heldenian staff officer** | **Trade** | `CmdHall_1`, `CmdHall_2` | **(57, 50)** |

No farm hall. Shop, Tom, Howard, Kennedy, and Gandlf do not sell a target.

**Talk** never opens a list.

## William

The city-hall list has **6** destinations. Each city lists three targets. Aresden never lists Elvine lands.

| Target | Gold | Level | Side |
| --- | ---: | --- | --- |
| `dglv2` | **5000** | **40–299** | Own city |
| `middleland` | **0** | **1–299** | Own city |
| `BtField` | **0** | **1–299** | Own city |

The Offer line is already grey unless you are a citizen, PK-Count is **0**, and Crusade is off. Hunters and travelers are omitted from every row.

A leftover **1** after the criminal flag is **not** read.

For lands, see [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports). For gold leave, see [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport). For row filters, see [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists).

## Gail

Gail offers a separate event destination list. Cost is always **0**. The server responds only while Heldenian or City War is on, you are side **1** or **2**, and you are not a hunter.

| Mode | Target |
| --- | --- |
| Heldenian Battle Field | `BtField` |
| Heldenian Rampart, or City War | `HRampart` |

For lands, see [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports). For other Gail lines, see [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall).

## Other movers

These are not hall rows.

| Kind | Target | Gate | Details |
| --- | --- | --- | --- |
| **Recall** spell / **RecallScroll** | Home table | Mana **15** or the scroll | [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) |
| Forced home | Home table | Timer or map rule | [Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |
| **BleedingIslandTicket** | `bisle` start | Spent first | [Special activities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-activities) |
| **ArenaTicket** | `fightzone1`–`8` start | Live booking | [Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) |
| Crusade assign-type **1** Accept | `huntzone1` or `huntzone2` start | William quest | [Quest accept](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept) |
| City PK / enemy-city death | `arejail` / `elvjail` | Penalty | [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) |
| Apocalypse gate / login pull | `maze`, `abaddon`, `druncncity` | Event | [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |
| Crusade guild marker | Commander tile on `middleland` | Not from `middleland` | [Guild locations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-locations) |

Home table: traveler → `default`. Aresden level **≤ 80** → `arefarm`; **≥ 81** → `aresden`. Elvine the same on `elvfarm` / `elvine`.

`fightzone9` is hosted and is **not** on a target list.

Painted stairs are not this page ([map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits)).

## Arrival

A yellow hall row is the confirm. There is no second Yes. Landing is a [map transition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions).

William takes Gold **before** the jump. A refused click never takes Gold. An accepted fee is not refunded if the target then fails.

Gail’s yellow row is free.
