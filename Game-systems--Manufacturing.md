# Manufacturing

**Manufacturing** smelts ore into ingots, then builds a weapon or a mail piece on a **ManufacturingHammer** (the smith’s anvil). It is not an F8 name-click. The setup lines are [skill selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-selection). Using the hammer is [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item). The visual guide sits on the [crafting dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crafting-dialog).

## Lifecycle

| Step | What you do | Details |
| --- | --- | --- |
| Learn | Use a **ManufacturingManual** | [Skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery); [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals) |
| Hammer | Empty hands, **ManufacturingHammer** | This page |
| Refine | Ore and coal into ingots | [Manufacturing recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manufacturing-recipes); [mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining); [materials](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Materials) |
| Build | Pick a name, fill slots, wait | [Manufacturing recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manufacturing-recipes) |
| Use | Wear it or [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) it | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) |

A **0** Manufacturing row cannot open the list. Practice never writes the first percent. Use the manual.

## How you start

Learn Manufacturing (a **ManufacturingManual** from Blacksmith, or later practice). Catalogue price is **1**. **ManufacturingHammer** is the anvil (price **1500**, endurance **300**, weight **2000**) on [tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools). The live refuses say both are purchasable in Blacksmith. The hammer is not spent.

Hands empty. Double-click **ManufacturingHammer**, or press **Manufacture** on **F6** while a hammer with endurance left is in the bag.

| Line | Meaning |
| --- | --- |
| **You should learn manufacturing skill to use this item..** | Hammer click; Manufacturing is **0** (two dots) |
| **To manufacture item, skill of manufacturing weapon-armor need to be learned.** / **The manufacturing manual is purchasable in Blacksmith.** | F6 strip; Manufacturing is **0** |
| **You need Smiths Anvil to manufacture item. It is purchasable in Blacksmith.** | F6 strip; no live hammer |
| **Using a manufacturing skill...** | The recipe list opened |

The list is only recipes whose Manufacturing gate you already meet. A name in **blue** means the bag already has the parts. Grey parts are still missing. **Select an item you want to manufacture.**

The hammer is not spent.

## How a build runs

Pick a name. Drag the listed parts into the six ingredient slots. **Manufacture** stays dark until every ingredient slot that the recipe needs is filled. **Back** returns the parts.

The window then says **Manufacturing the items....** / **Please wait until manufacture finishes.** **4,000** ms later the world rolls **1–100** ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)). A roll above your Manufacturing percent fails, even with the right parts.

| Line | Meaning |
| --- | --- |
| **Failed on manufacturing item.** / **Failed on manufacture..** | The roll missed, or the slots were wrong |
| **Item manufacture success!** / **Success in manufacture!** | The parts are gone |

A fail keeps every part. A success spends the recipe counts. [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) rises by **1** only while your Manufacturing is still below that recipe’s **max** percent. Experience is **2d(gate ÷ 4)** ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)).

An **ingot** or refined coal shows **The purity of product is N%.** A weapon or mail piece shows **The completion of product is N%.** Those pieces are custom-made (color **2**). Better part purity raises completion and endurance; a part whose purity is above your Manufacturing is pulled halfway back toward your percent.

The piece goes to **F6**, or to your feet if the bag or [weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) cannot take it.

For every ingredient slot list, see [manufacturing recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manufacturing-recipes). For names, see [recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipes).

Ore and coal from [mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining) become the ingots later rows spend. **+1** spends **BlondeIngot**. **+2** spends **MithralIngot** and **CyclopsHandEdge**. Make the **(M)** or **(W)** mail row that matches your body. Wizard and knight **(W)** parts are not the same as **(M)**.

## After the piece

| Use | What happens |
| --- | --- |
| Wear a weapon or mail | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip). Custom-made color **2** |
| Drag onto **Tom** | Gold quote ([sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell)). Completion and endurance change a weapon quote ([prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices)) |
| Repair later | Tom **Repair** ([repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair)) |
| Spend an ingot on a later row | Back on this anvil |

The ceiling is **2 × STR** ([skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery)). SSN stops on a recipe once you pass that row’s **max**.

There is no in-game book besides the anvil list. Names whose gate you do not meet stay hidden.
