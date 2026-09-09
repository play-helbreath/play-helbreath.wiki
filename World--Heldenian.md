# Heldenian realms

Heldenian is a scheduled fortress war on three maps. For when it turns on, see [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules). For who may target, see [Heldenian eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-eligibility). The click path is [Heldenian Gail](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-gail). This page is the ground: Gail, the Battle Field, the Rampart, and the fortress labelled **Gail**.

Index: [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#heldenian). Event routing: [event realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Event-realms#heldenian).

There is no shop or warehouse on these maps. Gail the staff officer stands in the city Command Hall, not inside `GodH`.

## Why you come here

Fight the other city on the Battle Field. After a winner, push the Rampart and the fortress. Hire soldiers and take flags at Gail ([Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags)). For who won, see [Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner).

## How you arrive

Walk a city **Command Hall** (`CmdHall_1` / `CmdHall_2`) and left-click **Gail**. The query title is **Heldenian staff officer**. Doors and targets: [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall).

**Teleport to Battle Field** answers while Heldenian (or City War) is on. You must be a city combatant, not a civilian or traveler. Rows are **0** Gold.

William’s civic list also has **Battle Field** (**0** Gold; same hunter / traveler / criminal refuse as the other William rows) ([map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports)).

| Mode | Aresden lands | Elvine lands |
| --- | --- | --- |
| Battle Field | `BtField` **(68, 225)** | `BtField` **(202, 70)** |
| Rampart (or City War) | Last winner `HRampart` **(81, 42)** | The other city `HRampart` **(156, 153)** |

There is no painted door from a city street onto these maps.

## Battle Field (`BtField`)

For the player journey, see [Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield).

Open field. Level floor **1**. No painted exit. Leave by target, Recall, or the event’s own recall ([Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall)).

Aresden’s tower line sits on the southwest (about **48–100, 210–252**), plus a few mid-field structures. Elvine’s line sits on the northeast (about **192–246, 58–103**), plus a few mid-field structures. Types **87** and **89** share those pads ([event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures)). For type **1** overlay counts, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring). For towers and winner gates, see [event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations).

Gail’s Aresden drop is next to the southwest cluster. The Elvine drop is next to the northeast cluster.

the creature population cap is **900**. Random band **20**: Tentocle, Centaurus, Giant-Lizard, Ettin, Demon, Gagoyle, Hellclaw, Tigerworm, and rare Fire-Wyvern / Wyvern.

Day and night follow the ordinary clock ([map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night)). There is no no-attack pad on this map.

A Heldenian map with the fight closed refuses targets ([hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility)).

## Rampart (`HRampart`)

For the player journey, see [Heldenian Rampart](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-rampart).

Reached after a winner (Gail teleport). Level floor **1**. the creature population cap is **999**. No random pack.

Four gate doors stand at about **(98, 49)**, **(134, 73)**, **(86, 129)**, and **(74, 73)**.

The fortress door is the northwest landing **43–46, 37–39**. It drops you on `GodH` at **(455, 204)**.

Winner arrival **(81, 42)** is next to that door. The other city lands farther south at **(156, 153)**.

## Fortress (`GodH`)

The atlas name is **Gail**. The staff officer is **not** here. Level floor **1**. Fixed **day** lighting ([map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night)). The floor is the fortress tileset ([map visuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-visuals)). the creature population cap is **999**. No random pack.

Return stairs **213–215, 179** open onto `HRampart` **(49, 43)**.

The map file names a winning zone at **(59, 72)**. On the game the auto-flag may sit at **(0, 0)** instead (the listed marker is not stored).

## Restrictions

| Rule | What happens |
| --- | --- |
| Fight closed | Target refused |
| Civilian / traveler at Gail | Empty target list |
| Slate / tablet | **You cannot use it right here.** ([slate](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate)) |
| Death bag while the event is on | Stays ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)) |
| Recall | Ordinary home jump unless the event recalls you |
| Heldenian finale | Forced home after that clock ([Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall)) |

City War can reuse these targets. Occupy Flag is a separate Gail line ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag)).
