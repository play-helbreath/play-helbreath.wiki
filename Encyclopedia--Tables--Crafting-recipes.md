# Crafting recipes

This is every World crafting recipe list row (**25** vessel names). For how you open the vessel, see [crafting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Crafting). For names, see [recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipes). For ingredient reverse, see [recipe inputs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Recipe-inputs).

These crafting recipes describe recognized item combinations, but normal crafting availability is unconfirmed. A mix without an available recipe reports **There is not enough material.**

## How a row matches

There is no F8 gate. **Try Now!** needs at least the first ingredient slot. The world looks for an **exact** part match.

Listed rows use a **70** success roll. A miss is **Crafting failed**. **StoneOfMerien** is always gone. Equip pieces and material wares can vanish if a **1–100** roll is under that row’s **Risk**. Stacked gems usually stay. Plain wares have risk **0**. A risk threshold of **10 / 20 / 30 / 40** means a **9% / 19% / 29% / 39%** conditional loss chance, because the roll must be strictly below the threshold.

A necklace success also spends **10** contribution (the same pool [hero items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-items) spend). Wares do not.

A success stocks **2–200** experience. It does not raise an F8 percent.

Wares roll a **21–100** purity. Magin jewels take purity from the wares you put in. Necklaces have no purity.

Shop starters DF+10 / DM+1 / MS10 / RM10 are **not** craft outputs.

## Necklaces (**16**)

For wear floors, see [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Unique-items): level **50** (DF / MS), **65** (DM), **30** (RM). Crafted ranks keep that floor.

| # | Result | Risk | Contrib | Parts | Then |
| --- | --- | ---: | ---: | --- | --- |
| **1** | MagicNecklace(DF+15) | 10 | 10 | MagicNecklace(DF+10) ×2, GoldNugget, SilverNugget, StoneOfMerien | Defense **+15** |
| **2** | MagicNecklace(DF+20) | 20 | 10 | DF+15, DF+10, GoldNugget, SilverNugget, StoneOfMerien | Defense **+20** |
| **3** | MagicNecklace(DF+25) | 30 | 10 | DF+20, DF+10, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Defense **+25** |
| **4** | MagicNecklace(DF+30) | 40 | 10 | DF+25, DF+10, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Defense **+30** |
| **5** | MagicNecklace(DM+2) | 10 | 10 | MagicNecklace(DM+1) ×2, GoldNugget, SilverNugget, StoneOfMerien | Physical **+2** |
| **6** | MagicNecklace(DM+3) | 20 | 10 | DM+2, DM+1, GoldNugget, SilverNugget, StoneOfMerien | Physical **+3** |
| **7** | MagicNecklace(DM+4) | 30 | 10 | DM+3, DM+1, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Physical **+4** |
| **8** | MagicNecklace(DM+5) | 40 | 10 | DM+4, DM+1, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Physical **+5** |
| **9** | MagicNecklace(MS12) | 10 | 10 | MagicNecklace(MS10) ×2, GoldNugget, SilverNugget, StoneOfMerien | Mana-save **12%** |
| **10** | MagicNecklace(MS14) | 20 | 10 | MS12, MS10, GoldNugget, SilverNugget, StoneOfMerien | Mana-save **14%** |
| **11** | MagicNecklace(MS16) | 30 | 10 | MS14, MS10, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Mana-save **16%** |
| **12** | MagicNecklace(MS18) | 40 | 10 | MS16, MS10, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Mana-save **18%** |
| **13** | MagicNecklace(RM15) | 10 | 10 | MagicNecklace(RM10) ×2, GoldNugget, SilverNugget, StoneOfMerien | Magic-Resist **+15** |
| **14** | MagicNecklace(RM20) | 20 | 10 | RM15, RM10, GoldNugget, SilverNugget, StoneOfMerien | Magic-Resist **+20** |
| **15** | MagicNecklace(RM25) | 30 | 10 | RM20, RM10, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Magic-Resist **+25** |
| **16** | MagicNecklace(RM30) | 40 | 10 | RM25, RM10, GoldNugget, SilverNugget, StoneOfMerien, Crystal | Magic-Resist **+30** |

## Wares (**9**)

No contribution. Plain wares risk **0**. Magin jewels risk **30**.

| # | Result | Risk | Parts | Then |
| --- | ---: | ---: | --- | --- |
| **17** | DiamondWare | 0 | Crystal, Diamond ×2 | Next Magin mix |
| **18** | RubyWare | 0 | Crystal, Ruby ×2 | Next Magin mix |
| **19** | SapphireWare | 0 | Crystal, Sapphire ×2 | Next Magin mix |
| **20** | EmeraldWare | 0 | Crystal, Emerald ×2 | Next Magin mix |
| **21** | CrystalWare | 0 | Crystal ×3 | Next Magin mix |
| **22** | MaginDiamond | 30 | DiamondWare ×2, CrystalWare, StoneOfMerien | Neck jewel |
| **23** | MaginRuby | 30 | RubyWare ×2, CrystalWare, StoneOfMerien | Neck jewel |
| **24** | MagicEmerald | 30 | EmeraldWare ×2, CrystalWare, StoneOfMerien | Neck jewel |
| **25** | MagicSapphire | 30 | SapphireWare ×2, CrystalWare, StoneOfMerien | Neck jewel |

`MaginDiamond` / `MaginRuby` are the original spellings. `MagicEmerald` / `MagicSapphire` do not use the Magin prefix.

For wares also, see [materials](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Materials). For magin names, see [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Unique-items).

## After the piece

| Result | Details |
| --- | --- |
| Crafted necklace | [Unique items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Unique-items); [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) |
| Ware | Next Magin mix; [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) |
| Magin jewel | [Unique items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Unique-items); [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) |

Spent contribution does not come back on a later fail.
