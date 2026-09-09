# Hit Point

**Hit Point** (HP) is how much punishment you can take before you fall down. The red number on the bottom bar is the **current** amount. The maximum is a [derived statistic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics). How to read the bar in the first hour is [HP, MP, SP, hunger, and status](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Vitals). For the trough itself, see [resource status bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars).

Zero current HP is [death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution). The first-hour buttons are [survive death](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-death). Mana and stamina are related articles.

## Maximum and current

Maximum HP is **3 × VIT + 2 × level + STR ÷ 2** (Angel Strength added to STR first). For every worked case, see [HP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-capacity). F5 prints **current/maximum**. The create-screen preview used a level-1 stand-in (`+ 2` instead of `2 × level`).

Current HP cannot sit above the maximum. A raise that would pass it stops at the cap. Some worn pieces lower the maximum (a “max HP down” effect). Then current HP is cut to the new maximum if it was higher.

Helbreath agrees on the live maximum formula.

## How you lose it

| Source | What you see |
| --- | --- |
| A landed melee or bow hit | Pose, a floating number, sometimes **Critical!** — [damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution) |
| A damaging spell | The same, after the spell connects — [damage magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-magic) |
| Poison | **You were poisoned!** and **Poisoned** on the HP bar. Ticks down; **stops at 1**. Poison alone does not kill. The apply and cure rolls are [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). The flag’s life is [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects). |
| A change of **10** or more | **HP has been decreased by Npoints.** |

You do not lose HP from running or casting. Hunger does not drain HP; at 0 hunger, HP simply stops regenerating.

Helbreath prints **Warning! HP is very low. Danger!!** when current HP falls below **20**.

An 11-second Log Out cancels if HP drops (**Logout count cancels if HP decreases during the countdown.**).

## How you get it back

| Path | What happens |
| --- | --- |
| Time | Alive, hunger above 0, not Pretend-Corpse. About every **15** seconds when well fed. Amount is a Vitality roll/floor — [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration). |
| **BigRedPotion** | Helbreath: **3d8+40**. |
| **RedPotion** | Helbreath: **2d12+10**. |
| **Heal** / **Great-Heal** | A learned spell. [Healing magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Healing-magic) |
| [Restart after death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart) | Helbreath: HP full, hunger 100. |

Using a red potion at full still spends it. The bar will not pass the maximum. **You ate BigRedPotion.** Every bar bottle is on [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions).

Standing on the starting pad or in a shop is the first-hour habit ([recover](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-recover)). There is no sit command.

## Display

- Bottom bar: red fill and a red digit (current only).
- F5: **current/maximum**.
- Poisoned: the word **Poisoned** on the HP bar.

The number is never the maximum by itself. A full-looking bar on a level-1 traveler is still a short stack.

## Empty

Current HP **0**: you are dead. Movement and attacks stop. The bag stays for a traveler. F12 **Restart** or **Log Out**. For details, see [death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution).

A hit that would take you from 5 to −3 becomes 0, then death. A potion that would compute to 0 or below after a weird item is floored at **1** (you stay up).
