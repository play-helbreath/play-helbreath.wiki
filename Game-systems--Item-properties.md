# Shared item properties

Every bag icon carries the same few facts. [Categories](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-categories) decide what a double-click does. This page is the numbers and labels you can read on any family. How many icons fit is [inventory capacity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity). How heavy they may be is [carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight).

Named rows live in the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items). How F6 and F5 look is [inventory display](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Inventory-display). How the pictures are drawn is [item sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-sprites).

## Name

The catalogue name is what the event list prints (**You got a Dagger.**, **You equipped Dagger.**). Punctuation is part of the name: `Dagger+1` and `Dagger(S.C)` are other items, not the same Dagger with a sticker.

A [rare](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items) prefix sits in front of that name (**Critical Dagger**). It is still the same catalogue row. Unique named pieces are [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items).

## Quantity

Eat, consume, and arrow rows can share **one** icon. The count is how many are in that pile.

| Family | Digit on the icon |
| --- | --- |
| Consume (including **Gold**) and arrows | Yes. Helbreath can print commas. They [stack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) |
| Eat (potions, food) | No. Each bottle is its own icon |
| Equipment and most tools | One piece, no count |

A use or a death drop that takes the last one removes the icon.

## Weight

Each row has a raw weight. F5 **load** prints kilos (**raw ÷ 100**). Consume and arrow piles multiply by the count. **Gold** then divides by **20** (it is lighter than the listed weight).

A worn piece also needs **STR × 100** at least the raw weight ([Strength](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Strength)). The shop line **\*Your STR should be at least N to use this item.** is that same floor.

## Value

Shop quotes print **Value: N Gold**. That is the sell number, not a second bag pile. A catalogue price that is negative is **not for sale** in a shop (the number’s size is still stored). How a keeper cuts or pads that number is the commerce guide.

## Condition (endurance)

Inspect and Tom print **Endurance: N**. Current versus maximum, every wear source, and what refill does are [item durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability). Combat chips are [combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability). **0** on worn gear is [item depletion](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depletion) and [depleted combat equipment](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depleted-combat-equipment). Eat and Gold piles do not use this number the same way; their “empty” is a count of **0**.

A piece whose **maximum** endurance is **0** never wears.

## Effects

The catalogue effect is why the icon does work: a weapon’s dice, a potion’s bar, a scroll’s jump, a dye’s color. For combat dice, see [weapon combat properties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Weapon-combat-properties). A use is [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item).

## Requirements

The shared wear gates and their lines are [equipment restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-restrictions). City cloaks and some prizes are also **bound** to your three character IDs. Those do not drop on death.

## Color and look

A dyed or listed **item color** tints the icon and the worn sprite.
