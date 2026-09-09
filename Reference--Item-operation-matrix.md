# Item-operation matrix

Different item categories support different actions, such as equipping, using, repairing, selling, and upgrading.

**Y** means the family can do it after ordinary gates (weight, tiles, endurance). **—** means that click is not this family. **N** means the world refuses it.

There is no Destroy command. A pile leaves by drop, spend, sell, or a failed upgrade.

## Family × operation

| Family | Pick | Drop | Give | Trade | Use | Wear | Dye | Repair | Bank | Sell | Upgrade |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Equipment | Y | Y | Y | Y | — | Y | Cloth only | Tom / Shop by group | Y | Y if endurance **> 0** | Weapons / armor / some hero |
| Eat / drink | Y | Y | Y | Y | **You ate** | — | — | N | Y | Y | — |
| Consume / **Gold** | Y | Y | Y | Y | Helbreath ignores | — | — | N | Y | Gold **N**. Others Y | — |
| Arrows | Y | Y | Y | Y | Worn as ammo | Ammo | — | N | Y | Y | — |
| One-shot use | Y | Y | Y | Y | **You used** | — | — | N | Y | Y | — |
| Target use | Y | Y | Y | Y | Then a target | — | The bottle | N | Y | Y | — |
| Tools | Y | Y | Y | Y | Skill / craft | Hoe / Pick wear | — | **FishingRod** at Shop | Y | Y | — |
| Permanent **Map** | Y | Y | Y | Y | Icon stays | — | — | N | Y | N | — |
| Materials | Y | Y | Y | Y | Recipe ingredient slot | — | — | N | Y | Some NFS | Stones spend |
| Event / quest paper | Y | Y | Special | Y | Ticket / flag | Some clothes | — | N | Y | Often **N** | — |

Worn gear must [release](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Release) before drop, give, dye, or a targeted use aim. Bank takes it off for you.

Howard takes **any** family ([deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit)).

## What each column means

| Operation | Details | Shared refuse |
| --- | --- | --- |
| Pick | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) | Full bag, Max.Load, dead |
| Drop | [Drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) | Worn until released. Stacks ask quantity |
| Give | [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) | **8** / **4** tiles. Guild paper not to an NPC |
| Trade | [Exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange) | Two-sided **4+4**. |
| Use | [Use](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item) | Dead. Hands free for target / tools |
| Wear | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) | Endurance **0**, STR, level, gender, skill |
| Dye | [Dye](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dye) | Cloth / cape / boots only |
| Repair | [Repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) | Wrong keeper. Not eat / Gold / Map |
| Bank | [Deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) | Inside warehouse, **8** tiles of Howard |
| Sell | [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) | Gold. Exhausted weapon / armor. Relics |
| Upgrade | [Item upgrades](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-upgrades) | Stones or leftover Gizon. |

**You cannot sell gold.** **You cannot use it while dead.** **The item is exhausted. Fix it to use it.**

Upgrade miss can **destroy** the piece (**Due to the failure of upgrade, the item is gone.**). That is not a player Destroy click.

## Special rows

| Piece | Extra |
| --- | --- |
| **Gold** | Consume. Helbreath uses is ignored. Cannot sell Gold |
| Guild admission / dismiss paper | Give only to a player, not an NPC |
| Bound cloaks | Stay on you through death. Not a city-side wear gate |
| NFS / relic | Often **You can't sell this item.** |
| Slate on Heldenian | **You cannot use it right here.** |
| Recall after a hit | **Scrolls cannot be used until 10 seconds after taking damage.** |

Innocent war deaths only throw eat and consume ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)).

## Related reading

[item categories](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-categories) · [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item) · [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip)
