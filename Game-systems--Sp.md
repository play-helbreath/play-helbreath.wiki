# Staminar Point

**Staminar Point** (SP) is the run bar. The long gauge under HP / MP is the **current** amount. The maximum is a [derived statistic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics). How to spend it on a step is [Walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking), [Running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running), and [walk and run](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run).

The catalogue spelling is **Staminar Point**, not “stamina.” Hit Point and Mana Point are other pages.

## Maximum and current

Maximum SP is **2 × STR + 2 × level** (Angel Strength added to STR first). For every worked case, see [SP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-capacity). F5 prints **current/maximum**. The create-screen preview used a level-1 stand-in (`2 × STR + 2`).

Helbreath agrees on the live maximum.

## How you spend it

| Action | Cost |
| --- | --- |
| Walk | 0 |
| Each accepted **run** step | **1** |
| Some later combat / spell checks | A short bar makes them fail more often |

When current SP is **0**, a run click becomes a walk. Shift or Helbreath **Ctrl+R** does not borrow from Hit Point.

A change of **10** or more can print **SP has been increased by N points.** / **decreased**.

**Staminar-Drain** and **Staminar-Recovery** are spells. They move this bar; they are not the first hour.

## How you get it back

| Path | What happens |
| --- | --- |
| Time | Alive, hunger above 0, not Pretend-Corpse. About every **10** seconds when well fed. Amount is a Vitality roll plus a level band — [SP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-regeneration). |
| **BigGreenPotion** | Helbreath: **4d8+50**. |
| **GreenPotion** | Helbreath: **2d12+10**. |

Using a green potion at full still spends it. **You ate BigGreenPotion.** A green potion also cures poison, even at full Staminar Point. Every bar bottle is on [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions).

## Display

- Bottom long bar under the two short ones.
- F5: **current/maximum**.

A new Warrior’s bar is larger than a Mage’s because Strength is higher. That is why the Warrior template feels like it can run longer, not because run is cheaper.

## Empty

Current SP **0** does not kill you. You still walk, swing, and cast. You just cannot run until a tick or a green potion lands. Starvation on top of an empty bar is when hits and spells start to feel unreliable — eat, then refill green.
