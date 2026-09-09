# Hunt zones

A hunt zone is a dedicated hunting field outside the city streets. It is not a [dungeon](https://github.com/play-helbreath/play-helbreath/wiki/World--Dungeons) stair stack and not a booked fight zone.

Six maps sit on the Huntzone game server family. Index: [Hunt zones](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#hunt-zones). They carry a city town label, so they are adjoining [faction territories](https://github.com/play-helbreath/play-helbreath/wiki/World--Faction-territories), not neutral ground.

A William **Rest Monster** card is a [hunt](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunts). You can still kill here without one.

There is no shop, hall, vein, or fishing water on these maps.

## Why you come here

Hunt denser outdoor packs than the farm. Walk the unicorn field. Take a side door into the city dungeon. During Crusade, a rear-invasion jump can drop you on the **other** city’s first field.

## How you arrive

William’s ordinary target list does **not** offer these maps. You walk from the city.

| From | How |
| --- | --- |
| `aresden` south edge | Painted door onto `huntzone2` |
| `elvine` north edge | Painted door onto `huntzone1` |
| Crusade assign-type jump | Aresden → `huntzone1`; Elvine → `huntzone2` ([quest accept](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)) |
| `aresdend1` / `elvined1` | Side door back onto the first field |

Recall from here is an ordinary home jump. The map **name** is `huntzone…` / `areuni` / `elvuni`, so the silent enemy-town city-prefix refuse does not apply.

## Two sides

Aresden’s cluster is `huntzone2` → `huntzone4` and `areuni`, with a side door into `aresdend1`.

Elvine’s cluster is `huntzone1` → `huntzone3` and `elvuni`, with a side door into `elvined1`.

The first field on each side is the city door. The deeper field (`3` / `4`) and the unicorn field sit behind it. Each first field is a hub. The deeper field and the unicorn field have only the return door.

the creature population cap is **350** on every hunt-zone map.

## Aresden fields

| Map | Town label | Door | Next | Cap |
| --- | --- | --- | --- | --- |
| `huntzone2` | `aresden` | South door on `aresden` | `huntzone4`, `areuni`, `aresdend1` | Level floor **20** |
| `huntzone4` | `aresden` | East door on `huntzone2` | Back to `huntzone2` | Level floor **30** |
| `areuni` | `aresden` | South door on `huntzone2` | Back to `huntzone2` | — |

On `huntzone2`: north edge back to the city; east into `huntzone4`; south into `areuni`; a mid-field entrance into `aresdend1` ([dungeons](https://github.com/play-helbreath/play-helbreath/wiki/World--Dungeons)).

## Elvine fields

| Map | Town label | Door | Next | Cap |
| --- | --- | --- | --- | --- |
| `huntzone1` | `elvine` | North door on `elvine` | `huntzone3`, `elvuni`, `elvined1` | Level floor **20** |
| `huntzone3` | `elvine` | North door on `huntzone1` | Back to `huntzone1` | Level floor **30** |
| `elvuni` | `elvine` | West door on `huntzone1` | Back to `huntzone1` | — |

On `huntzone1`: south edge back to the city; north into `huntzone3`; west into `elvuni`; a mid-field entrance into `elvined1`.

## What you meet

Packs are map-wide random ([spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators)). Bands and boxes for every map are [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns). Name to every map is [find a creature](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-creature). There are no spot boxes on these six maps.

| Maps | Band | Names you see |
| --- | --- | --- |
| `huntzone1`, `huntzone2` | Random **16** | Slime, Giant-Ant, Amphis, Rudolph, Skeleton, Zombie, Stone-Golem, Clay-Golem, Giant-Frog |
| `huntzone3`, `huntzone4` | Random **6** | Skeleton, Orc-Mage, Scorpion, Zombie, Stone-Golem, Clay-Golem, Troll, Tentocle; rarer Giant-Frog, Cyclops, Orge, Hellbound, WereWolf, Ettin, Mountain-Giant, Cannibal-Plant |
| `areuni`, `elvuni` | Random **7** | Slime, Giant-Ant, Amphis, Orc, Rudolph, Orc-Mage, Troll, Giant-Plant, Cannibal-Plant; a rare [Unicorn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-bosses) |

Unicorn has no spot row. It is only this random pick. Killing one drops [rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) by **−5**.

## Restrictions

| Rule | What happens |
| --- | --- |
| Below the floor | [Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |
| Civilian / hunter on `huntzone3` or `huntzone4` (Crusade off) | Immediate forced home |
| Other-city target | Hostile. These are not town **NONPK** streets |
| Enemy-town Recall | Map name is not `aresden…` / `elvine…`, so the silent refuse does not apply |
| Unicorn kill | Rating **−5** |
| Bags | Ordinary field / hunt drops |

There is no no-attack pad on these files.
