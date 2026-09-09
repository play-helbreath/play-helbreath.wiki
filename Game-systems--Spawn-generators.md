# Spawn generators

A **generator** is a map rule that keeps a population. It names a creature (or a dice table), a region, and a cap. Each new body still needs a legal tile ([creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement)). How long a corpse sits before that slot is reused is [creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn). For pulse and linger, see [respawn timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Respawn-timing). For per-name create and linger, see [creature spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-spawns).

## The three kinds

| Kind | What it controls | Refills? |
| --- | --- | --- |
| **Spot** | One catalogue name, one box or waypoint list, a **max** | Yes, until the max and the map cap |
| **Random** | A map-wide level table | Yes, until about **population cap − 30** |
| **Named marker** | One civic body at a listed square (Tom, Howard) | No. Map load only |

Spot and random both stop when the map’s live-NPC count reaches **population cap**. `default` is **50**. `arefarm` is **300**. `aresden` / `elvine` are **600**. `middleland` is **750**.

## Spot generators

A map row stores:

- a rectangle (type **1**) or up to **10** waypoints (type **2**);
- a numeric type that becomes a name ( **10** Slime, **16** Giant-Ant, **26** Guard-Neutral, … );
- a **max** live count for that row.

`default` structures two Guard-Neutral exits (max **1** each) and six Slime boxes (max **20** each). Six times **20** is more than the map’s **50** object cap, so those boxes share a ceiling. You will not see **120** Slimes.

Helbreath walks every under-cap spot about every **600** ms. Each row then has a **1-in-3** chance to create **one** body. A failed tile check does not raise the live count. Death lowers it.

## Random generators

A map can also set `random-mob-generator` on, plus a **level**. That is not a box. The world picks a name from that level’s dice and drops it with map-wide random placement.

Level **1** (city streets and some farm files) is mostly Slime and Giant-Ant, then Rabbit and Cat, with a rare Orc. Higher levels shift the table toward dungeon and hunt-zone names. Exact bands are [map creatures and spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-spawns).

Helbreath creates **one** random master (and sometimes followers) per **600** ms tick while live NPCs sit below **population cap − 30**. Crusade **stops** that refill on `middleland`. Heldenian maps can pause their generators while that event owns them.

`default` has **no** random row. `arefarm`’s random row is commented out. `aresden` and `elvine` run level **1**.

## Named civic NPC locations

Indoor maps list `npc = ShopKeeper-W`, `Tom`, `Howard`, `Gandlf`, `William`, `Kennedy`, `Gail`. Those bodies appear when the map loads. They are not a refill loop. Action limit **2** also keeps the keeper from dying ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). Stand tiles are [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs).

## When a generator is off

| State | What happens |
| --- | --- |
| Live count already at that row’s max | That spot stays idle |
| Map live count at **population cap** | Spot and random both refuse |
| No free name slot on the map | The create is skipped |
| Crusade on `middleland` | Random refill stops |
| Heldenian owns the map | Ordinary refill can pause |
| Event-only maps | Crusade / Heldenian / Apocalypse rows replace or add to these tables ([Events](https://github.com/play-helbreath/play-helbreath/wiki/Events--README)) |

Turning a generator off does not delete bodies that are already standing.

## What you notice

A hunted box refills. A wipe does not stay empty. The new body is the same name as the row (spot) or a roll from the map’s level (random). The square is not the same every time in the game.

Helbreath 600 ms tick plus the 1-in-3 roll is usually slower to refill a large box, and faster to top up a single missing Guard.

For the create dice, see [spawn probability](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Spawn-probability).
