# Post-event recall

This is **how you leave after the horn**. For ordinary stay timers, see [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall). For voluntary **Recall**, see [recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall). For what a mode blocks while it runs, see [event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions). For who won, see [event victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Victory). For leftover sweep, see [event cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Cleanup).

## Every mode

| Mode | Who is pulled | Delay | Target |
| --- | --- | --- | --- |
| Crusade end | Hunters still flagged on a war map. People inside a civic building | **Time has run out, you are forced to recall** | Home table |
| Crusade, still on | Travelers in Aresden or Elvine city | Almost immediate | Home table |
| Heldenian end | Anyone still on `BtField` / `HRampart` / `GodH` | Finale clock (**90** ticks after the close). Safe window is **5** min | Home table ([Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall)) |
| Heldenian **start** | Anyone already on those maps | Immediate | Home table ([Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall)) |
| City War | Anyone found on `GodH` | Immediate | Home table ([City War](https://github.com/play-helbreath/play-helbreath/wiki/Events--City-war)) |
| Apocalypse **start** | Occupants of Infernia / Procella | Immediate. **You are recalled by force, because the Apocalypse is started.** | Home table |
| Apocalypse **off** | Anyone still on an `ApocalypseMap` | Silent. No “time has run out” line | Home table ([Apocalypse forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-recall)) |
| Fight zones | Anyone still in the arena | About **2** min before the window ends | Home table |

Home table is farm, town, or `default` by side and level ([recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall)). Locked-map time can dump a successful pull back onto the locked map.



## What you keep

| State | After the pull |
| --- | --- |
| Crusade registration and war pile | Stay until the next convert tick ([event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards)) |
| Heldenian summon points | Stay. The next start overwrites them ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)) |
| Bag flags and leftover scrolls | Stay |
| Dead | The jump waits until you stand |
| Logout count | Does not cancel a tick already running |
| Offline | No pull. Login later still hits Crusade convert if the event registration matches |

A voluntary **Recall** during the war follows the ordinary map rules. `maze` / `procella` / `abaddon` still print **You can not recall in this map.** and spend the mana or the scroll.

## Crusade

Enemy-town minutes **pause** while Crusade is on, unless you are inside a building. After the end they tick again.

Hunters are **not** dumped from Middleland during the war. At the end, a hunter still flagged as war-location goes to **0** and is sent home.

## Heldenian

The close line comes first. Then a **5** minute safe window. Then the finale clock can send you home ([Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall)).

On the game the finale walk stops at the first empty client slot. A late login in a sparse list may never get that **90** tick. The next check that sees Heldenian off and you still on a Heldenian map can still dump you.

Occupy poles are stripped when that dump fires.
