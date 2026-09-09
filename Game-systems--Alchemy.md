# Alchemy

**Alchemy** mixes bag parts in an **AlchemyBowl** window. It is not an F8 name-click. For the F7 button, see [magic dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-dialog). The setup lines are [skill selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-selection). Using the bowl is [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item). The visual guide sits on the [crafting dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crafting-dialog).

## Lifecycle

| Step | What you do | Details |
| --- | --- | --- |
| Learn | Use an **AlchemyManual** | [Skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery); [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals) |
| Bowl | Empty hands, double-click **AlchemyBowl** | This page |
| Fill | six ingredient slots, then **Try Now!** | This page |
| Mix | **4,000** ms | [Skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays); [alchemy recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Alchemy-recipes); reverse [recipe inputs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipe-inputs) |
| Use | Drink, [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell), or wear the change | [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger); [appearance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Appearance) |

A **0** Alchemy row cannot open the bowl. Practice never writes the first percent. Use the manual.

## Prepare

**AlchemyManual** teaches the F8 row. Catalogue price is **1**. The live refuse says it is purchasable in Shop. **AlchemyBowl** is the tool (price **1000**, endurance **300**, weight **700**) on [tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools). The bowl is not spent and does not lose endurance on a mix.

Hands must be empty (**Your hands should be free to use this item.**). Double-click the bowl, or press the pot button on the F7 / F8 panel while a bowl is in the bag.

| Line | Meaning |
| --- | --- |
| **You should learn alchemy skill to use this item.** | Bowl click; Alchemy is **0** |
| **You should learn alchemy skill to use alchemy skill. Alchemy manual is purchasable in Shop.** | Pot button; Alchemy is **0** |
| **You need Alchemy Bowl to alchemy. It is purchasable in Shop.** | Pot button; no bowl in the bag |
| **Using alchemy skill...** | The six-slot window opened |

There is no in-game recipe book. You match the six ingredient slots to a alchemy recipe list row ([alchemy recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Alchemy-recipes)). The ingredient types and quantities must match the recipe exactly; their order in the slots does not matter.

Parts come from [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops), [farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) Super bottles, and [fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing) **Salmon** for **UnderWearPotion**. Put eatable, stackable, or untyped parts into the slots (drag or double-click). Worn gear and most tools will not sit.

**Try Now!** prints **Mixing a potion...**, the window says **Creating...**, and **4,000** ms later the mix is sent ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)).

## What the mix can answer

A refuse keeps every part. Only a success spends them.

| Line | Meaning | Parts |
| --- | --- | --- |
| **Incorrect ingredients to mix the potion.** | No recipe matches those slots | Kept |
| **Your alchemy level is too low to mix the potion.** | A recipe matched, but your Alchemy is below its gate | Kept |
| **You failed on mixing a potion.** | The **1–100** roll missed | Kept |
| **You successfully mixed a potion!** | The bottle is made | Spent |

The roll is Alchemy minus the recipe’s difficulty (floor **1**). Alchemy **100** then adds **5**. A roll above that number fails.

A success adds [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) **1**. The ceiling is **2 × INT** ([skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery)). Experience is **2d(difficulty ÷ 3)** ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)). The bottle goes to **F6**, or to your feet if the bag or [weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) cannot take it (**You can't carry anymore items.** then ** Your bag is full.**).

For every ingredient slot list and drink outcome, see [alchemy recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Alchemy-recipes). For names, see [recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipes).

The Super bottles use [farm](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) produce. Hair, skin, underwear, and sex bottles change [appearance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Appearance). **OgrePotion** is also a short [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning). **DilutionPotion** is not a [dye](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dye). Using the bottle teaches Poison-Resistance ([manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals)).

## After the bottle

| Use | What happens |
| --- | --- |
| Double-click a red / blue / green | HP / MP / SP ([use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item); [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions)). **Insert** / **Delete** drink shop reds and blues |
| Appearance bottles | Hair, skin, underwear, or sex change |
| **InvisibilityPotion** / **UnfreezePotion** / **PowerGreenPotion** | Those named effects |
| **OgrePotion** | Short ogre [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) |
| Drag onto a shop keeper | Gold quote ([sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell)) |

Shop **BigRedPotion** is the same eat-type name. Mixing one is not a shop purchase.
