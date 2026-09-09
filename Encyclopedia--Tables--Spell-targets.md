# Spell targets

This is every named spell’s **target**: what you click and how large the footprint is. For names, see [spells](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells) (**65** catalogue rows). For shared click, reach, and safe-tile refuse, see [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting).

For who a live occupant is, see [actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic). For how those shapes compare, see [Target shapes](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Target-shapes). For box sizes, see [rectangle-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rectangle-target-magic). For bolts, see [line-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Line-target-magic).

Reach is the [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window. Catalogue range is the **footprint**, not how far you may click.

## Target kinds

| Kind | What you click | Details |
| --- | --- | --- |
| Self-only | Your tile. Anyone else spends mana and does nothing | [Self-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Self-target-magic) |
| Actor | A live occupant (or you) | [Actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic) |
| Tile | The ground. Who stands there is not the target | [Tile-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Tile-target-magic) |
| Box | A figure or empty ground. Target-centered splash | [Area-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Area-target-magic) |
| Line | A figure or empty ground. Bolt toward that target, then a target box | [Line-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Line-target-magic) |
| Field | A tile. Objects stay and tick | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic), [wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic), [storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic) |

A pair **R** and **S** is target **± R** east–west and **± S** north–south: **(2R + 1)** by **(2S + 1)** tiles.

Some boxes hit the target occupant **twice** (target hit, then splash). Splash-only names skip that second target hit.

## Extra legality

These names add a target rule on top of the shared list.

| Name | Extra |
| --- | --- |
| Recall | Must be **your** tile |
| Create-Food | Target must be [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) |
| Possession | Target pile, and no player in target **± 1** |
| Summon-Creature | Same-city **player** (you count) |
| Resurrection | A **dead** player tile. Other city refused |
| Fire-Wall, Fire-Field, Poison-Cloud, Spike-Field, Ice-Storm, Cloud-Kill | Four town maps refuse |
| Detect-Invisibility | Helbreath uses target **± 8**, not the catalogue **1, 1** |

**Mass-Poison**, **Mass-Berkserk**, and **Mass-Lightning-Arrow** are still one actor. The prefix is not a box.

## A–Z

| Name | Target | Footprint |
| --- | --- | --- |
| Absolute-Magic-Protect. | Actor | Target tile |
| Armor-Break | Box | **3 × 3** |
| Berserk | Actor | Target tile |
| Bloody-Shock-Wave | Line | Bolt, then target **5 × 5** |
| Blizzard | Line | Bolt, then target **7 × 7** |
| Cancellation | Actor | Target tile |
| Celebrating-Light | Box | **3 × 3**. Changes nothing |
| Chill-Wind | Box | **5 × 5** |
| Cloud-Kill | Field | Target **± 2** (**5 × 5**) |
| Confuse-Language | Box | **3 × 3** |
| Confusion | Box | **5 × 5** |
| Create-Food | Tile | Target tile |
| Cure | Actor | Target tile |
| Defense-Shield | Actor | Target tile |
| Detect-Invisibility | Box | **17 × 17** in the game |
| Earth-Shock-Wave | Line | Bolt, then target **5 × 5** |
| Earthworm-Strike | Actor | Target tile |
| Energy-Bolt | Box | **5 × 5**. Target plus splash |
| Energy-Strike | Box | **5 × 5**. Splash only |
| Fire-Ball | Box | **5 × 5**. Target plus splash |
| Fire-Field | Field | Target **± 1** (**3 × 3**) |
| Fire-Strike | Box | **5 × 5**. Target plus splash |
| Fire-Wall | Field | Five fire tiles across the target |
| GM-KILL | Box | **19 × 19**. Splash only |
| Great-Defense-Shield | Actor | Target tile |
| Great-Heal | Actor | Target tile |
| Great-Staminar-Recov. | Box | **7 × 7**. Target plus splash |
| Heal | Actor | Target tile |
| Hold-Person | Actor | Target tile |
| Ice-Storm | Field | One object. Ticks target **± 2** |
| Ice-Strike | Box | **5 × 5** |
| Illusion | Box | **5 × 5** |
| Illusion-Movement | Box | **5 × 5** |
| Inhibition-Casting | Actor | Target tile |
| Invisibility | Actor | Target tile |
| Lightning | Actor | Target tile |
| Lightning-Arrow | Actor | Target tile |
| Lightning-Bolt | Line | Bolt, then target **5 × 5** |
| Lightning-Strike | Box | **5 × 5**. Splash only |
| Magic-Missile | Actor | Target tile |
| Mass-Berkserk | Actor | Target tile |
| Mass-Chill-Wind | Box | **5 × 5** |
| Mass-Confusion | Box | **5 × 5** |
| Mass-Fire-Strike | Box | **5 × 7**. Target plus splash |
| Mass-Ice-Strike | Box | **5 × 5** |
| Mass-Illusion | Box | **7 × 7** |
| Mass-Illusion-Movement | Box | **7 × 7** |
| Mass-Lightning-Arrow | Actor | Target tile |
| Mass-Magic-Missile | Box | **7 × 7**. Splash only |
| Mass-Poison | Actor | Target tile |
| Meteor-Strike | Box | **5 × 5**. Splash only |
| Paralyze | Actor | Target tile |
| Poison | Actor | Target tile |
| Poison-Cloud | Field | Target **± 1** (**3 × 3**) |
| Possession | Tile | Target tile |
| Protection-From-Arrow | Actor | Target tile |
| Protection-From-Magic | Actor | Target tile |
| Recall | Self-only | Your tile |
| Resurrection | Tile | Dead target tile |
| Spike-Field | Field | Target **± 2** (**5 × 5**) |
| Staminar-Drain | Box | **7 × 7**. Target plus splash |
| Staminar-Recovery | Box | **7 × 7**. Target plus splash |
| Summon-Creature | Actor | Same-city player |
| Tremor | Box | **5 × 5**. Target plus splash |
| Triple-Energy-Bolt | Box | **5 × 5**. Target plus splash |

All **65** names appear once.
