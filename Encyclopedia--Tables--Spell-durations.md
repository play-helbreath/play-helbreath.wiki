# Spell durations

This is how long each named spell’s **outcome** lasts. For names, see [spells](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells) (**65** catalogue rows). For shared flag rules, see [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects). The **1.4**-second For pose, see [casting delay](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-delay). For exact clocks, see [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays). For how a flag lives, see [status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays). That pose is not catalogue **Last**.

The spell table gives every **Last** and **Delay** number.

## Shared persist rules

| Rule | Helbreath |
| --- | --- |
| One slot per **kind** | Hold and Paralyze share hold. The five protects share protect. Language / Confusion / Illusion / Illusion-Movement share confuse |
| Already on | A second spell of the **same** kind is **ignored**. It does not refresh |
| Catalogue **Last** | Seconds on the target, then a vanish line |
| Instant names | **Last 0**. The target resolves and is gone |
| Poison | Lasts until cured. Catalogue **Last** is **0** |
| Dead target | New flags do not stick |

Wait for the vanish, then recast. There is no stack of two holds.

## Extra clocks

These persist, but not from **Last** alone.

| Outcome | How long | Details |
| --- | --- | --- |
| Ice freeze | The ice name’s freeze seconds (catalogue **value10** on ice types; Ice-Storm **20** s) | [Status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) |
| Field / wall / storm objects | Catalogue **Last 30** s, then the sprites vanish | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic) |
| Summon-Creature follower | **Five minutes** in the game. **OgrePotion** **Orge** is **90** s | [Summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) |
| Resurrection recast | Catalogue **Delay 600** — **10** minutes on the caster | [Resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection) |
| Create-Food pile |  | [Ground-item aging](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging) |

**Cancellation** lists **Last 30**. The strip is instant. That **30** does not hang a flag. **Blizzard** lists **Last 20**. The bolt is instant. Freeze is **2** s.

Ordinary **Delay** is **0**. The target resolves at once. Only **Resurrection** uses Delay as a recast lock.

## A–Z

| Name | Lasts |
| --- | --- |
| Absolute-Magic-Protect. | **60** s |
| Armor-Break | Instant. Wear is not a timer |
| Berserk | **40** s |
| Bloody-Shock-Wave | Instant |
| Blizzard | Instant bolt. Freeze **2** s |
| Cancellation | Instant strip |
| Celebrating-Light | Instant. Changes nothing |
| Chill-Wind | Instant hit. Freeze **5** s |
| Cloud-Kill | Objects **30** s |
| Confuse-Language | **120** s |
| Confusion | **20** s |
| Create-Food | Instant place. Pile clock above |
| Cure | Instant clear |
| Defense-Shield | **60** s |
| Detect-Invisibility | Instant reveal |
| Earth-Shock-Wave | Instant |
| Earthworm-Strike | Instant |
| Energy-Bolt | Instant |
| Energy-Strike | Instant |
| Fire-Ball | Instant |
| Fire-Field | Objects **30** s |
| Fire-Strike | Instant |
| Fire-Wall | Objects **30** s |
| GM-KILL | Instant leftover |
| Great-Defense-Shield | **40** s |
| Great-Heal | Instant |
| Great-Staminar-Recov. | Instant |
| Heal | Instant |
| Hold-Person | **30** s. A **land** can break it |
| Ice-Storm | Object **30** s. Freeze **20** s on a tick |
| Ice-Strike | Instant hit. Freeze **4** s |
| Illusion | **20** s |
| Illusion-Movement | **30** s |
| Inhibition-Casting | **40** s |
| Invisibility | **60** s. A swing, a cast, Detect, or Cancellation ends it early |
| Lightning | Instant |
| Lightning-Arrow | Instant |
| Lightning-Bolt | Instant |
| Lightning-Strike | Instant |
| Magic-Missile | Instant |
| Mass-Berkserk | **80** s |
| Mass-Chill-Wind | Instant hit. Freeze **10** s |
| Mass-Confusion | **60** s |
| Mass-Fire-Strike | Instant |
| Mass-Ice-Strike | Instant hit. Freeze **7** s |
| Mass-Illusion | **60** s |
| Mass-Illusion-Movement | **60** s |
| Mass-Lightning-Arrow | Instant |
| Mass-Magic-Missile | Instant |
| Mass-Poison | Until cured |
| Meteor-Strike | Instant |
| Paralyze | **50** s. A land does **not** break it |
| Poison | Until cured |
| Poison-Cloud | Objects **30** s |
| Possession | Instant pull |
| Protection-From-Arrow | **60** s |
| Protection-From-Magic | **60** s |
| Recall | Instant jump |
| Resurrection | Instant offer. Caster lock **10** min |
| Spike-Field | Objects **30** s |
| Staminar-Drain | Instant |
| Staminar-Recovery | Instant |
| Summon-Creature | Follower **5** min in the game |
| Tremor | Instant |
| Triple-Energy-Bolt | Instant |

All **65** names appear once.
