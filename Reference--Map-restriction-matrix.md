# Map restriction matrix

Map categories determine which activities are permitted and which travel or combat restrictions apply.

Ordinary play is your city street, farm, or civic interior: walk, Recall, William teleports, ordinary targets, ordinary items.

A painted wall is not this table.

## Class × rule

| Class | Enter / stay | Recall | Teleport | Combat | Extra |
| --- | --- | --- | --- | --- | --- |
| Home street / farm / civic | Free | Works | William / doors | City and PK rules | Howard, shops, halls |
| Enemy **city** street | Stay timer, then forced home | Silent | Doors still walk | Hostile | Not a hometown |
| Enemy farm / civic | Almost immediate forced home | Farm still allows Recall | Doors | Hostile | Halls are not yours |
| `default` | New characters | Ordinary | Farm doors | Ordinary | Upper **20**. Traveler grind cap |
| Barracks `*brk*` | Upper **50** dump | Ordinary | Doors | Ordinary | No hunt clock |
| Hunt `huntzone1`–`2` | Level **20** dump | Ordinary | Hunt doors | Ordinary | City hunt field |
| Hunt `huntzone3`–`4` | Level **30**. Hunter pull | Ordinary | Doors | Ordinary | Civilian forced home, Crusade off |
| Middleland / `2ndmiddle` / `middle…` dungeons | Level / upper dumps. Hunter pull | Ordinary | Doors | Contested. `middleland` file `pk-mode = 0` | `2ndmiddle` upper **120** |
| Paid / stair dungeon `dglv2`–`4` | Level **40** / **50** / **60** | Ordinary | William `dglv2`; stairs | Ordinary | Gold teleport to `dglv2` |
| City dungeon `*d1` | Level **20**. Hunter pull | Ordinary | Doors | Ordinary |  |
| ToH `toh3` | Level **180** | Ordinary | Stairs | Ordinary | `toh1` / `toh2` have no floor in the item listing |
| Jail | Lock, then forced home | Locked | No civic teleport | Ordinary | [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) |
| Fight zone / `bisle` (`type = 1`) | Ticket / book | Forced home ~**2** min before the window ends | Ticket target | Arena rules | Clothing / necklace death on `fightzone1` PvP |
| Icebound | Level **20** | Ordinary | Middleland door | Ordinary | Fixed snow |
| Heldenian trio | Level **1** floor. Closed target refuse | Mode rules | Gail | Target refused while closed | Event page owns the fight |
| Apocalypse route | Open-gate tiles | Refused on Maze / Procella / Abaddon | Dynamic gates | Wipe / thunder | Login can pull to `druncncity` |

## Shared dumps

Helbreath sends you home at once if you are below **level-limit** or at/above **upper-level-limit**.

| Rule | Who | Result |
| --- | --- | --- |
| Hunter on a hunter-pull map, Crusade off | Civilian | Immediate forced home |
| Mineral / city-flag tile | Anyone | Tile closed until the object is gone |
| Safe / no-attack pad | Anyone | Target injury refused |
| Dead | Anyone | No use / wear. Restart is a same-game server jump |

Logout is not a map-class ban on ordinary maps. Fight-zone and jail clocks can still dump you before you leave.

Followers use the same walk and target rules as you. A locked tile or a closed gate stops them too.

## Related reading

[map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions) · [map safe zones](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-safe-zones) · [event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)
