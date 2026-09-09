# Citizenship

**Citizenship** is the stored town on your character. A traveler has **NONE**. A citizen has **Aresden** or **Elvine** (or the hunter spelling of that town).

The hall click is [city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall). What each city means is [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Aresden-affiliation) or [Elvine](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Elvine-affiliation). Starting with **NONE** is [neutral travelers](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Travelers).

There is no second “civil rights” score. The grant and the standing are the same fact.

## How you register

1. Be a traveler, **level 5** or higher.
2. Walk into that city’s hall (`cityhall_1` or `cityhall_2`).
3. **Citizenship request.**
4. Confirm **Would you do your duty and responsibility as a citizen of our town?**
5. **Offering Citizenship...**

The world copies the **map’s** town label (`aresden` or `elvine`). The hall and the farm both use that label. The menu is only in the hall.

| You | Result |
| --- | --- |
| Traveler, level **5+**, on an Aresden or Elvine town map | **Congratulations!! You acquired Citizenship** |
| Below level **5** | **Failed on acquiring citizenship!** / **Low Level or Criminal Character** / **can't be a citizen** |
| Already a citizen | Same fail box. The line stays grey |
| Criminal (PK-Count above **0**) | The world still accepts. The fail text names criminals anyway |

No Gold is spent. Walking a farm does not register you.

## What happens at once

- **F5** changes from **Traveller** to **Citizen of Aresden** or **Citizen of Elvine**.
- Your party is broken ([leave a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party)).
- Helbreath then sets you to **civilian** (`arehunter` / `elvhunter`) because you are standing in the hall ([hunter mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunter-mode)).
- Nearby names update.

The confirm page also lists what a citizen may do. That pitch is [civil rights](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Civil-rights).

## Change and loss

| Players look for | in the game |
| --- | --- |
| Switch Aresden ↔ Elvine | No player menu. Already a citizen is a refuse |
| Resign and become a traveler again | No |
| Lose it on death, jail, or guild leave | No |
| Hold two cities | No |

Joining a [guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership) copies the master’s town spelling (including hunter). It does not open a second city.

The town is saved on your character. It comes back when you enter.
