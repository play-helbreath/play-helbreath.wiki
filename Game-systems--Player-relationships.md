# Player relationships

Two players are classified by a short list of facts. Each fact has its own owner. This page is the catalog: what the pair is, which inputs decide it, and what the name plate prints. Where those lines sit is [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names).

When a target is legal to hit is [hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility). For creature plates, see [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships).

## The categories

| Category | Input | Pair result |
| --- | --- | --- |
| Side | Stored town → side **0** / **1** / **2** | Same city, other city, or a traveler is involved |
| Citizenship | Traveler versus citizen | Same as side for players |
| Play mode | Hunter (`arehunter` / `elvhunter`) versus combatant | Each body has one. It is not a third city |
| Party | Shared party id | Same party, or not |
| Guild | Guild name and rank on the character | Same guild, different guild, or none |
| Criminal | PK-Count | Innocent, or **Criminal** |
| Event | Crusade, Heldenian, or City War on | Still the same two cities, now at war |

Side **1** is [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Aresden-affiliation) (`aresden` / `arehunter`). Side **2** is [Elvine](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Elvine-affiliation) (`elvine` / `elvhunter`). Side **0** is a [traveler](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Travelers) (**NONE**).

How you take a city is [citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship). Hunter versus combatant is [hunter mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunter-mode). Same-side [party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party) and [guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership) will not form across cities. A guild join copies the master’s city label.

Crusade duty (fighter / constructor / commander) is a role, not a second pair type. Heldenian and City War use the same two sides ([faction participation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Faction)).

[Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) is a personal switch. It is not a relationship.

## What the plate uses

Helbreath packs four bits on the other body: Criminal, citizen, Aresden (else Elvine if citizen), and hunter. Your own citizen / city / hunter flags, plus whether Crusade is on, finish the Friend-or-Enemy score.

For exact RGB, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors).

| Order | Test | Plate color |
| --- | --- | --- |
| 1 | They are a **Criminal** | Red |
| 2 | Either of you is a traveler | Blue **Neutral** |
| 3 | Same city | Green |
| 4 | Crusade is on | Red |
| 5 | Both are combatants | Red |
| 6 | At least one is civilian | Blue **Neutral** |

NPC hover prints **(Enemy)** / **(Friendly)** / **Neutral**. A player hover colors the standing line instead:

| Standing line | When |
| --- | --- |
| **Traveller** | No city |
| **Aresden Civilian** / **Elvine Civilian** | Hunter, not Criminal |
| **Aresden Combatant** / **Elvine Combatant** | Ordinary city, not Criminal |
| **Aresden Criminal** / **Elvine Criminal** | Citizen with PK-Count above **0** |
| **Criminal** | Traveler with PK-Count above **0** |

The name line can add **, Party Member** if they sit on your party list. A guild line (**Name Guildmaster** / **Name Guildsman**) is [guild ranks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-ranks).

**F5** is your own card: **Traveller**, or the Civilian / Combatant line plus `(Name Guildmaster)` / `(Name Guildsman)`. PK prints **Criminal (n)** on the name row.

Illusion replaces the other name with **?????**. During Crusade an other-city combatant can show as an object id instead of a name. **Berserked** / **Frozen** are status suffixes, not a side change.

## What each pair is for

| Pair | Used by |
| --- | --- |
| Same city | `~` [side chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#side-chat), same-side party and guild, Friendly plate |
| Other city | Enemy town, war targets, EK later |
| Traveler involved | Neutral plate; traveler limits |
| Same party | Party chat, shared XP, target skip |
| Same guild | `@` chat; arena same-guild safety |
| Criminal | Red plate; catching them is not a crime |
| War mode on | Other city is Enemy even if a civilian would have been Neutral |

For legal swings, see [hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility) and [PvP legality](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pvp-legality). For pK versus EK, see [player-versus-player](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-versus-player) and [criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions).
