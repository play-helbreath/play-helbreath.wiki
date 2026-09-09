# Dungeons

A dungeon is an enclosed hunting area reached through an entrance or a paid teleport. Dungeons offer deeper hunting routes and mineral veins, with higher level requirements on later floors. Outdoor hunting areas are covered in [hunt zones](https://github.com/play-helbreath/play-helbreath/wiki/World--Hunt-zones), and war areas in [event realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Event-realms).

There are four dungeon families: the city dungeons, the deeper Dungeon floors, the Middleland tunnels, and the Tower of Hell. Use the routes below to choose an entrance, or browse individual floors in the [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps).

## Why you come here

Mine veins. Hunt denser packs than the farm. Reach deeper floors for harder names. Cross under Middleland or climb the Tower from the field.

There is no shop, hall, or warehouse on these maps.

## How you choose

| Need | Family | Start |
| --- | --- | --- |
| Nearby entrance, rock veins, level **20+** | City dungeon | Door on `aresden` / `elvine` (or the first hunt field) |
| Paid deeper stack, gem veins | `dglv2`–`dglv4` | William **Teleporting to dungeon level 2.** or the city-dungeon stair |
| Field entrance / farm crossing | Middleland dungeons | Entrance on [Middleland](https://github.com/play-helbreath/play-helbreath/wiki/World--Middleland) or `arefarm` |
| High-end tower | [Tower of Hell](https://github.com/play-helbreath/play-helbreath/wiki/World--Tower-of-hell) | Door on Middleland |

William’s list is [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists). The fee is [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport). Criminals see the dungeon row grey: **Criminals cannot go to the area.**

## City dungeons

| Map | Entrance | Leave | Cap |
| --- | --- | --- | --- |
| `aresdend1` | Door on `aresden`; also `huntzone2` | Back to `aresden` or `huntzone2`; stair toward `dglv2` | Level floor **20** |
| `elvined1` | Door on `elvine`; also `huntzone1` | Back to `elvine` or `huntzone1`; stair toward `dglv2` | Level floor **20** |

These stay on the city game server and carry the city town label. They are [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#aresden) / [Elvine](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#elvine) ground, not the paid Dungeon family.

Each floor is one map. The deep stair is in a corner. the creature population cap is **180**. Packs are map-wide random (level **4**): Giant-Ant, Amphis, Stone-Golem, Clay-Golem, Hellbound, and Cyclops ([spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators)).

Civilian / hunter (Crusade off) is pulled home ([forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall)).

Mining: **26** rock veins ([map minerals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-minerals)).

## Paid deep floors

| Map | How you enter | Next | Cap |
| --- | --- | --- | --- |
| `dglv2` | William (**5000** Gold, level **40+**); stairs from either city dungeon | Stairs to `dglv3`; return stairs to `aresdend1` / `elvined1` | Level floor **40** |
| `dglv3` | Stairs from `dglv2` | Stairs to `dglv4` or back to `dglv2` | Level floor **50** |
| `dglv4` | Stairs from `dglv3` | Back to `dglv3` | Level floor **60** |

These three maps are the Dungeon game server family ([dungeons index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#dungeons)).

### Structure

The two city stairs land on **opposite** corners of `dglv2`. Aresden’s entrance arrives near **(464, 460)**. Elvine’s arrives near **(35, 38)**. No-attack pads sit on those landings and on two internal warps.

`dglv2` also has same-map stairs (tile to tile on the same floor). Those are omitted from the [connection graph](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections). They do not change the map name.

The stair to `dglv3` is around **228–229, 256–257**. `dglv3` has one return and **three** doors onto `dglv4`. `dglv4` has three matching returns. A no-attack pad sits on the `dglv3` start (**183,207–195,218**).

Live-object caps: `dglv2` **999**, `dglv3` **700**, `dglv4` **600**.

### Encounters and veins

`dglv2` mixes random level **5** with pinned boxes. Random names: Giant-Ant, Orc, Zombie, Skeleton, Scorpion, Stone-Golem, Clay-Golem, Hellbound, Cyclops. Pinned boxes that the game names: Cyclops, Stone-Golem, Skeleton, Orc, Rabbit. Several other box numbers also become **Orc** here (no separate listed name).

`dglv3` is random level **9**: Zombie, Skeleton, Stone-Golem, Cyclops, Orge, Hellbound, and a rare Liche. About one in three bodies arrive already **Berserk** ([creature specials](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-specials)).

`dglv4` is random level **10** (Zombie, Skeleton, Orge, Hellbound, rare Liche) plus pinned Skeleton and [Demon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-bosses) boxes. Same berserk roll as `dglv3`.

Mining: only `dglv2` grows veins (**39**, rock and gem). Deeper floors do not ([map minerals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-minerals)).

## Middleland dungeons

| Map | Entrance | Role |
| --- | --- | --- |
| `middled1x` | Door on `middleland` | Entrance under the field. Returns to Middleland |
| `middled1n` | `arefarm` and both city streets | Underground crossing. Level **30**–**100** |

For conflict and the hunter pull, see [contested territory](https://github.com/play-helbreath/play-helbreath/wiki/World--Contested-territory). They are not city dungeons and not the paid `dglv` stack. Orientation of the field: [Middleland](https://github.com/play-helbreath/play-helbreath/wiki/World--Middleland).

`middled1x` has no level floor in this catalogue. the creature population cap is **150**. Random level **5** (same band as `dglv2`). A no-attack pad sits on the exit (**64,75–79,113**). Mining: **30** rock and gem ([map minerals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-minerals)).

`middled1n` is **150** objects, random level **12**: Slime, Giant-Ant, Amphis, Skeleton, Zombie, Stone-Golem, Clay-Golem, Giant-Frog. No-attack pads sit on both city exits. Mining: **4** rock veins ([map minerals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-minerals)).

## Tower of Hell

Three floors off Middleland. Own game server family (`toh`). The climb, both stair columns, and the names: [Tower of Hell](https://github.com/play-helbreath/play-helbreath/wiki/World--Tower-of-hell).

| Map | Entrance | Next | Cap |
| --- | --- | --- | --- |
| `toh1` | Door on `middleland` | Two stairs to `toh2`; return to Middleland | — |
| `toh2` | Stairs from `toh1` | Two stairs to `toh3` or back to `toh1` | — |
| `toh3` | Stairs from `toh2` | Back to `toh2` | Level floor **180** |

## Shared dungeon rules

| Rule | What you see |
| --- | --- |
| Bags on death | Ordinary dungeon drop table ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)) |
| Other-city targets | Hostile on these floors |
| Same-city targets | Legal (not a town **NONPK** street) |
| Recall | Ordinary home jump unless a later map lock says no |
| Below / above the floor cap | [Forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) |
| William teleport | Only `dglv2` in this catalogue. Deeper floors are stairs |

Heldenian, Infernia, the Maze, and Abaddon are [event realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Event-realms), not this list.
