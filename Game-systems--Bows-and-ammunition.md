# Bows and ammunition

A bow is a **two-hand** weapon. It does not shoot by itself. It needs a stack of arrows in the bag. How the shot flies is [ranged attacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ranged-attacks). This page is how to load the bow and why a click does nothing.

The skill row is **Archery**. For bow dice, see [bows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bows). For pile dice, see [arrows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Arrows).

## What to wear and carry

[Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) the bow. It takes the two-hand slot. You cannot wear a dagger or shield with it.

Arrows are **not** a doll slot. Keep a stack in the bag:

| Name | What it is |
| --- | --- |
| **Arrow** | Ordinary pile. Shops sell **10Arrows** and **100Arrows** packs that become this name |
| **PoisonArrow** | The other arrow type in the game catalogue. Same bag rules |

The world assigns the **first** arrow pile it finds (bag order). You do not pick a stack by clicking it. When that pile hits **0**, the next remaining arrow pile is assigned.

Pickup can print **You got 10 Arrow.** — [pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up).

## What a shot spends

Every fired bow shot spends **one** arrow from the assigned pile, hit or miss. The bag count drops. When the last arrow in that pile is gone, Helbreath erases the stack (**Item Arrow: exhausted.** style deplete) and looks for another pile.

A bow with **no** arrows in the bag does not injure. Helbreath sends a empty-hand style miss (attack type 0).

A bow that is not equipped is not a bow shot.

## Failures

| What you have | What happens |
| --- | --- |
| Bow on, arrows in the bag | Ready. Fire on [ranged attacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ranged-attacks) |
| Bow on, no arrows | Pose, no injury, no count change |
| Arrows, no bow | A click is melee or a walk, not a shot |
| Last arrow just spent | Stack gone; next pile is used if you have one |
| Peace | No injury, same as any swing |
| Exhausted / broken bow | Unequipped like any two-hand piece; you need another bow |

There is no “wrong arrow” refuse between **Arrow** and **PoisonArrow**. Either type is ammunition.

Archery **0** still lets you equip and fire. Mastery only changes how often the shot lands and whether Super Attack is offered ([skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery)).
