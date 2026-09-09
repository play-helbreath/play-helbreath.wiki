# Creature flee

**Flee** is a walk **away** from the target. Chase walks toward you ([creature chase](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-chase)). This page is the retreat.

Bravery is the catalogue number that gates most of these checks ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)).

## What starts a flee

In the game a hunter leaves chase when any of these fire, and it is not locked on a permanent target, and it is not a planted structure:

| Trigger | What you see |
| --- | --- |
| The target tile looks too dangerous | Fire-Field, extra enemies, or few allies in a **5×5** around that square. The sum is compared to **bravery** |
| Hit Point is **2** or less, and a bravery roll fails | A low-bravery farm name almost always runs. Skeleton and Wyvern (bravery **100**) almost never |
| After a swing, that body uses a step-back doctrine | Some spawns roll a combat doctrine at create. A few step away after **one** land, a few after **two**, then come back |

Slime bravery starts at **1** (plus **0–2**). Orc starts at **2**. Guard-Aresden starts at **3**. Those names can spook. A dummy or Tom never flees.

## The step

The target is mirrored through the actor: if you stand east of it, it tries west. One neighboring tile, the same [walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) motion as chase. A blocked tile leaves it standing.

Helbreath plays it as a walk.

Each flee tick also re-scans. A new nearer target can become the thing it runs from ([creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro)).

Ordinary flee (not the one-swing step-back) has a **1-in-2** chance to pull **one** same-side neighbor that is still patrolling inside **8** tiles. That neighbor takes your target and starts a hunt. That is how a pack suddenly joins.

## How it ends

| Helbreath |
| --- |
| About **10** flee ticks, then back to [patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol) |
| If Hit Point is still **3** or less at that return, it heals **1d(Hit Dice)** (never to **0**) |
| Step-back doctrine: **two** flee ticks, then it hunts again |
| Target gone, dead, or invisible |

A structure and a permanent-attack lock never enter this state.
