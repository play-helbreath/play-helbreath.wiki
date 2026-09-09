# Faction territories

Aresden and Elvine each own a home city and the maps that carry that city’s town label. The other live city is the **enemy town**.

Who you are is [Aresden affiliation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Aresden-affiliation) or [Elvine affiliation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Elvine-affiliation). This page is where that city’s ground starts and stops.

See [regions](https://github.com/play-helbreath/play-helbreath/wiki/World--Regions) for map groups. City ownership follows the map's town affiliation, which can differ from its broader region.

The labeled picture is the [world map](https://github.com/play-helbreath/play-helbreath/wiki/World--World-map). Home-map names sit in the [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#aresden) and [Elvine](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#elvine) region lists.

## How a map is owned

Each map carries a town label. On this Helbreath set:

| Town label | Whose ground |
| --- | --- |
| `aresden` | Aresden territory |
| `elvine` | Elvine territory |
| `arejail` / `elvjail` | That city’s jail (own label) |

Everything else is not exclusive city ground. Neutral maps, Middleland, paid dungeon floors, the Tower, and event realms have their own atlas pages.

Hunt fields can still carry a city label. They are adjoining hunt ground, not city streets.

## Aresden territory

West side of the world. Orientation: [Aresden region](https://github.com/play-helbreath/play-helbreath/wiki/World--Aresden). Name list: [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#aresden).

**Home maps** (label `aresden`):

| Kind | Maps |
| --- | --- |
| Street and farm | `aresden`, `arefarm` |
| Civic interiors | `cityhall_1`, `gshop_1`, `gshop_1f`, `wrhus_1`, `wrhus_1f`, `arewrhus`, `bsmith_1`, `bsmith_1f`, `cath_1`, `gldhall_1`, `wzdtwr_1`, `CmdHall_1`, `resurr1` |
| Barracks | `arebrk11`, `arebrk12`, `arebrk21`, `arebrk22` |
| City dungeon | `aresdend1` |

**Jail:** `arejail` (label `arejail`).

**Adjoining hunt fields** (label `aresden`, Huntzone family): `huntzone2`, `huntzone4`, `areuni`.

Those hunt maps door back to `aresden` / `aresdend1`. Hunt journeys: [hunt zones](https://github.com/play-helbreath/play-helbreath/wiki/World--Hunt-zones).

## Elvine territory

East side. Orientation: [Elvine region](https://github.com/play-helbreath/play-helbreath/wiki/World--Elvine). Name list: [Elvine](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#elvine).

**Home maps** (label `elvine`):

| Kind | Maps |
| --- | --- |
| Street and farm | `elvine`, `elvfarm` |
| Civic interiors | `cityhall_2`, `gshop_2`, `gshop_2f`, `wrhus_2`, `wrhus_2f`, `elvwrhus`, `bsmith_2`, `bsmith_2f`, `cath_2`, `gldhall_2`, `wzdtwr_2`, `CmdHall_2`, `resurr2` |
| Barracks | `elvbrk11`, `elvbrk12`, `elvbrk21`, `elvbrk22` |
| City dungeon | `elvined1` |

**Jail:** `elvjail` (label `elvjail`).

**Adjoining hunt fields** (label `elvine`, Huntzone family): `huntzone1`, `huntzone3`, `elvuni`.

Those hunt maps door back to `elvine` / `elvined1`. Hunt journeys: [hunt zones](https://github.com/play-helbreath/play-helbreath/wiki/World--Hunt-zones).

## Boundaries

West streets meet Middleland on the north edge of `aresden`. East streets meet Middleland on the south edge of `elvine`. Middleland is contested, not owned.

Each farm is the usual walk from the [starting map](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#neutral-ground) (`default`). The farm is still that city’s ground.

A painted door from `aresden` also reaches `huntzone2`. A painted door from `elvine` also reaches `huntzone1`.

Every painted door and target is the [map connection graph](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections).

## Faction-specific access

These are the city-side doors. Affiliation pages own the civic menus.

| Action | Home city | Enemy city |
| --- | --- | --- |
| Walk the streets and shops | Yes | Yes. Travelers can shop too |
| [Citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship) at William | Own hall only | The other hall will not grant it |
| **Make a new guild** | Own `gldhall_1` / `gldhall_2` | Fails |
| William teleport list | Own-city targets only | Never lists the other city |
| [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) | Ordinary home jump | Silent stay on an `elvine…` / `aresden…` **city** map. The other farm still works |
| [Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) | Ordinary timers | Weekday stay on the enemy **city** map; almost immediate on the enemy farm or building |
| Jail stay | Own jail clock | Same jail clock (`arejail` / `elvjail`) |
| [Guards](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-protection) | Friendly if you are not a Criminal | The other city’s guards are not |
| William quests | Safe-town is your city’s `aresden` / `elvine` label | Wrong-town refuse in the other hall |
| `~` side chat | Your city | Still your city; the map does not change the channel |

Enemy-town Recall uses the **map name** prefix (`aresden…` / `elvine…`), not the hunt-zone file names. `huntzone2` is Aresden-labelled and still not an `aresden…` city map.

[Hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility) on a town **NONPK** street refuses same-city innocent targets. That is a street rule, not a second ownership table.
