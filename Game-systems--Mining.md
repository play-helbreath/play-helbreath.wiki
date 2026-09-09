# Mining

**Mining** is a pickaxe **swing** on a mineral vein, not an F8 name-click. The vein is a [dynamic object](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects) (`mineral1` / `mineral2`). The vein locks the tile ([walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability)). The shared F8 lock is [skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution) only if you use a skill tool; this swing is attack mode. Catalogue **Value2 6** does not run ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)).

## Lifecycle

| Step | What you do | Details |
| --- | --- | --- |
| Learn | Use a **MiningManual** | [Skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery); [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals) |
| Tool | Equip **PickAxe**, **Tab** to attack | [Combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) |
| Target | Click a vein in a dungeon | This page |
| Hit | A silent success drops a pile at your feet | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) |
| Use | [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) it or smelt it | [Manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing); [materials](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Materials) |

A **0** Mining row cannot start. Practice never writes the first percent. Use the manual.

## Prepare

**MiningManual** teaches the F8 row (**Skill(Mining): You have learned a new ability!**). Catalogue price is **1**. **PickAxe** is a right-hand tool (price **500**, endurance **1000**, appearance **25**) on [tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools). Both names are for-sale rows. The smith contents file is missing, so this page does not invent Tom’s Trade list. [Tom](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith) repairs the pickaxe.

Wear the pickaxe. **Tab** to [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode). Click the vein.

Mastery **0**, peace mode, or any other weapon: the swing is an ordinary hit and the vein does not give ore.

Invisibility ends when the mine check runs.

Hitting a creature with a pickaxe does **not** train Mining ([melee](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Melee-weapon-combat)). That land can still chip the pickaxe ([combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability)). A vein swing does **not**.

## Where the veins are

Veins appear only on maps that list **mineral-point** tiles, **max-mineral**, and **mineral-generator**. The second generator number is the vein-type cap (**4** = rock only; **6** = rock and gem):

| Map | Cap | Types |
| --- | ---: | --- |
| Aresden Dungeon (`aresdend1`) | **26** | Rock (1–4) |
| Elvine Dungeon (`elvined1`) | **26** | Rock (1–4) |
| Middleland Dungeon (`middled1n`) | **4** | Rock (1–4) |
| Middleland Dungeon (`middled1x`) | **30** | Rock and gem (1–6) |
| Dungeon Level 2 (`dglv2`) | **39** | Rock and gem (1–6) |

Exact tiles are [map minerals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-minerals). Farms, city streets, and deeper dungeon floors in the game do **not** grow veins.

Helbreath rolls a new vein about every **10** seconds while a map is under its cap ([respawn timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Respawn-timing)). A vein sits until its hits are spent.

A living vein closes its tile. When the last hit lands, the sprite goes and the tile opens.

## The success roll

Helbreath subtracts the vein’s **difficulty** from your Mining percent (floor **1**), then rolls **1–100**. A miss is silent. No pile. The vein keeps its remaining hits.

A hit adds [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) **1**. The ceiling is **2 × STR** ([skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery)).

There is no **You succeeded in using the ability!** line. Nearby clients see an ordinary drop sprite.

## What drops

The pile lands at **your** feet. Rock sprites are types **1–4**. Gem sprites are types **5–6** (only on the level **6** maps).

| Vein | Hits | Difficulty | Usual pile | Rare pile |
| --- | ---: | ---: | --- | --- |
| Rock (common) | **20** | **10** | **Coal** | **IronOre**, **BlondeStone** |
| Rock | **15** | **15** | **Coal**, **IronOre** | **GoldNugget**, **SilverNugget** |
| Rock | **10** | **20** | **IronOre** | **Coal**, silver |
| Rock | **8** | **50** | **Coal**, **IronOre** | **GoldNugget**, **SilverNugget**, **Mithral** |
| Gem | **6** | **70** | **Crystal** | **Sapphire** |
| Gem | **4** | **90** | **Crystal** | **Emerald**, **Ruby**, **Sapphire**, **Diamond** |

Experience is a small dice in the game (often **1–3**; gems pay more).

Ores and gems have **negative** catalogue prices: the Shop will not sell them. [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) still pays half the absolute price.

## When the vein ends

Each success spends **one** hit. At **0** the sprite goes and the tile opens. A miss does not spend a hit.

There is no separate interrupt line. Walk away and the vein stays for the next pickaxe.

Ordinary ground never becomes a vein. You cannot mine a wall or an empty floor.

## After the pile

| Use | What happens |
| --- | --- |
| [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) | The pile is yours. A full bag is a pick-up refuse |
| Drag onto **Tom** or **ShopKeeper-W** | Gold quote ([sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell); [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices)) |
| **Coal** / **IronOre** / nuggets / **Mithral** on an anvil | [Manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing) (**SuperCoal**, ingots, then weapons) |
| **Crystal** / **Sapphire** in a [CraftingVessel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Crafting) | Wares |
| Repair the pickaxe | Tom **Repair** ([repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair)) |

It is not shop ore until it is in the bag.
