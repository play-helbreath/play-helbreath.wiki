# Map teleports

This is every target that is not a painted stair. Walk-on doors are [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). For structured edges, see [teleport routes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleport-routes). Target-first lookup is [find a teleport route](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-teleport). Who opens a list is [teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters). How a row is filtered is [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists).

## Origins

Only four interiors open a target list.

| Hall | Who | Query |
| --- | --- | --- |
| `cityhall_1` | William | **Teleporting to dungeon level 2.** |
| `cityhall_2` | William | same line |
| `CmdHall_1` | Gail | **Teleport to Battle Field** |
| `CmdHall_2` | Gail | same line |

No farm hall, shop, smith, warehouse, tower, or guild body sells a target. For stairs from those maps, see [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

## William rows

The active city-hall list contains six destinations, three for each city. The requirements in the table below govern that list.

Filter is **min ≤ level < max**. Hunter, traveler, and criminal flags are **0** on every World row. A leftover **1** after the criminal flag on the free rows is not read.

William’s Offer line is already grey unless you are a citizen, PK-Count is **0**, and Crusade is off. A criminal never opens this list.

| # | From | Target | Land | Gold | Level | Side |
| --- | --- | --- | --- | ---: | --- | --- |
| **1** | `cityhall_1` | `dglv2` | **(263, 258)** | **5000** | **40–299** | Aresden |
| **2** | `cityhall_2` | `dglv2` | **(209, 258)** | **5000** | **40–299** | Elvine |
| **3** | `cityhall_1` | `middleland` | **(524, 524)** | **0** | **1–299** | Aresden |
| **4** | `cityhall_2` | `middleland` | **(392, 218)** | **0** | **1–299** | Elvine |
| **5** | `cityhall_1` | `BtField` | **(68, 225)** | **0** | **1–299** | Aresden |
| **6** | `cityhall_2` | `BtField` | **(202, 70)** | **0** | **1–299** | Elvine |

Aresden William never lists Elvine targets. Elvine William never lists Aresden targets. Travelers and hunters are omitted from every row.

`middleland` is **524×524**. Aresden’s land **(524, 524)** is the target-file tile, not a second start list.

A yellow row with a cost takes Gold before the jump ([charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport)).

## Gail teleports

Gail offers a separate event destination list. Cost is always **0**. The server responds only while Heldenian or City War is on, you are side **1** or **2**, and you are not a hunter.

| Mode | Target | Aresden land | Elvine land |
| --- | --- | --- | --- |
| Heldenian Battle Field | `BtField` | **(68, 225)** | **(202, 70)** |
| Heldenian Rampart, or City War | `HRampart` | winner **(81, 42)**; other city **(156, 153)** | same pair |

The click is [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall).

## Tickets, Recall, and forced jumps

These are not hall rows. For landing squares, see [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

| Kind | Target | Details |
| --- | --- | --- |
| Recall / forced home | `default`, `arefarm`, `aresden`, `elvfarm`, `elvine` | [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) |
| **BleedingIslandTicket** | `bisle` start | [special activities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-activities) |
| **ArenaTicket** | `fightzone1`–`8` start | [fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) |
| Crusade assign-type **1** Accept | `huntzone1` or `huntzone2` start | [quest accept](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept) |
| City PK / enemy-city death | `arejail` / `elvjail` | [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) |
| Apocalypse gate / login pull | `maze`, `abaddon`, `druncncity` | [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |
| Crusade guild marker | a commander tile on `middleland` | [guild locations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-locations) |

The guild marker is separate from city-hall destinations. Fighters cannot start that jump from `middleland`.

## Target maps

Maps a hall, ticket, or forced jump can send you to. Painted-only maps are omitted.

| Target | How you get there |
| --- | --- |
| `dglv2` | William, **5000** |
| `middleland` | William, **0** |
| `BtField` | William **0**, or Gail while Heldenian |
| `HRampart` | Gail after a winner, or City War |
| `bisle` | Bleeding Island ticket |
| `fightzone1`–`8` | Arena ticket |
| `default` / farms / city streets | Recall table |
| `huntzone1` / `huntzone2` | Crusade Accept |
| `arejail` / `elvjail` | PK / enemy-city death |
| `maze` / `abaddon` / `druncncity` | Apocalypse |

The other hosted maps are not menu targets. You walk a door, or you do not go.
