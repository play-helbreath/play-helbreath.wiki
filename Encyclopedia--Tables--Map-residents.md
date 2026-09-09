# Map residents

This is the **map → resident** index: who can stand on each hosted map. For tiles, see [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs) and [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns). For structures, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For soldiers, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units). For identity, see [maps](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Maps) (**79** names).

## How to read a row

| Column | Meaning |
| --- | --- |
| Civic | Hall marker (ShopKeeper, Tom, Howard, William, Kennedy, Gail, Gandlf) |
| Street | Guard box or town folk |
| Hunt | Spot box or random table |
| Event | Mode marker or soldier |

A map can have more than one family. **None** means no live resident in the game.

## Every family

| Maps | Civic | Street | Hunt | Event |
| --- | --- | --- | --- | --- |
| `gshop_*` | ShopKeeper-W | — | — | — |
| `bsmith_*` | Tom | — | — | — |
| `wrhus_*` / `arewrhus` / `elvwrhus` | Howard | — | — | — |
| `cityhall_*` | William | — | — | — |
| `gldhall_*` | Kennedy | — | — | — |
| `CmdHall_*` | Gail | — | — | — |
| `wzdtwr_*` | Gandlf | — | — | — |
| `aresden` / `elvine` | — | Guards, folk | Street boxes | Crusade stock ESG / GMG / strike halls |
| `arefarm` / `elvfarm` | — | — | Farm boxes | Crops |
| `default` | — | Guard-Neutral | — | — |
| `arebrk*` / `elvbrk*` | — | — | Dummy boxes | — |
| `cath_*` / `arejail` / `elvjail` / `resurr*` | — | — | — | — |
| Hunt fields / unicorn / Toh / city dungeons / `dglv*` / `middled1*` / `2ndmiddle` / `middleland` | — | — | Spots and/or random | Middleland ManaStone |
| `BtField` | — | — | Random **20** | **92** CT / AGC pads |
| `HRampart` / `GodH` | — | — | — | Gates / winning zone |
| `fightzone1`–`9` / `bisle` | — | — | — | — |
| Apocalypse route | — | — | Extra boxes; Abaddon mark | Gates, wipe |

Crime Guards can appear on `aresden` / `elvine` / `default` after an attack ([map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs)).

Summoned followers and tames are not map residents ([creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-summons)).
