# Map restrictions

This is the access-rule catalogue for every hosted Helbreath map (**79**). Walls are [map walkability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-walkability). No-attack pads are [map safe zones](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-safe-zones). Event journeys stay on the atlas pages. Ownership is [map event roles](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-event-roles).

A restriction here is a rule that can refuse a stay, a target, a Recall, or a door. It is not a painted wall.

## Rules that are not one map file

These fire from who you are, the town label, or a mode. They are not a per-map `level-limit` line.

| Rule | Where | Who it hits | What happens |
| --- | --- | --- | --- |
| Enemy-city street | Other city’s `aresden…` / `elvine…` **city** maps | Citizen of the other city | Recall stays silent. A stay timer then [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |
| Enemy farm or building | Wrong-city farm or civic interior | Other-city citizen | Almost immediate forced home |
| Civilian on a hunter-pull map | `middle…`, `2ndmiddle`, city dungeons, `huntzone3` / `huntzone4` | Hunter, Crusade off | Immediate forced home |
| Jail lock | `arejail` / `elvjail` | Anyone sent there | Locked, then forced home. [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) |
| Fight-zone clock | `fightzone1`–`9` | Anyone still inside | Forced home about **2** minutes before the window ends |
| Crusade locked-map | Maps the mode locks | Anyone who targets or doors | Can dump you back onto the locked map |
| Heldenian closed | `BtField`, `HRampart`, `GodH` | Anyone targeting a player | Target refused while the fight is not open. [Hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility) |
| Apocalypse wipe / gate | Infernia, Procella, Maze, Abaddon | Anyone on a wipe map or an open gate | Force-recall or a target **−1, −1** gate. [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Apocalypse) |
| Mineral / flag lock | A vein or city-flag tile | Anyone stepping there | Tile closed until the object is gone. [Walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) |

Town labels are [faction territories](https://github.com/play-helbreath/play-helbreath/wiki/World--Faction-territories). The other city’s **farm** still allows Recall.

## File-stated limits

These numbers live on the map-info file. A blank cell means that key is absent. Helbreath dumps you home at once if you are below **level-limit** or at/above **upper-level-limit** ([forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall)). The character lid is [level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits).

`type = 1` is the fight-zone / Bleeding Island class in the game: booked arenas or the ticket island, not a town street.

| Map | Level | Upper | Extra |
| --- | --- | --- | --- |
| `default` | — | **20** | Starting field cap |
| `aresdend1` | **20** | — | City dungeon. Hunter pull |
| `elvined1` | **20** | — | City dungeon. Hunter pull |
| `arebrk11`–`22` | — | **50** | Barracks |
| `elvbrk11`–`22` | — | **50** | Barracks |
| `huntzone1` | **20** | — | Elvine hunt door |
| `huntzone2` | **20** | — | Aresden hunt door |
| `huntzone3` | **30** | — | Hunter pull |
| `huntzone4` | **30** | — | Hunter pull |
| `middleland` | **20** | — | Contested field. File also sets `pk-mode = 0` |
| `2ndmiddle` | — | **120** | Farm crossing. Hunter pull |
| `middled1n` | **30** | **100** | Underground crossing. Hunter pull |
| `middled1x` | — | — | Field dungeon. Hunter pull (`middle…` name) |
| `dglv2` | **40** | — | Paid floor. William teleport |
| `dglv3` | **50** | — | Stair from `dglv2` |
| `dglv4` | **60** | — | Stair from `dglv3` |
| `toh3` | **180** | — | Top floor. `toh1` / `toh2` have no floor in this file |
| `icebound` | **20** | — | Middleland door |
| `bisle` | — | — | `type = 1`. Ticket island |
| `fightzone1`–`9` | — | — | `type = 1`. Ticket arenas |
| `BtField` | **1** | — | Heldenian map. Target refuse when closed |
| `HRampart` | **1** | — | Heldenian map. Same target refuse |
| `GodH` | **1** | — | Heldenian map. Same target refuse |
| `druncncity` | — | — | Apocalypse map. Login pull here |
| `inferniaA` | — | — | Apocalypse map. Open gate to `maze` |
| `inferniaB` | — | — | Apocalypse map. Open gate to `maze` |
| `maze` | — | — | Apocalypse map. Recall refused |
| `procella` | — | — | Apocalypse map. Recall refused. Open gate to `abaddon` |
| `abaddon` | — | — | Apocalypse map. Recall refused |

Event-gate tiles are on [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). They do not walk while the gate is closed.

## Maps with no extra file limit

These have no `level-limit`, `upper-level-limit`, `type`, event-map flag, or Recall-refuse key. City labels still apply the enemy-town row above.

Street and farm: `aresden`, `arefarm`, `elvine`, `elvfarm`.

Civic interiors: both halls, shops, smiths, warehouses, cathedrals, guild halls, wizard towers, command halls, and `resurr1` / `resurr2`.

Jails: `arejail`, `elvjail` (lock clock, no level file).

Unicorn fields: `areuni`, `elvuni`.

Other: `toh1`, `toh2`.
