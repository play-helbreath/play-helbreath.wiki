# Item categories

Every bag icon is one **item**. Categories are how the world decides what a double-click does, whether a stack shares a count, and which deaths can throw that icon ([drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)). Named rows live in the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items) (**560** unique names).

Shared numbers (weight, price, endurance) are [item properties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-properties).

## The families

| Family | What you do | Helbreath type in the catalogue | Index |
| --- | --- | --- | --- |
| **Equipment** | Wear it on the F5 doll or your figure | Equip | [Weapons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Weapons), [armor](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Armor), [clothing](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Clothing), [shields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shields), [bows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bows), [wands](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Wands), jewelry |
| **Eat / drink** | Double-click. The count falls. Helbreath prints **You ate …** | Eat | [Food](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food), [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions) |
| **Consume stacks** | Same bag count, not always food. **Gold** is this type | Consume | Gold, many ores, hides, harvest |
| **Arrows** | Worn as ammo for a bow | Arrow | [Arrows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Arrows) |
| **One-shot use** | Double-click spends it. **You used …** | Use-deplete | [Manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals), [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls), some tickets |
| **Target use** | Double-click, then click a tile or another icon | Use-deplete-target | Dyes, seed bags, [war flags](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-items) |
| **Tools** | Open a skill or craft window, or start fishing | Skill / skill-dialog | [Tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools) |
| **Permanent use** | Double-click. It is not spent | Permanent-use | **Map** |
| **Materials** | Sit in the bag for craft recipes | Material (and many consume rows) | [Materials](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Materials), monster parts |

**Quest** and **event** pieces are not a separate catalogue type. They are tickets, flags, slates, costumes, and prizes that a quest or war asks for. Browse [quest items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-items) and [event items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-items).

## Shared category behavior

| Rule | Who it hits |
| --- | --- |
| The bag is one picture of icons | Every family |
| Double-click wears equipment and uses the rest | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip), [use](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item) |
| Eat and consume rows can stack; equipment usually cannot | Later inventory pages |
| Innocent war deaths only throw eat and consume rows | [Death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops) |
| You cannot use or wear while dead | [Death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution) |
| Howard will take any family | [Deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) |

A **RedPotion** is eat, not “potion type.” A **Dagger** is equip. **Gold** is consume. Do not guess from the English word alone.
