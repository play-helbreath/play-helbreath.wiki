# HP, MP, SP, hunger, and status

The bottom shell is how you read your condition. [The gameplay HUD](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Hud) shows where each region sits. For the visual guide, see [resource status bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars). This page is what the numbers mean and when you should stop fighting.

Exact recovery formulas belong in the later rules reference. The full Hit Point page is [Hit Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp). Here is what a first-hour character needs to see.

## The three bars

| Bar | Color on the number | What it spends on | Empty means |
| --- | --- | --- | --- |
| **HP** (Hit Point) | Red | Taking hits | You die at 0 |
| **MP** (Mana Point) | Blue | Casting | The spell does not finish |
| **SP** (Staminar Point) | Blue | Running, and some combat checks | You walk instead of run |

The bars shrink as the value falls. The number is the current amount, not the maximum. **F5** also lists the current values on the character window.

Maximum HP, MP, and SP grow with level and attributes:

- HP: Vitality × 3, plus level × 2, plus Strength / 2
- MP: Magic × 2, plus level × 2, plus Intelligence / 2
- SP: Strength × 2, plus level × 2

The create-screen preview used a level-1 stand-in. The live bars use the formulas above. Later Angelic pendants can add a little more in the game.

## When to react

| You see | Do this |
| --- | --- |
| HP bar short, or **Warning! HP is very low. Danger!!** | Drink **BigRedPotion**, leave the fight. Helbreath prints that warning when HP falls below **20**. |
| **You were poisoned!** or **Poisoned** on the HP bar | HP keeps ticking down. Poison will not kill you by itself (it stops at 1). Drink red, get a cure, or wait it out. |
| MP near 0 and you want a spell | Drink **BigBluePotion** or wait. A cast that costs more than you have does nothing. |
| SP at 0 | You [walk](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) instead of run. Drink **BigGreenPotion**. Hits and spells can also fail more often if you are starving. |
| A hunger line (below) | Eat food. Potions fill a bar; they do not feed you. |
| **You were bounded by a Hold Person spell!** / **Paralysis** | You cannot move until it ends. |
| **you are dead** / the Helbreath death line | Movement and attack are locked. Use System to restart or log out. |

A hit that changes HP by 10 or more can also print **HP has been decreased by Npoints.** or **increased**. Logout countdown cancels if HP drops (**Logout count cancels if HP decreases during the countdown.**).

## Hunger

Hunger is a hidden 0–100 count. There is no hunger bar. The server tells you only after you are already getting empty.

| Line | How empty |
| --- | --- |
| **You are feeling hunger...** | First warning (about 40–31) |
| **You are hungry...** | Getting empty |
| **You are very hungry...** | Eat soon |
| **You are starving...** | Regen is already slow |
| **You are starving to death!!!** | 10 or below. Hits and spells can fail. Eat now |

Those lines are Helbreath event-list text.

While hunger is at or below **30**, HP / MP / SP take longer to come back. At **0**, they stop coming back at all (and Pretend-Corpse also pauses regen). Eating food (**Meat**, **Baguette**, **Fish**, fruit, and similar eat-type items) raises the count again, up to 100.

New characters start full (100). In the game, hunger does **not** fall while you are under level **20**.

How to find food and sit out a fight is [recover after a fight](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-recover). The full hunger rules are [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger). If a hunger line appears, eat; if a bar is low, drink the matching potion or wait.

## What fills the bars

- Time, if you are alive, not starving, and not pretending to be dead. Helbreath uses the same cadence when you are well fed: HP about every 15 seconds, MP 20, SP 10.
- **BigRedPotion** / **BigGreenPotion** / **BigBluePotion** from the [starter kit](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-out). [Use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) them from F6.
- Spells and later food or rest. Those are not required to read the shell.

Using a potion at full still spends it. The bar will not go past its maximum.
