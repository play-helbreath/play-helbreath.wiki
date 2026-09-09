# Ranged attacks

A ranged attack is the **shot**: you already have a bow on and arrows in the bag ([bows and ammunition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Bows-and-ammunition)). This page is click-to-impact.

Target, facing, reach, and the swing wait are the shared combat pages. What is different is the flying arrow and when the hit is decided.

## How you fire

Wear the bow. Keep an [Arrow](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Bows-and-ammunition) pile in F6. [Tab](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) to attack mode.

Helbreath: left-click or right-click a target you can still [see](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility). The click [faces](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements) that tile. A bow target may be farther than one tile — [attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range); For exact family numbers, see [weapon ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-ranges).

## What you see

The same [0.6-second](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence) attack pose. On **frame 5** of that pose, Helbreath draws a **flying arrow** from you to the target (effect type 2) and plays the bow sound. Super Attack uses the same fly. Nearby players see that arrow.

The world decides hit or miss when it **accepts** the shot, not when the sprite arrives. Walking after the pose starts does not cancel a hit already rolled.

A miss is still a pose, an arrow, and a spent count. A hit adds the floating damage number and can print **Critical!**

## What the shot uses

Helbreath rolls the bow’s small-target and large-target dice, adds the item bonus, then **1–(Strength ÷ 20)** extra. Super Attack with Archery **100** adds **+10%** damage, **+30** hit, then the usual **+100** super hit.

Weather cuts bow hit chance: light rain about **5%**, heavier rain **10%**, storm **25%**. Sword-type weather wear does **not** apply to the bow; a landed shot still spends **1** endurance on the bow the melee way.

Hit chance also uses your [hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio). [Behind](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements) still halves their defense. [Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) and peace still apply.

A no-attack tile (the first-hour pad, and other safe attributes) refuses the injury if you or the target stand on it.

**PoisonArrow** is ammunition. It does not add a separate poison roll in the Helbreath hit path. For pile dice, see [arrows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Arrows).

## Failures and interruption

| Situation | Result |
| --- | --- |
| No arrows, or no bow | [Bows and ammunition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Bows-and-ammunition) |
| Target off-screen | You cannot click it |
| Peace | Pose; no injury |
| Safe / no-attack tile | No injury |
| Held or dead | No shot |
| Pose still playing | Next click is ignored until it ends |
| You walk after the shot is accepted | The rolled hit still stands; the arrow keeps flying |

Helbreath does not print an “out of range” line for a bow. If the target is legal and visible, it fires.
