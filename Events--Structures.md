# Event structures

This is the **life** of a war marker. For names, types, and Hit Dice, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For soldiers, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-war). For who may place, see [guild participation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Guild) and [Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor). For the Crusade marker catalogue, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). For kind of work, see [event objective kinds](https://github.com/play-helbreath/play-helbreath/wiki/Events--Objectives). For compared totals, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring). For what the ground gains, see [event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations).

## Lifecycle

| Step | What happens |
| --- | --- |
| Create | Initial structures appear at mode start, or a constructor / plant spends |
| Place | Towers stay within **10** tiles of the guild mark. Flags target a legal tile |
| Own | Side **1** / **2**, or **0** for ManaStone |
| Use | Collectors take mana ([Crusade collected mana](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-mana)). A filled GMG fires. Gates block. Flags weight or end |
| Defend | Same-side players cannot wreck ESG / GMG. Halls take meteor HP only |
| Destroy | A marker’s Hit Dice hits **0**, or a hall footprint hits **0** |
| Remove | Mode end deletes Crusade structures ([event cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Cleanup)). Heldenian ordinary end often leaves towers; next start wipes ([Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup)). Crusade zeros construct. Heldenian does not ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)) |

Towers and gates are occupancy bodies ([occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy)). They are **not** [dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects). Planted occupy poles **are**.

## How one appears

| Kind | How it appears |
| --- | --- |
| Stock Crusade ESG / GMG / ManaStone | Placed when Crusade begins |
| Constructor towers **36–39** | Duty **2**, near the construct mark, cost **0** in the game |
| Heldenian `CT` / `AGC` | Type **1** start. **92** `BtField` pads |
| Heldenian gates | Type **2** start on `HRampart` (`gate-a` / `gate-e`) |
| City War gates | Intended `gate-n`. The game has no live name |
| Occupy pole | Target-use **AresdenFlag** / **ElvineFlag** ([Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags)) |
| Strike hall | Always there. Meteor HP starts at **13** |

A constructor finish in the game uses a pickaxe. The live constructor UI does not use kit items. No catalogue row here has that kit effect.

## What you can do to one

Commanders see every Crusade marker. Other players see ManaStone as that type.

Same-side and traveler swings do not drop ESG / GMG. Enemy swings can. Constructor towers are ordinary targets.

Civic halls have **no** NPC. They take meteor damage only. A surviving hit can leave `fire2` for about **50** minutes.

Heldenian gates are type **91**. A closed fight refuses targets on those maps.

## What ends one

| Structure | End |
| --- | --- |
| Crusade building | Hit Dice **0**, or mode end (**3** s linger) |
| Strike hall | Footprint **0**. That hall stops |
| Heldenian tower | Hit Dice **0**. Type **1** can end the war |
| Heldenian gate | Hit Dice **0**, or mode cleanup (linger **0** is possible) |
| Occupy pole | Heldenian end clears fortress poles. Bag flags stay |
| Energy Sphere | A score deletes the ball. It is not a marker |

Destroying the enemy GMG stops further meteors. It does **not** win Crusade.

## What is not a structure

| Thing | Details |
| --- | --- |
| LWB / GHK / TK / BG / CP | [War units](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-war) |
| `Crops`, `Dummy` | [Event actors](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event) |
| Fire-Field tiles | [Fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields) |
| Civic doors | [Map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings) |

Apocalypse adds **no** extra construct name.
