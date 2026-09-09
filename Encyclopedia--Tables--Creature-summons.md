# Creature summons

This is every name that can appear as a **player follower**. For how you target, the cap, and the refuse, see [summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning). For side, credit, and leftover, see [summoned units](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-summons). For orders, see [follower commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Follower-commands). For combat pools, see [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-statistics).

## Who this is

**11** live names. Ten from **Summon-Creature**. One from **OgrePotion** (`Orge`).

War soldiers and Heldenian **SummonScroll** names are [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units). A tame is [creature tames](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-tames). The [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) sprite is not this pack.

## Shared lifecycle

| Stage | What happens |
| --- | --- |
| Create | Same-city player target (you count). Body beside that target. City side, not wild **10** |
| Details | The target is the master. A friend target follows the friend |
| Cap | Target F8 **Magic** ÷ **20** (**1–5**). **0–19** spends and makes nothing |
| Combat | Catalogue HD, dice, reach, magic. **No** HP tick. Exp pool **0** |
| Hunt | The other city. Not travelers. Not your city |
| Orders | `/free` (default), `/hold`, `/tgt Name`. No dismiss |
| Refuse | Fight zone or Heldenian safe: before mana. Empty ground, other city, or a creature target: mana gone, no body |
| End | Timer, a killing blow, or the master leaves and it wanders until the timer. Dying pose. **No** pile. **No** farm refill |

Corpse linger is the hunt row ([creature spawns](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-spawns)). That linger does **not** make a replacement follower.

## Every follower

Helbreath rolls **1** through **Magic ÷ 10**, then raises any result below **Magic ÷ 20**.

| Name | How | Clock | Casts |
| --- | --- | --- | --- |
| `Slime` | Roll **1** | **5** min | No |
| `Giant-Ant` | Roll **2** | **5** min | No |
| `Amphis` | Roll **3** | **5** min | No |
| `Orc` | Roll **4** | **5** min | No |
| `Skeleton` | Roll **5** | **5** min | No |
| `Clay-Golem` | Roll **6** | **5** min | No |
| `Stone-Golem` | Roll **7** | **5** min | No |
| `Orc-Mage` | Roll **8** | **5** min | Yes (level **3**) |
| `Hellbound` | Roll **9** | **5** min | Yes (level **5**) |
| `Cyclops` | Roll **10** | **5** min | Yes (level **5**) |
| `Orge` | **OgrePotion** only | **90** s | No |

For cast lists, see [creature magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-magic).

**OgrePotion** targets **you** and still uses the cap and the fight-zone refuse ([potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions)).

## Unused item slots

The Magic-item table also names overrides **1–8**: Orc, Skeleton, Clay-Golem, Stone-Golem, Hellbound, Cyclops, Troll, Orge. Only **8** has a catalogue bottle. **Troll** is never a live follower on this set.

Heldenian **e2 9–14** force city-named soldiers (`Sor-*`, `ATK-*`, `Elf-*`, `DSK-*`, `HBT-*`, `Bar-*`). File spelling `ATK-Evline`. For those, see [war units](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--War-units) and [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls).
