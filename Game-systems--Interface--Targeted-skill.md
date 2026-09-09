# Targeted skill input

This is how a skill **picks a target**. There are no skill F-keys ([skill shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Skill-shortcuts)). For spell target, see [targeted magic input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-magic).

For the first-hour start, see [use a skill](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-skill).

A waiting F7 target steals the click. Finish or **Canceled** that first.

## Families

| Family | How you target | Details |
| --- | --- | --- |
| F8 name-click | No world target. Click the learned name | [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) |
| Fishing | Use **FishingRod** from F6, then left-click water | [Fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing) |
| Farming plant | Double-click **SeedBag**, then left-click farm dirt | [Farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) |
| Farming grow | Equip **Hoe**, **Tab**, click the plant | Same |
| Mining | Equip **PickAxe**, **Tab**, click a vein | [Mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining) |
| Alchemy / manufacture / craft | Double-click the tool, then drag piles in | [Item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag) |
| Weapon rows | No target. Fight with that weapon on | [Skill selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-selection) |

For the grab-hand pointer, see [cursors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors).

## How a tool target works

1. Use the rod or seed from **F6**.
2. The next **world** left-click is the target.
3. Stand on land for a rod. Click water you can see.
4. A seed wants farm dirt on `arefarm` or `elvfarm`.

Right-click or **Esc** drops the wait (**Canceled**), same as a spell target.

There is no confirm box.

## How a swing target works

Mining and Hoe-grow are **attacks**, not a pointing wait.

**Tab** first. Click the vein or the plant. Peace does not swing.

## What refuses

| You see | Why |
| --- | --- |
| **You can't use a skill while you are moving.** | Dead, or still sliding |
| **You are already using other skill.** | A lock is on |
| **You failed the ability attempt.** | Mastery **0**, or the target was illegal |
| **Canceled** | You dropped a tool wait |
| **You should learn alchemy skill to use this item.** | Tool without the row |
| **You need Alchemy Bowl to alchemy.** | Missing bowl |

A target that is not water never starts fishing. A **0** Mining row cannot start a vein hit.
