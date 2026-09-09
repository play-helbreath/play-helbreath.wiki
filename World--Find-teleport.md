# Find a teleport route

This is target-first travel. For walk-on tiles, see [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). Target *names* without tiles are the [map connection graph](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections). Who opens a list is [teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters). For structured edges, see [teleport routes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleport-routes).

## I want to go to…

| Target | How | From | Gate |
| --- | --- | --- | --- |
| `dglv2` | William | `cityhall_1` / `cityhall_2` | **5000** Gold, level **40–299**, citizen, PK **0**, Crusade off. Hunters omitted |
| `middleland` | William, or a city-street door | Own hall, or `aresden` / `elvine` | Hall: **0** Gold, same refuse. Door: walk |
| `BtField` | William, or Gail | Own city hall, or command hall | William **0**, same refuse. Gail: Heldenian or City War, combatant, not hunter |
| `HRampart` | Gail, or the `GodH` door | Command hall, or `GodH` | After a winner, or City War. Lands: winner **(81, 42)**; other city **(156, 153)** |
| Home farm / city / `default` | Recall or forced home | Anywhere the table allows | Traveler → `default`. Aresden ≤ **80** → `arefarm`; ≥ **81** → `aresden`. Elvine same on `elvfarm` / `elvine`. Enemy-city street refuses |
| `bisle` | **BleedingIslandTicket** | Any map except `bisle` | Spent first. Enemy-city street then silent refuse |
| `fightzone1`–`8` | **ArenaTicket** | Holding a live ticket | Booking window. Target **−1, −1** (start tile) |
| `fightzone9` | Not a target list | — | Additional arena. Not on the hall menu |
| `huntzone1` / `huntzone2` | Crusade Accept, or a painted hunt door | Assign-type **1**, or city / dungeon / uni | Accept lands on the *other* city’s first hunt field |
| `arejail` / `elvjail` | Penalty | City PK / enemy-city death | No painted door out. Forced recall after the lock |
| `maze` / `abaddon` / `druncncity` | Apocalypse gate or login pull | Infernia / `procella`, or re-init | [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |
| Any civic interior, farm shop, barracks, hunt, Toh, Icebound | Walk a painted door | Neighbour map | [Connections](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections) |

For landing squares and William lands, see [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports) and [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits).

## Origin first

| From | Target | Kind |
| --- | --- | --- |
| `cityhall_1` William | `dglv2` **(263, 258)**, `middleland` **(524, 524)**, `BtField` **(68, 225)** | Target list |
| `cityhall_2` William | `dglv2` **(209, 258)**, `middleland` **(392, 218)**, `BtField` **(202, 70)** | Target list |
| `CmdHall_1` / `CmdHall_2` Gail | `BtField` or `HRampart` | Target list while Heldenian / City War |
| Anywhere (Recall table) | `default`, `arefarm`, `aresden`, `elvfarm`, `elvine` | Recall / forced home |
| Ticket icon | `bisle` or `fightzone1`–`8` | Double-click |
| Jail after the lock | Home table | Forced recall, up to **5** minutes |
| Fight zone near window end | Home table | Forced recall, about **2** minutes before close |

Aresden William never lists Elvine targets. Elvine William never lists Aresden targets. Travelers are omitted from every William row.

A leftover **1** after the criminal flag on the free World rows is **not** a criminal allow. Play reads hunter / traveler / criminal as **0**.

## Maps you cannot walk out of

| Map | Leave by |
| --- | --- |
| `bisle` | Recall or another target |
| `fightzone1`–`9` | Recall or forced home |
| `arejail` / `elvjail` | Forced recall after the lock |
| `BtField` | Recall, Heldenian end, or Gail teleports elsewhere |
| `abaddon` | Event pull or a later target. Recall refused in the game |

`middled1n` stairs land on the **city streets**, not the farms. The farm entrance is one way in.
