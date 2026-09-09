# Potions

This is every eat-type bottle that is **not** hunger food (**25** names). Double-click prints **You ate …** and spends the icon. For hunger food, see [food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food). For dye bottles, see [dye](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dye). For mix names, see [recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipes). For bowl ingredient slots, see [alchemy recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Alchemy-recipes). Names sit on the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items).

Helbreath **rolls** bar-potion dice onto that bar.

## How to read a row

| Column | Meaning |
| --- | --- |
| Does | Which bar or status the drink hits |
| Dice | Catalogue **NdN+B**, or the clock / cycle |
| Maximum roll | Highest possible result of the listed dice, before the current bar is capped. |
| Price | Catalogue Gold. Negative is **not for sale** |

These drinks do **not** raise [hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger). Green drinks also clear poison. **SexChangePotion** still spends if chest, arms, or pants are on ([appearance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Appearance)).

Firm-stamina adds **3**-second ticks, then caps at **600** (**30** minutes). **Songpyon** lists **900**; the window stops at **600**.

## Catalogue

| Name | Does | Dice | Maximum roll | Price | Acquisition |
| --- | --- | --- | ---: | ---: | --- |
| `AresdenMinePotion` | HP | 2d12+10 | 34 | 10 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Aresdenminepotion) |
| `BigBluePotion` | MP | 4d8+50 | 82 | 65 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Bigbluepotion) |
| `BigGreenPotion` | SP; clears poison | 4d8+50 | 82 | 65 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Biggreenpotion) |
| `BigRedPotion` | HP | 3d8+40 | 64 | 65 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Bigredpotion) |
| `BlueCandy` | MP | 4d8+200 | 232 | **2000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Bluecandy) |
| `BluePotion` | MP | 2d12+10 | 34 | 10 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Bluepotion) |
| `ElvineMinePotion` | HP | 2d12+10 | 34 | 10 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Elvineminepotion) |
| `Ginseng` | Thaw ice | Warm (listed 2d12+10 unused) | — | **600** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Ginseng) |
| `GreenCandy` | SP; clears poison | 4d8+200 | 232 | **2000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Greencandy) |
| `GreenPotion` | SP; clears poison | 2d12+10 | 34 | 10 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Greenpotion) |
| `HairColorPotion` | Cycle hair tint | Look | — | **300** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Haircolorpotion) |
| `HairStylePotion` | Cycle haircut | Look | — | **400** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Hairstylepotion) |
| `InvisibilityPotion` | Invisibility **60** s | Magic | — | **700** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Invisibilitypotion) |
| `OgrePotion` | Summon **Orge** **90** s | Magic | — | **5000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Ogrepotion) |
| `PowerGreenPotion` | Firm stamina **+300** (15 min) | Clock | — | **600** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Powergreenpotion) |
| `RedCandy` | HP | 3d8+200 | 224 | **2000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Redcandy) |
| `RedPotion` | HP | 2d12+10 | 34 | 10 | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Redpotion) |
| `SexChangePotion` | Swap sex | Look | — | **4000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Sexchangepotion) |
| `SkinColorPotion` | Cycle skin | Look | — | **500** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Skincolorpotion) |
| `Songpyon` | Firm stamina **+900** (cap **600** / 30 min) | Clock | — | **2400** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Songpyon) |
| `SuperBluePotion` | MP | 3d8+130 | 154 | **2000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Superbluepotion) |
| `SuperGreenPotion` (firm stamina) | Firm stamina **+600** ticks (**30 min**) | Clock | — | **1200** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Supergreenpotion) |
| `SuperGreenPotion` (restorative) | SP; clears poison | 4d8+130 | 162 | **2000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Supergreenpotion) |
| `SuperRedPotion` | HP | 3d8+130 | 154 | **2000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Superredpotion) |
| `UnderWearPotion` | Cycle underwear | Look | — | **4000** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Underwearpotion) |
| `UnfreezePotion` | Thaw ice | Warm (listed 2d12+10 unused) | — | **200** NFS | [Sources and availability](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Unfreezepotion) |

NFS is **not for sale**. The number is the absolute catalogue price.

**SuperGreenPotion** has two forms with the same name. Alchemy and ordinary name-based rewards produce the **firm-stamina** form. The separate restorative form restores **134–162 SP** and removes poison; its acquisition is unconfirmed. See [SuperGreenPotion](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Supergreenpotion).

## Acquisition

The starter bag writes the three **Big** bottles ([starting out](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-out)). Alchemy mixes most of the named drinks ([alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy)). **PowerGreenPotion** and **SuperGreenPotion** can also appear on a rare fishing sprite ([fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing)). **Songpyon** is a calendar leftover ([map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources)). Mine bottles have a shop price; purchase availability is unconfirmed ([find an item source](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-item)). Candies and **Ginseng** are not for sale.
