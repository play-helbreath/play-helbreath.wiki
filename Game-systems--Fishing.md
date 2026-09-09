# Fishing

**Fishing** is a rod on **water**. Ordinary water drops **Fish**. A placed sprite opens a chance window and can drop a named carp, a bream, or a rare pile. Eating the catch is [hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger). The shared lock and fail line are [skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution).

## Lifecycle

| Step | What you do | Details |
| --- | --- | --- |
| Learn | Use a **FishingManual** | [Skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery); [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals) |
| Tool | Carry a **FishingRod** | This page; [durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability) |
| Target | Stand on land, use the rod, click water | [Skill selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-selection) |
| Wait | **You are using a skill...** for **6** seconds | [Skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays) |
| Catch | Pick up the pile at your feet | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) |
| Use | Eat it, [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) it, or spend **Salmon** | [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger); [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy) |

A **0** Fishing row cannot start. Practice never writes the first percent. Use the manual.

## Prepare

**FishingManual** teaches the F8 row (**Skill(Fishing): You have learned a new ability!**). Catalogue price is **1**. **FishingRod** is the tool (price **100**, endurance **200**, weight **300**) on [tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools). Both names are for-sale rows. The Shop contents file is missing, so this page does not invent the Trade list. [ShopKeeper-W](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper) repairs the rod.

Use the rod from **F6**, then click a water tile you can see. Wear nothing special. Hands do not have to be empty.

The rod loses **1** endurance when the use is accepted. The last point is spent and the gather does **not** start ([durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability)).

Mastery **0**, a target that is not water, or a rod already in use: the wait ends as a fail (**You failed the ability attempt.**).

## Where the water is

Any [water](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) tile can take an ordinary cast. You stand on walkable ground and click the water. Walking onto water is refused.

A **placed** sprite only appears on maps that list **fish-point** tiles and a **max-fish** cap. The sprite is a [dynamic object](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects) (`fish` or `fish-object`). Exact tiles are [map fishing](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-fishing).

| Map | Cap |
| --- | ---: |
| Aresden Farm (`arefarm`) | **14** |
| Elvine Farm (`elvfarm`) | **14** |
| Aresden city (`aresden`) | **25** |
| Elvine city (`elvine`) | **25** |
| Middleland (`middleland`) | **20** |
| Bleeding Island (`bisle`) | **10** |

Other maps have water you can still cast on; they do not grow sprites.

Helbreath rolls a new sprite about every **4** seconds while a map is under its cap ([respawn timing](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Respawn-timing)). A sprite lasts **10**, **20**, or **30** minutes, then leaves.

## The wait (ordinary water)

**You are using a skill...** for **6** seconds ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)). Then Helbreath rolls **1–105** against your Fishing percent. Even **100** can miss.

A success adds [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) **1**. The ceiling is **2 × DEX** ([skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery)).

No fish sprite within **2** tiles of the target: one **Fish** lands at **your** feet, not on the target. **You were successful on fishing!!!** Experience is **2–10** in the game (**2d5**).

Ordinary water never empties. Cast again.

## A placed fish

The chance window is [event fish](https://github.com/play-helbreath/play-helbreath/wiki/Events--Event-fish). The visual guide sits on the [fishing dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fishing-dialog). If a fish (or floating-item) sprite sits within **2** tiles of the target, Helbreath opens that window instead: **Started to fish...**

The chance bar moves about every **4** seconds as your Fishing percent fights that fish’s difficulty. Click the pull: **Attempting to Fish....**

Up to **30** players can hook the same sprite. The first successful pull takes it.

| Result | Line |
| --- | --- |
| You win the chance roll | **You were successful on fishing!!!** The named pile lands at your feet. Experience is **difficulty d6**. SSN adds the difficulty |
| You miss | **You failed to fish...** |
| You walk, or something breaks the lock | **You can't fish anymore because you were disturbed!** |
| Another player pulled it first | **The other player took first the fish. What a pity it is!** |
| The sprite timed out | **You can't fish anymore. The fish left!** |

Helbreath walking cancels a gathering lock even if the step is refused ([walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking)).

## What the pile is

Ordinary water is always **Fish**. A placed sprite is usually one of these eat-type names:

**RedCarp**, **GreenCarp**, **GoldCarp**, **CrucianCarp**, **BlueSeaBream**, **RedSeaBream**, **Salmon**, **GrayMullet**.

Rare floating rewards include **PowerGreenPotion**, **SuperGreenPotion** ([potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions)), **LongSword+2**, **Scimitar+2**, **Rapier+2**, **Flameberge+2**, **WarAxe+2**, **Ruby**, or **Diamond**. Those use a floating-item sprite, not the fish sprite. A Dagger+2 roll exists in the game; this catalogue has no item **5**, so that roll creates nothing.

The pile is on the ground until you [pick it up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up). A full bag is a pick-up refuse, not a silent miss. It is not shop stock until it is in the bag.

Named carps and breams have **negative** catalogue prices: the Shop will not sell them. [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) still pays half the absolute price. Ordinary **Fish** is a Shop food row (catalogue **30**).

## After the catch

| Use | What happens |
| --- | --- |
| Double-click from **F6** | Eat-type food. **You ate Name.** Hunger rises ([hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger)). **Fish** is **4d8+10**. Dice on [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food) |
| Drag onto **ShopKeeper-W** | Gold quote ([sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell); [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices)) |
| **Salmon** in an [AlchemyBowl](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy) | One ingredient slot of **UnderWearPotion** |
| Repair the rod | Shop **Repair** ([repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair)) |

Shop **Fish** on the Trade list is the same eat-type name. It is not a catch until you fish one.

A dead rod (endurance **0** after the last accepted use) starts nothing. Buy another, or repair before that click.
