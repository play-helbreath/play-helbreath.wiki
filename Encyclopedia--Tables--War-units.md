# War units

A war unit is a **city-sided walker** a Crusade commander recalls, or a Heldenian scroll you use. For towers and gates, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). For names, see [event actors](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event). For the bag icon, see [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items). For how you target a Magic-book follower, see [creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-summons). For clocks, see [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README).

For the journey, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-war). For the Crusade compare, see [Crusade war units](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-war-units). For the Heldenian compare, see [Heldenian war actors](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-war-actors).

## Shared rules

| Rule | Value |
| --- | --- |
| Body | Action limit **0**. It walks |
| Side | City **1** / **2**. A spend overwrites the file side |
| Hunt | The other city. Not a traveler |
| Orders | Commander **Follows the owner in a safe mode** or **Self protect location mode**. Not chat `/hold` |
| Maps | Crusade: `middleland`, `aresden*`, `elvine*` |
| Cap | The game **500** walkers per guild mark. Taiwan builds used **5**. Heldenian hire **5** |
| Kill | Small or zero farm stock. **No** wild pile |
| End | Mode cleanup. Points go to **0**. Unused scrolls can stay |

It is **not** [Summon-Creature](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning).

## Crusade walkers

The commander menu is **Recall warfare units**. It spends the same construction-point pool ([Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points)). Constructors place buildings, not these names.

Aresden sees Temple Knight / Battle Golem. Elvine sees God's Hand Knight / Cavalry. Both see Light War Beetle and Catapult.

| File | Type | English | Spend | HD | Reach |
| --- | ---: | --- | ---: | ---: | ---: |
| `LWB-*` | **43** | Light War Beetle | **1000** | **250** | **8** |
| `GHK` | **44** | God's Hand Knight | **2000** | **350** | **4** |
| `GHKABS` | **45** | God's Hand Knight Cavalry | **3000** | **800** | **5** |
| `TK` | **46** | Temple Knight | **2000** | **350** | **4** |
| `BG` | **47** | Battle Golem | **3000** | **800** | **5** |
| `CP-*` | **51** | Catapult | **1500** | **500** | **9** |

File sides: `GHK` / `GHKABS` are **2**. `TK` / `BG` are **1**. The spend still writes your city.

Linger is **60** s except Catapult **10** s. Mode end removes the walker.

## Heldenian walkers

Gail **Hire a soldier** writes a bound **SummonScroll**. Using it creates the city-named body ([Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls)). For the Heldenian compare, see [Heldenian war actors](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-war-actors).

The window prints **Summon points: N**, **Maximum summon points: 12000 points.**, and **Maximum hiring number: 5**.

| Scroll **e2** | File | Type | English | Spend | HD | Reach |
| ---: | --- | ---: | --- | ---: | ---: | ---: |
| **9** | `Sor-*` | **82** | Sorceress | **2000** | **300** | **6** |
| **10** | `ATK-*` | **83** | Ancient Temple Knight | **3000** | **800** | **3** |
| **11** | `Elf-*` | **84** | Elf Master | **1500** | **250** | **8** |
| **12** | `DSK-*` | **85** | Dark Shadow Knight | **3000** | **500** | **4** |
| **13** | `HBT-*` | **86** | Heavy Battle Tank | **4000** | **500** | **9** |
| **14** | `Bar-*` | **88** | Barbarian | **3000** | **350** | **2** |

File spelling `ATK-Evline`. `Sor-*` is the caster (mana **19000**).

Linger **60** s if killed before cleanup. Mode end deletes without a player land. The unused icon can stay.

## What is not a war unit

| Thing | Details |
| --- | --- |
| Towers, ESG, GMG, ManaStone, gates | [Event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures) |
| Color walkers (`XB` / `XW` / …) | [Event actors](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event). Seed clock unknown |
| Magic-book / **OgrePotion** followers | [Creature summons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-summons) |
| Occupy poles | [Event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |
