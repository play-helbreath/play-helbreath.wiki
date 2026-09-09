# Event objectives

This is the **event → objective** index: what each mode asks you to do, and what ends it. For maps, see [event maps](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-maps). For structures, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For bag flags and scrolls, see [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items). For journeys, see [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README). For the Crusade event, see [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade). For shared kinds, see [event objective kinds](https://github.com/play-helbreath/play-helbreath/wiki/Events--Objectives). For compared totals, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring). For personal war credit, see [event contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Contribution). For what a win pays, see [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards). For who won and how you hear it, see [event victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Victory).

## Every mode

| Mode | Objective | Ends when |
| --- | --- | --- |
| Crusade | Charge ManaStone, fire the GMG, keep your halls | The other city’s four strike halls sit at **0** HP |
| Heldenian type **1** | Break the other city’s `CT` / `AGC` on `BtField` | Those towers are gone, or the clock / GM names a winner |
| Heldenian type **2** | Hold or take `GodH`. Attackers plant a flag | An attacking guild master plants on the fortress, or the last winner keeps it |
| Apocalypse | Walk the otherworld. Wipe Infernia / Procella | Killing **Abaddon** is announced. Not a city score ([Apocalypse completion](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-completion)) |
| City War | Fight on `HRampart`. Die less than the other city | Fewer citizen deaths win. Equal is a draw |
| Occupy Flag | Plant **AresdenFlag** / **ElvineFlag** | Not a scheduled clock. Middleland tiles weight the score |
| Energy Sphere | Push the ball into your city portal | Own marker **+5** contribution. Enemy marker **−10** |
| Fight zones | Book the arena and fight | No scoreboard. The booking is the activity |

Crusade and Apocalypse do not run at the same time. Heldenian is **one** type per start, not both in the same event.

William’s Crusade Talk rows (**41–42**) are Accept jumps, not this war ([quest objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-objectives)).

## Crusade

Pick a duty in city hall (**Change the part of total war.**): fighter, constructor, or commander ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)).

Constructors place towers near the guild mark. Commanders recall soldiers ([war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units)). For manaStone, ESG, and GMG, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For the four halls and the meteor footprints, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources).

A filled GMG calls a meteor on the enemy capital. Destroying the enemy GMG stops further strikes. It does **not** end the war. Help text says the war runs until one city wins. There is no stock time-limit win.

## Heldenian

The type is chosen when the mode starts.

| Type | Where | What you do |
| --- | --- | --- |
| **1** | `BtField` | Wipe the other city’s type-**87** / **89** structures |
| **2** | `HRampart` then `GodH` | Last winner defends. Attackers plant on the fortress ([Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags)) |

`GodH` names a winning zone at **(59, 72)**. On the game the auto-flag may sit at **(0, 0)** instead. Geography: [Heldenian realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian). For type **1**, see [Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield).

Gail **Hire a soldier** and **Taking Flags** are tools, not a second score ([command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall)).

## City War

Same Gail teleports as Heldenian type **2**. No duties, no ManaStone, no occupy win.

Citizen deaths on the Heldenian maps count. Travelers do not. Standing on `GodH` recalls you ([forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall)). There is no “last gate” or “capture the Rampart” end.

The game starts City War with no Rampart gates (`gate-n` is not a live name). The client has no City War notify cases, so the death count may stay invisible.

City War starts according to the server's arrangement. See [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules) and [City War](https://github.com/play-helbreath/play-helbreath/wiki/Events--City-war).

## Occupy Flag

Not a Gate-broadcast war. Gail **Taking Flags** sells the bag icon ([event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items)). A legal plant spends it.

Three Middleland tiles weight the score ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag); [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources); [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring)). In the game that walk is never called. Heldenian type **2** reuses the plant on `GodH`.

## Energy Sphere and arenas

The ball is [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere). Fight-zone structures shout the same goal-in lines and do **not** move contribution.

For booked arenas, see [fight zones](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zones). `fightzone9` is an additional arena outside the booking menu.
