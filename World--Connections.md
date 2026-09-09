# Map connection graph

This is every **inter-map** route on the Helbreath set: painted doors, target lists, Recall, tickets, and event jumps. Tile coordinates, start squares, and same-map stairs are [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). For structured edges, see [teleport routes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleport-routes). Target-first lookup is [find a teleport route](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-teleport).

How a door feels is [map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions). Travel between regions can show a [connecting screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel).

## How to read a row

| Kind | What it is |
| --- | --- |
| Painted | Walk onto a teleport tile. Both directions are listed only if both maps have a door |
| Target list | William or Gail menu. Fee and gates on [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists) |
| Recall | Spell or **RecallScroll**. Target by city and level |
| Ticket | Double-click an icon |
| Forced / event | The world sends you. You do not pick the target |

Same-map warps (`dglv2` to another `dglv2` tile) are omitted.

## Recall, target lists, and tickets

These are not painted tiles.

| From | To | Kind | Condition |
| --- | --- | --- | --- |
| Anywhere (traveler) | `default` | Recall / forced home | No city |
| Anywhere (Aresden, level ≤ **80**) | `arefarm` | Recall / forced home | Not enemy-city `elvine…` map |
| Anywhere (Aresden, level ≥ **81**) | `aresden` | Recall / forced home | Same enemy-town refuse |
| Anywhere (Elvine, level ≤ **80**) | `elvfarm` | Recall / forced home | Not enemy-city `aresden…` map |
| Anywhere (Elvine, level ≥ **81**) | `elvine` | Recall / forced home | Same enemy-town refuse |
| `cityhall_1` / `cityhall_2` | `dglv2` | Target list | Citizen, PK **0**, Crusade off, level **40+**, **5000** Gold. Hunters omitted. [Map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports) |
| `cityhall_1` / `cityhall_2` | `middleland` | Target list | Own hall. **0** Gold. Same hunter / traveler / criminal refuse |
| `cityhall_1` / `cityhall_2` | `BtField` | Target list | Own hall. **0** Gold. Same hunter / traveler / criminal refuse |
| `CmdHall_1` / `CmdHall_2` | `BtField` or `HRampart` | Gail teleport | Heldenian or City War on. Arrival tile by city / winner |
| Any map except `bisle` | `bisle` | **BleedingIslandTicket** | Spent first. Enemy-city `aresden…` / `elvine…` then silent refuse |
| Holding a live **ArenaTicket** | `fightzone1`–`8` | Ticket | Booking window. `fightzone9` is not on the hall menu |
| Crusade rear-invasion Accept | `huntzone1` (Aresden) or `huntzone2` (Elvine) | Event jump | Assign-type **1**. Other city’s first hunt field |
| City PK / enemy-city death | `arejail` / `elvjail` | Penalty / restart | [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties); [restart](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart) |
| Jail after the lock | Home table | Forced recall | Up to **5** minutes |
| Fight zone near window end | Home table | Forced recall | About **2** minutes before close |
| Open Apocalypse gate | Otherworld route | Event gate | [Event realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Event-realms#apocalypse) |

Enemy-town Recall stays silent on the other city’s `aresden…` / `elvine…` **city** maps. The other farm still works.

## Painted doors by family

Each row is one directed edge: this map → that map.

### Neutral

| From | To |
| --- | --- |
| `default` | `arefarm`, `elvfarm` |

`bisle` and `fightzone1`–`9` have **no** painted exit. Leave by Recall, ticket rules, or forced home.

### Aresden

| From | To |
| --- | --- |
| `aresden` | `arefarm`, `aresdend1`, `arewrhus`, `bsmith_1`, `cath_1`, `cityhall_1`, `CmdHall_1`, `gldhall_1`, `gshop_1`, `huntzone2`, `middleland`, `wrhus_1`, `wzdtwr_1` |
| `arefarm` | `2ndmiddle`, `arebrk11`, `aresden`, `bsmith_1f`, `gshop_1f`, `middled1n`, `wrhus_1f` |
| `aresdend1` | `aresden`, `dglv2`, `huntzone2` |
| `cityhall_1`, `gshop_1`, `wrhus_1`, `arewrhus`, `bsmith_1`, `cath_1`, `gldhall_1`, `wzdtwr_1`, `CmdHall_1`, `resurr1` | `aresden` |
| `gshop_1f`, `wrhus_1f`, `bsmith_1f` | `arefarm` |
| `arebrk11` | `arebrk12`, `arebrk21`, `aresden` |
| `arebrk12` | `arebrk11` |
| `arebrk21` | `arebrk11`, `arebrk22` |
| `arebrk22` | `arebrk21` |

`arejail` has no painted door. Leave by forced recall.

### Elvine

| From | To |
| --- | --- |
| `elvine` | `bsmith_2`, `cath_2`, `cityhall_2`, `CmdHall_2`, `elvfarm`, `elvined1`, `elvwrhus`, `gldhall_2`, `gshop_2`, `huntzone1`, `middleland`, `wrhus_2`, `wzdtwr_2` |
| `elvfarm` | `2ndmiddle`, `bsmith_2f`, `elvbrk12`, `elvine`, `gshop_2f`, `wrhus_2f` |
| `elvined1` | `dglv2`, `elvine`, `huntzone1` |
| `cityhall_2`, `gshop_2`, `wrhus_2`, `elvwrhus`, `bsmith_2`, `cath_2`, `gldhall_2`, `wzdtwr_2`, `CmdHall_2`, `resurr2` | `elvine` |
| `gshop_2f`, `wrhus_2f`, `bsmith_2f` | `elvfarm` |
| `elvbrk11` | `elvbrk12`, `elvbrk21`, `elvine` |
| `elvbrk12` | `elvbrk11` |
| `elvbrk21` | `elvbrk11`, `elvbrk22` |
| `elvbrk22` | `elvbrk21` |

`elvjail` has no painted door. Elvine Farm doors the **12** barracks, not `elvbrk11`.

### Middleland and hunt fields

| From | To |
| --- | --- |
| `middleland` | `aresden`, `elvine`, `icebound`, `middled1x`, `toh1` |
| `2ndmiddle` | `arefarm`, `elvfarm` |
| `middled1x` | `middleland` |
| `middled1n` | `aresden`, `elvine` |
| `huntzone2` | `aresden`, `aresdend1`, `areuni`, `huntzone4` |
| `huntzone4` | `huntzone2` |
| `areuni` | `huntzone2` |
| `huntzone1` | `elvine`, `elvined1`, `elvuni`, `huntzone3` |
| `huntzone3` | `huntzone1` |
| `elvuni` | `huntzone1` |

### Paid dungeon and Tower

| From | To |
| --- | --- |
| `dglv2` | `aresdend1`, `elvined1`, `dglv3` |
| `dglv3` | `dglv2`, `dglv4` |
| `dglv4` | `dglv3` |
| `toh1` | `middleland`, `toh2` |
| `toh2` | `toh1`, `toh3` |
| `toh3` | `toh2` |

### Event maps

| From | To |
| --- | --- |
| `icebound` | `middleland` |
| `druncncity` | `inferniaA`, `inferniaB` |
| `inferniaA` | `inferniaB` |
| `inferniaB` | `inferniaA` |
| `maze` | `procella` |
| `procella` | `inferniaB` |
| `HRampart` | `GodH` |
| `GodH` | `HRampart` |

`abaddon` and `BtField` have no painted exit. `abaddon` / `maze` / `procella` refuse Recall while Apocalypse rules say so.

## Maps with no painted exit

| Map | How you leave |
| --- | --- |
| `bisle` | Recall or another target |
| `fightzone1`–`9` | Recall or forced home |
| `arejail` / `elvjail` | Forced recall after the lock |
| `BtField` | Recall / Heldenian end / Gail teleports elsewhere |
| `abaddon` | Event pull or a later target. Recall refused in the game |

## Shard crossings

On the nine-server split, a painted door between families is a [server change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes):

- Neutral `default` → either farm
- City streets ↔ Middleland, hunt fields, city dungeon (city dungeon stays on the city family)
- City dungeon ↔ `dglv2` (Dungeon family)
- Middleland ↔ Tower / Icebound (ToH / Apocalypse)
- Farm ↔ `2ndmiddle` / `middled1n` (Middleland family)
