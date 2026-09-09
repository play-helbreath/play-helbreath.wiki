# Regeneration

Regeneration is the world putting Hit Point, Mana Point, and Staminar Point back on a clock. Potions and spells are extra. The bars themselves are [HP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp), [MP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mp), and [SP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp). Hunger thresholds are [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger). For the exact stretch, see [hunger rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hunger-rules). For the HP tick, see [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration). For the MP tick, see [MP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-regeneration). For the SP tick, see [SP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-regeneration). Those waits sit on the [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence) elapsed clocks.

## The three clocks

When you are allowed to regenerate and you are well fed (hunger above **30**), Helbreath uses the same gaps:

| Bar | Gap | How much |
| --- | --- | --- |
| Hit Point | **15** seconds | **1–VIT**, floored at **VIT ÷ 2** |
| Mana Point | **20** seconds | **1–MAG** |
| Staminar Point | **10** seconds | **1–(VIT ÷ 3)**, then **+15 / +10 / +5** at level **≤ 20 / 40 / 60** |

The amount is added toward the maximum, never past it. A tick at full does nothing. Some items add a one-shot **HP stock** that is eaten on the next Hit Point tick.

Wild creatures share the **15** / **20** clocks. Their amounts come from Hit Dice, not Vitality ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)).

## What stops a tick

No bar rises if any of these is true:

- You are **dead**.
- Hunger is **0**.
- You are using **Pretend-Corpse**.

You can still drink a potion in those states only if the other rules allow it (you cannot use items while dead). Pretend-Corpse pauses regen until you stand up.

## Hunger stretch

If hunger is **30** or below (and above 0), every clock waits extra seconds: **30 − hunger**. At hunger 20 that is ten extra seconds on HP, MP, and SP. At hunger 1 the wait is long. At 0 the clocks stop instead of stretching.

Helbreath uses the same stretch. Helbreath just does not *drain* hunger before level **20**, so a new Helbreath character stays on the short clocks.

## What does not wait on the clock

- Red / blue / green potions (immediate).
- **Heal** and other restore spells ([healing magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Healing-magic)).
- Helbreath Restart filling HP and hunger.

Those do not reset the 15 / 20 / 10 timers. The next tick still comes when it was due.

## How to predict it

Stand still, stay fed, stay alive, stay upright. The long bar moves first (10 s), then the red (15 s), then the blue (20 s). If a hunger line has appeared, expect those gaps to grow. If you see **starving to death** or you just clicked Pretend-Corpse, do not wait — eat or stand up.
