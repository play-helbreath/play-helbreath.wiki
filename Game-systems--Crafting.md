# Crafting

**Crafting** mixes gems, wares, and necklaces in a **CraftingVessel**. It is **not** an F8 skill and it does not use Alchemy or Manufacturing mastery. The vessel is a bag tool ([use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item)). The visual guide sits on the [crafting dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crafting-dialog).

The crafting window and named combinations exist, but normal crafting availability is unconfirmed. If the server offers no matching recipe, the mix reports **There is not enough material.** See [recipe ingredients](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipe-inputs) for the named combinations.

## Lifecycle

| Step | What you do | Details |
| --- | --- | --- |
| Tool | Empty hands, **CraftingVessel** | This page |
| Parts | Shop starter necks, [mine](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining) gems, upgrade stones | [Item upgrades](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-upgrades); [materials](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Materials) |
| Mix | six ingredient slots, **Try Now!** | [Crafting recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Crafting-recipes) |
| Pay | **10** contribution on a necklace success | [Hero items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-items) |
| Use | Wear the neck or keep the ware | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) |

There is no manual and no mastery check. A **0** Alchemy or Manufacturing row does not block this window.

## How you start

**CraftingVessel** is the tool (price **1000**, endurance **300**, weight **700**) on [tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools). The Shop contents file is missing, so this page does not invent the Trade list. The vessel is not spent.

Hands empty. Double-click **CraftingVessel** (**Initiating item Crafting...**).

There is no in-game recipe book. You match the six ingredient slots to a [crafting recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Crafting-recipes) row.

Put parts in the slots. **Try Now!** needs at least the first ingredient slot. The window says **Crafting the item in progress**, then **Creating...**, and **4,000** ms later the mix is sent ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)).

**MagicNecklace(DF+10)** / **(DM+1)** / **(MS10)** / **(RM10)** are the starting necklaces. Purchase availability is unconfirmed; consult their [item entries](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Index) for documented drops. Stones are [upgrade](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-upgrades) drops, not a shop row. Gems come from [mining](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining) gem veins.

## What the mix can answer

| Line | Meaning | Parts |
| --- | --- | --- |
| **There is not enough material** | No recipe matches those slots | Kept |
| **There is not enough Contribution Point** | A necklace was in a ingredient slot and you have fewer than **10** contribution | Kept |
| **Crafting failed** | The **1–100** roll missed (listed recipes use **70**) | See below |
| **Item manufacture success!** | The new piece is in **F6** (or at your feet) | Spent |

A necklace mix also spends **10** contribution on success (the same pool [hero items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-items) spend). Wares do not.

A miss does **not** always keep the parts. **StoneOfMerien** is always gone. Equip pieces and material wares can vanish if a **1–100** roll is under that recipe’s risk (**10–40** on necklace steps, **30** on Magin jewels, **0** on plain wares). Stacked gems usually stay.

A success stocks **2–200** experience ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)). It does not raise an F8 percent.

Wares roll a **21–100** purity. Magin jewels take their purity from the wares you put in. Necklaces have no purity.

For every ingredient slot list, see [crafting recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Crafting-recipes). For names, see [recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipes).

Necklaces spend **StoneOfMerien**, **GoldNugget**, **SilverNugget**, and a weaker necklace of the same family. Higher steps also ask for **Crystal**. Wares do not spend contribution.

## After the piece

| Use | What happens |
| --- | --- |
| Wear a necklace | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) neck slot |
| Keep a ware | Next Magin mix, or [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) |
| Spend a crafted neck | The next step of the same family |

There is no F8 ceiling. Contribution you already spent does not come back on a later fail.
