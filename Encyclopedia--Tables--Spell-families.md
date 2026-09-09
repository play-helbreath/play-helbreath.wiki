# Spell families

This is every named spell grouped by player-visible role. For names, see [spells](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells) (**65** catalogue rows). Catalogue category (offensive / protection / utility) is only the file mark. Engine type numbers stay off this page.

A name can sit in more than one family. For outcomes, see [spell effects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-effects).

## What a family means

| Family | Player-visible role | Details |
| --- | --- | --- |
| Damage | The target loses Hit Point from this name (one-shot or a ground tick) | [Damage magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-magic) |
| Healing | A live target gains Hit Point | [Healing magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Healing-magic) |
| Protection | Writes the one protect-slot flag | [Protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects) |
| Status | Hangs or strips a non-protect timed flag | [Status magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-magic) |
| Field | Plants a lasting ground object | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic), [wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic), [storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic) |
| Summoning | Makes an allied follower | [Summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) |
| Movement | Changes the caster’s map or tile | [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) |
| Utility | Other useful outcomes that are not the families above | Owners below |

**Healing** is only **Heal** and **Great-Heal**. Staminar recoveries and **Resurrection** are not healing here. **Staminar-Drain** is utility (Staminar Point only). Protect names are protection, not status.

## Damage

Hit Point leaves the target.

Magic-Missile, Energy-Bolt, Fire-Ball, Fire-Strike, Lightning-Arrow, Tremor, Fire-Wall, Fire-Field, Lightning, Chill-Wind, Poison-Cloud, Triple-Energy-Bolt, Lightning-Bolt, Spike-Field, Ice-Storm, Mass-Lightning-Arrow, Ice-Strike, Energy-Strike, Mass-Fire-Strike, Mass-Chill-Wind, Earthworm-Strike, Armor-Break, Bloody-Shock-Wave, Mass-Ice-Strike, Cloud-Kill, Lightning-Strike, Meteor-Strike, Mass-Magic-Missile, Blizzard, Earth-Shock-Wave, GM-KILL.

Ice names and field ticks also sit in status or field when they hang a flag or leave the ground object.

## Healing

Heal, Great-Heal.

## Protection

Defense-Shield, Protection-From-Arrow, Protection-From-Magic, Great-Defense-Shield, Absolute-Magic-Protect.

One protect slot. A second protect name is ignored ([protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects)).

## Status

Hold-Person, Invisibility, Detect-Invisibility, Paralyze, Poison, Cure, Confuse-Language, Chill-Wind, Poison-Cloud, Berserk, Mass-Poison, Ice-Storm, Ice-Strike, Confusion, Mass-Chill-Wind, Mass-Confusion, Mass-Ice-Strike, Cloud-Kill, Cancellation, Illusion-Movement, Illusion, Inhibition-Casting, Mass-Berkserk, Mass-Illusion, Blizzard, Mass-Illusion-Movement.

**Cure** clears poison. **Cancellation** strips most other flags, not poison ([status effects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Status-effects)). Ice freeze and field poison share this family with the names that only hang a flag.

## Field

Fire-Wall, Fire-Field, Poison-Cloud, Spike-Field, Ice-Storm, Cloud-Kill.

For geometry, see [fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields). For square fields, see [field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic). For the fire line, see [wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic). For ice-Storm, see [storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic). Town refuse is shared.

## Summoning

Summon-Creature.

For which follower and the Magic ÷ **20** cap, see [summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning).

## Movement

Recall.

For the home jump and the scroll, see [recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall). Illusion-Movement only flips facing. It is status, not this family.

## Utility

Create-Food, Staminar-Drain, Celebrating-Light, Staminar-Recovery, Possession, Great-Staminar-Recov., Detect-Invisibility, Cure, Earthworm-Strike, Cancellation, Resurrection, Earth-Shock-Wave.

| Name | Why it is here |
| --- | --- |
| Create-Food | Drops **Meat** or **Baguette** ([Create-Food](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Create-food)) |
| Staminar-Drain | Takes Staminar Point. No Hit Point |
| Staminar-Recovery, Great-Staminar-Recov. | Restore Staminar Point |
| Celebrating-Light | Target box. Changes nothing |
| Possession | Pulls a ground pile ([possession magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Possession-magic)) |
| Detect-Invisibility | Reveals hidden targets |
| Cure | Clears poison |
| Cancellation | Strips flags |
| Earthworm-Strike, Earth-Shock-Wave | Also drain Staminar Point |
| Resurrection | Stands a corpse ([resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection)) |

**Scan** has no catalogue row ([scan magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Scan-magic)).

## A–Z

| Name | Families |
| --- | --- |
| Absolute-Magic-Protect. | Protection |
| Armor-Break | Damage |
| Berserk | Status |
| Bloody-Shock-Wave | Damage |
| Blizzard | Damage, status |
| Cancellation | Status, utility |
| Celebrating-Light | Utility |
| Chill-Wind | Damage, status |
| Cloud-Kill | Damage, status, field |
| Confuse-Language | Status |
| Confusion | Status |
| Create-Food | Utility |
| Cure | Status, utility |
| Defense-Shield | Protection |
| Detect-Invisibility | Status, utility |
| Earth-Shock-Wave | Damage, utility |
| Earthworm-Strike | Damage, utility |
| Energy-Bolt | Damage |
| Energy-Strike | Damage |
| Fire-Ball | Damage |
| Fire-Field | Damage, field |
| Fire-Strike | Damage |
| Fire-Wall | Damage, field |
| GM-KILL | Damage |
| Great-Defense-Shield | Protection |
| Great-Heal | Healing |
| Great-Staminar-Recov. | Utility |
| Heal | Healing |
| Hold-Person | Status |
| Ice-Storm | Damage, status, field |
| Ice-Strike | Damage, status |
| Illusion | Status |
| Illusion-Movement | Status |
| Inhibition-Casting | Status |
| Invisibility | Status |
| Lightning | Damage |
| Lightning-Arrow | Damage |
| Lightning-Bolt | Damage |
| Lightning-Strike | Damage |
| Magic-Missile | Damage |
| Mass-Berkserk | Status |
| Mass-Chill-Wind | Damage, status |
| Mass-Confusion | Status |
| Mass-Fire-Strike | Damage |
| Mass-Ice-Strike | Damage, status |
| Mass-Illusion | Status |
| Mass-Illusion-Movement | Status |
| Mass-Lightning-Arrow | Damage |
| Mass-Magic-Missile | Damage |
| Mass-Poison | Status |
| Meteor-Strike | Damage |
| Paralyze | Status |
| Poison | Status |
| Poison-Cloud | Damage, status, field |
| Possession | Utility |
| Protection-From-Arrow | Protection |
| Protection-From-Magic | Protection |
| Recall | Movement |
| Resurrection | Utility |
| Spike-Field | Damage, field |
| Staminar-Drain | Utility |
| Staminar-Recovery | Utility |
| Summon-Creature | Summoning |
| Tremor | Damage |
| Triple-Energy-Bolt | Damage |

All **65** names appear once.
