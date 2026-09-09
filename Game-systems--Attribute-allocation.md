# Attribute allocation

Every character has the same six numbers: **Strength**, **Vitality**, **Dexterity**, **Intelligence**, **Magic**, and **Charisma**. The six attribute pages are [Strength](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Strength), [Vitality](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Vitality), [Dexterity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dexterity), [Intelligence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence), [Magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-attribute), and [Charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma). This page is how those numbers are assigned, when they change, and the limits that apply to all six.

The create-screen spend is [allocate starting attributes](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-attributes). Exact Hit Point / Mana Point / Staminar Point formulas belong in the rules reference. For the formulas, see [attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects). The map of every secondary number is [derived statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics).

## Two times you place points

**Create.** Each row starts at **10**. The six must total **70**, so you place **10** points. No row can go above **14** on that screen. Warrior / Mage / Priest only fill the same pool. Confirming Create locks those six values. There is no later “start over” unless a Majestic state-change  opens.

**After a level.** Each ordinary level adds **3** unspent points to a pool. The F5 **Level Up** window spends them. The Helbreath box says **\* Points left:** and lists the six names. Press **OK** when the setting is finished. Hold **Ctrl** to move **5** at a time if the window allows it.

How you earn the level itself is [leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling). How every invalid Level-Up click is rejected is [level-up points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points). For the exact unspent-point formulas, see [level-up point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-up-points).

## Shared limits

For limits, see [attribute limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-limits).

| Limit | Value |
| --- | --- |
| Floor on every attribute | **10** |
| Create ceiling | **14** |
| Lifetime ceiling on one attribute | **200** |
| Create total | **70** |
| Points per ordinary level | **3** |
| Allowed lifetime total at a given level | **70 + 3 × (level − 1)** |

You cannot put a point that would pass **200** on that row. You cannot spend more than the unspent-point pool. You cannot spend a pool that would push the six-stat total past the lifetime total for your current level. The world can shrink an illegal unspent-point pool back toward that cap.

Unspent points stay on the character (the saved **LU** pool) until you spend them. Logging out does not throw them away.

## What this page does not spend

Majestic Points can move **3** already-placed points later. That is [state-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points), not the ordinary Level Up pool.

[Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) bonuses sit on top of these six rows. They are not points you click on Create.

## Where to read the six

Hover a create-screen row for the Helbreath one-line help. In play, F5 Character Info shows the current six. For the sheet, see [character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog). Equipment and spell teachers then test those numbers (Intelligence **18** for Magic-Missile is the first-hour example).
