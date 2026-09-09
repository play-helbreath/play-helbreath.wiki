# Hunger

Hunger is a hidden **0–100** count. There is no hunger bar. The world only talks when you are already getting empty. For exact ticks and lines, see [hunger rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hunger-rules). [Potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions) refill HP / MP / SP. They do **not** feed you.

How the first-hour traveler buys food is [recover](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-recover). When regeneration stretches or stops is [regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Regeneration). For the HP tick, see [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration).

## How it moves

New characters start at **100**. Each hunger tick subtracts **1**. Helbreath uses the same kind of slow drain — except it **does not drain** while you are under level **20**. A first-hour Helbreath traveler may never see a hunger line.

Eating an eat-type food raises the count, then caps at **100**. Helbreath rolls the catalogue dice (for example **Baguette** **2d8+10**, **Meat** / **Fish** **4d8+10**).

**Create-Food** is a Circle One spell (Intelligence **18**). It puts food in the world; it is not a hidden hunger potion. The roll and the target are [Create-Food](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Create-food). Where that pile may land is [tile-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Tile-target-magic).

Helbreath Restart after death sets hunger back to **100**.

## What you hear

| Line | Hunger left |
| --- | --- |
| **You are feeling hunger...** | 40 down to 31 (client band; the live notify never sends it) |
| **You are hungry...** | 25 down to 21 |
| **You are very hungry...** | 20 down to 16 |
| **You are starving...** | 15 down to 11 |
| **You are starving to death!!!** | 10 down to 0 |

Helbreath prints those on the event list.

26–30 and 41–100 are silent.

## What it changes

| Hunger | Regen |
| --- | --- |
| Above **30** | Normal HP / MP / SP ticks |
| **30** down to **1** | Those ticks take longer (stretch grows as you empty) |
| **0** | HP / MP / SP stop coming back |

Pretend-Corpse also pauses regen, even if you are full.

At the starving-to-death line, hits and spells can fail more often. Eat before the next Slime.

## How to fill it

Use **Baguette**, **Meat**, **Fish**, or another food from **F6**. Purchase availability is unconfirmed; see [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food) for gathering and magic sources. Drops of **SnakeMeat** and other meats work the same way.

There is no sit or inn command. Standing still does not feed you.
