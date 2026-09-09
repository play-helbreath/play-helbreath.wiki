# Farming

**Farming** plants a seed on a farm plot, then grows it with a **Hoe**. It is not an F8 name-click. The target use is [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item). The shared fail lines are [skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution).

## Lifecycle

| Step | What you do | Details |
| --- | --- | --- |
| Learn | Use a **FarmingManual** | [Skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery); [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals) |
| Seed | **F6**, empty hands, **SeedBag(…)** | This page |
| Plant | Click a **farm plot** | This page |
| Grow | Equip **Hoe**, attack mode, click the plant | [Combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) |
| Pick | The last useful swing removes the plant | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) |
| Use | Eat it, [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) it, or mix it | [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger); [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food); [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy) |

A **0** Farming row cannot plant. Practice never writes the first percent. Use the manual.

## Prepare

Use **FarmingManual** to learn the skill. You also need a **Hoe** and a seed bag for the crop you intend to grow. The Hoe has **800 endurance** and weighs **1,000 weight units**. Listed prices are **1 Gold** for the manual, **300 Gold** for the Hoe, and **100–450 Gold** for seed bags, depending on the crop; their purchase availability is unconfirmed. **Tom** can [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) the Hoe.

Hands must be empty to use a seed (**Your hands should be free to use this item.**). Open **F6**, double-click **SeedBag(Name)**, then click a farm plot. You can still walk across those tiles ([walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability)).

Helbreath checks the **tile**.

The seed is spent only when the plant appears. A refuse keeps the bag.

## Valid land

Only designated planting plots accept seeds. The boxes are [map farms](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-farms). Four maps carry them: `arefarm`, `elvfarm`, and a field on each city street. Dungeons and Middleland do not.

A map may hold **200** plants. A new plant is displayed as **Crops** and starts with about **30** growth steps remaining.

## When a plant refuses

| Line | Meaning |
| --- | --- |
| **This is not an area to farm.** | Not a farm plot, or a crop already occupies the square |
| **Farming is not possible with your current farming skill.** | Your Farming percent is below that seed’s gate |
| **You cannot farm any more.** | This map already has **200** crops |

There is no success line. Nearby clients just see a **Crops** plant on the target.

## Ownership

Plants are not reserved for their planter. Anyone who can use a Hoe can tend or finish any plant on the map. Leaving the farm, dying, or logging out does **not** pick the plant up. It remains until harvested, destroyed, or removed by a server or map restart.

## How you grow and pick

Equip **Hoe**. **Tab** to [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode). Click the plant.

A hoe swing does nothing until **Farming is 20** and your [level](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling) is **20**. Then a useful swing can spend one growth step. The Hoe loses **1** endurance on those swings ([durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability)). A miss is silent: no chip, no step.

The plant changes look twice as it matures (near **18** and **8** steps left). A chance roll against your Farming and that seed’s gate can drop produce on those two steps (at your feet) and on the last swing (on the **crop** tile). The last swing always removes the plant, even if that roll misses.

[SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) can rise when your Farming is not far above the seed’s gate (within **10**). The ceiling is **2 × STR** ([skill mastery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery)).

A hoe swing does **not** deal Hit Point. It is not a combat land ([combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability)).

## Damage and loss

The plant has a large Hit Point pool. A land that is **not** a hoe can still wound that body. At **0** the sprite is gone, the plot opens, and the map count falls. That death does **not** drop produce.

| End | Produce? |
| --- | --- |
| Last hoe swing (step **1**) | Maybe. The plant is always gone |
| Mid-growth hoe miss | No. The plant stays |
| Non-hoe death | No. The plot frees |
| Server or map restart | No. Unharvested plants can disappear |
| A refuse at plant time | The seed stays in the bag |

A [pickaxe](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mining) is not a Hoe. Hitting a creature with either tool is ordinary combat.

## What you pick

The pile is the matching food or herb, not another seed bag. The **Farming** column is the seed’s plant gate and the crop’s hardness.

| Seed | Farming | Pile | Helbreath experience |
| --- | --- | --- | --- |
| WaterMelon | **20** | **WaterMelon** | **3–30** |
| Pumpkin | **20** | **Pumpkin** | **3–30** |
| Garlic | **30** | **Garlic** | **4–40** |
| Barley | **30** | **Barley** | **4–40** |
| Carrot | **40** | **Carrot** | **5–50** |
| Radish | **40** | **Radish** | **5–50** |
| Corn | **50** | **Corn** | **6–60** |
| CBellflower | **50** | **ChineseBellflower** | **6–60** |
| Melone | **60** | **Melone** | **7–70** |
| Tommato | **60** | **Tommato** | **7–70** |
| Grapes | **70** | **Grapes** | **8–80** |
| BlueGrapes | **70** | **BlueGrapes** | **8–80** |
| Mushroom | **80** | **Mushroom** | **9–90** |
| Ginseng | **90** | **Ginseng** | **10–100** |

## After the pile

| Use | What happens |
| --- | --- |
| Double-click from **F6** | Eat-type food ([hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger)) |
| Drag onto a shop keeper | Gold quote ([sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell)) |
| **Barley**, **WaterMelon**, **Pumpkin** in a bowl | Super bottles ([alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy)) |
| Repair the Hoe | Tom **Repair** ([repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair)) |

It is not shop produce until you [pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) the pile.
