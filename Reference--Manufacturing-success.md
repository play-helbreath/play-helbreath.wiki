# Manufacturing success

Manufacturing succeeds when you meet the recipe’s requirements, supply the ingredients, and pass a mastery roll. For listed rows, see [manufacturing recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manufacturing-recipes). For how you open the anvil, see [manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing).

## Order of checks

1. The world rolls **1d100** against your Manufacturing percent. A roll **greater than** that percent is **Failed on manufacturing item.** Parts stay.
2. Your Manufacturing mastery must meet the recipe requirement. If it does not, the attempt fails and you keep the materials.
3. Every ingredient must match the required item and quantity. A mismatch is the same fail line. Parts stay.

At Manufacturing **30**, success is **1–30**. At **100** the roll cannot miss.

A fail never spends, never adds [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn), and never stocks experience.

## Success

**Item manufacture success!** / **Success in manufacture!** The listed counts are spent. The piece goes to **F6**, or to your feet if the bag or Max.Load cannot take it (**You cannot carry anymore items.**). Parts are still spent.

[SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) **+1** only while your percent is still below that row’s **Max**. The ceiling is **2 × STR**.

Experience is **2d(requirement ÷ 4)**. A Dagger (gate **30**) stocks **2d7**. City War rates can still multiply that stock ([event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-rewards)).

## Ingot purity

An ingot or refined coal prints **The purity of product is N%.**

N is **(Manufacturing ÷ 2)** plus `1d((Manufacturing ÷ 2) + 1) − 1` ([dice notation](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Dice-notation)): **0** through that same half. At **40** that is **20–40**. At **20** that is **10–20**.

Part purity does not change this write.

## Weapon and armor completion

Those pieces print **The completion of product is N%** and are marked as custom-made.

Each ingredient has a recipe-specific material coefficient. First adjust any purity above your Manufacturing mastery: **adjusted purity = purity − floor((purity − mastery) / 2)**. Multiply each adjusted purity by its material coefficient, add the results, divide by the recipe's maximum weight, and multiply by **100**, retaining the game's integer rounding. Some advanced recipes assign a negative coefficient to a special ingredient.

Compare this combined purity with the recipe's required average.

| Mix versus average | Stored bonus | What you see |
| --- | --- | --- |
| At or below | **0** | **100%** |
| Above | The surplus as a percent of the room to **100**, capped so the surplus cannot exceed **200** | Stored bonus **+ 100** |

Endurance increases by the completion bonus percentage of its normal maximum, provided the resulting endurance is no more than **twice** that maximum. If an unusually large bonus would exceed twice the maximum, the increase is rejected and endurance remains at the normal maximum. A completion of exactly **200%** doubles endurance.

A Dagger’s average is **26**. Ordinary part purities sit under that, so most early Daggers show **100%** and keep catalogue life. Perfect **100** parts at Manufacturing **100** show **200%** and double life.

## What is not in the roll

No Charisma. No hammer endurance spend. The anvil stays. Alchemy and Crafting percents do not help.

The **4,000** ms wait is only the window ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)).
