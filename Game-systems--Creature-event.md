# Event creatures

An **event creature** appears because a scheduled mode is on, or because a duty spent points. It is not a farm Slime and not a player [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning). For soldiers, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units).

For journeys, scores, and notices, see [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README). For the structure catalogue, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For the Crusade marker catalogue, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). The pushable ball is [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere). For every leftover name, see [event actors](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event). Bag tickets and scrolls are [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items).

## Who this is

| Family | What you meet |
| --- | --- |
| Crusade structures | Towers, collectors, detectors, energy-sphere generators, the Grand Magic Generator, ManaStone. Action limit **5**. They stand on a marker |
| Crusade / Heldenian soldiers | City-sided walkers a commander recalls, or a Heldenian scroll ([war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units)) |
| Heldenian structures | CT, AGC, gates, and the fortress structures |
| Apocalypse extras | Extra boxes on the otherworld maps, plus **one** marked boss after the Abaddon map is wiped ([Apocalypse spawning](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-spawning)) |
| **Energy-Sphere** | Action limit **4**. A melee land **pushes** it. It does not hunt |

They keep the **side** the event assigned ([creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships)). A farm pack on `arefarm` stays wild.

## How they appear

- **Mode start** can seed structures, open Apocalypse gates, or pause ordinary [generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators) (Crusade stops Middleland random refill; Heldenian maps can freeze their boxes).
- **Constructor spend** creates one city-sided body at a legal tile ([creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement)).
- **Map wipe** on Infernia / Procella / Abaddon can open a gate or spawn the marked Apocalypse boss ([creature specials](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-specials)).

A marked Apocalypse boss is not a catalogue Wyvern. Killing it can start a short force-recall clock on that map ([forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall)).

## While they live

They use the shared hunt or stand loop unless the table above says they only shoot or tick. You do **not** give them `/hold` / `/tgt` ([follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands)).

A player land on a **wild** target still uses [creature experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-experience). Structures and civic event names leave **no pile** ([creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops)). Soldier ExpDice is small; Crusade still cuts a large killing-blow unit.

## How they leave

| Event | What happens |
| --- | --- |
| You kill it | Dying pose. Linger is often short. The event may count the death |
| Mode ends | Crusade **structures** are removed. Construction points go to **0**. Remaining Apocalypse **Abaddon** bodies are wiped without a player land |
| Heldenian cleanup | Deletes the unit without a player land. No killing-blow pile, no named fade list |
| Infernia last live body | Can open that map’s gate |
| Linger **0** | Event cleanup can skip the corpse wait |

Ordinary [respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn) does not refill a constructor marker the way a Slime box does.
