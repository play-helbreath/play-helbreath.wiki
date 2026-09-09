# Drop probabilities

A creature can award items at two different moments: on the killing blow and when its corpse disappears. These checks are separate, and a kill may yield several items or nothing. The [drop index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Drop-tables) links each creature to its documented rewards and exact corpse-drop odds.

## Sources

| Reward check | When it occurs | Possible result |
| --- | --- | --- |
| Shared hunting reward | A qualifying player delivers the killing blow | Gold, consumables, tablet pieces, upgrade stones, or equipment with rare properties |
| Creature material | The corpse disappears | A part associated with that creature |
| Special corpse reward | The corpse disappears | A species-specific item, subject to several probability checks |
| Boss reward placement | Wyvern, Fire-Wyvern, or Abaddon disappears | Several possible nearby item or Gold piles |

Summoned creatures and other ineligible targets do not produce ordinary hunting rewards. See [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops) for eligibility. Player deaths follow separate [death-drop rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Death-drop-rules).

## Farm branch (killing blow)

The shared hunting reward begins with a roll from **1 to 10,000**. The result must reach or exceed a threshold:

| Killer's side | Threshold | Chance to enter the reward selection |
| --- | ---: | ---: |
| Matches the last Heldenian winner | 3,500 | **65.01%** |
| Does not match | 6,500 | **35.01%** |

The war need not be active. When no winning city is recorded, neutral travelers match the unset side and receive the higher chance.

After passing that first check, a fresh roll selects Gold with **35%** probability. If it does not select Gold, another independent roll chooses a standard pack or a valuable pack with equal probability.

| Selection | Chance after entry | Chance per otherwise eligible kill at the lower entry rate |
| --- | ---: | ---: |
| Gold | **35%** | **12.2535%** |
| Standard pack | **32.5%** | **11.37825%** |
| Valuable pack | **32.5%** | **11.37825%** |

Selecting a pack does not guarantee an item: some pack results or creature-specific selections produce nothing. Failing the first entry check does not prevent a later corpse reward.

Gold quantity is a random integer from **1** through **experience dice count × 25**, plus the experience dice count. Worn **Add Gold** increases that quantity by its percentage.

### Standard pack

Roll from **1 to 12,000**:

| Roll | Result |
| ---: | --- |
| 1–3,000 | GreenPotion |
| 3,001–4,000 | RedPotion |
| 4,001–5,500 | BluePotion |
| 5,501–7,000 | BigGreenPotion |
| 7,001–8,500 | BigRedPotion |
| 8,501–9,100 | BigBluePotion |
| 9,101–9,800 | PowerGreenPotion or GreenPotion, equally likely |
| 9,801–10,000 | Each of the four tablet corners and ZemstoneofSacrifice has a **1/6** chance; StoneOfXelima and StoneOfMerien each have a **1/12** chance |
| 10,001–12,000 | In December: RedCandy, BlueCandy, GreenCandy, or RedPotion, equally likely, from any eligible creature. Outside December, a reliable result for this seasonal selection is unconfirmed. |

### Valuable pack

The creature determines the equipment selection tier. A fresh roll chooses the weapon group with **60%** probability; the remainder selects armor or a wand. The selected group then chooses among its tier's items. A creature without a matching equipment tier yields no valuable item.

A primary rare property is assigned. A secondary property is added on rolls **6,000–10,000** out of **1–10,000**, a **40.01%** chance. Grades come from a separate weighted selection; the lowest two equipment tiers cap the grade at **7**. See [rare items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items).

<a id="named-list-fade"></a>
<a id="type-1"></a>
<a id="type-2"></a>

## Special corpse rewards

Ordinary special corpse rewards require several checks. These can include selecting the special-reward slot instead of a creature-material slot, passing a common rare check, passing a species-specific check, selecting one candidate item, and passing that item's extra check.

The common rare check is **1 in 65**, improved to **1 in 55** on Middleland. Passing it does not guarantee a reward. Creature-specific selection and extra checks still apply. Hellclaw and Tigerworm use separate weighted selections with **20,000** and **12,500** possible outcomes respectively; the common rare check does not apply to them.

Multiply independent chances in sequence. For example, a **1/2** slot selection followed by the **1/65** common check, **1/250** species check, **1/6** candidate selection, and **1/5** item check gives **1/975,000** overall. Replacing **1/65** with **1/55** gives **1/825,000** on Middleland. These are the documented chances for a Skeleton's PlatinumRing reward.

The exact combined odds are listed in each creature's **Corpse rewards** section. They already include the material-versus-special slot selection; do not multiply that selection again. The [drop tables](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Drop-tables) provide links to all creatures and items.

## Creature parts (fade)

A creature often chooses one material or special-reward slot before rolling its drop chance. Examples:

| Creature | Material chance per eligible corpse |
| --- | --- |
| Slime | SlimeJelly: **1/25** |
| Giant-Ant | AntLeg: **1/27**; AntFeeler: **1/30** |
| Skeleton | SkeletonBones: **1/40** |
| Clay-Golem | LumpofClay: **1/60** |

The two Giant-Ant material outcomes are mutually exclusive. The remaining slot can attempt a special reward. The creature entry distinguishes a zero-probability or unconfirmed source from a documented drop.

## Leftover Gold

Liche, Demon, and Unicorn can leave Gold when their corpse reward produces no item. The preliminary quantity is a random integer from **1** through **experience dice count × 4**, plus the experience dice count, then reduced by one third using integer rounding.

## Boss spray

Wyvern and Fire-Wyvern can attempt **15** nearby reward placements; Abaddon can attempt **20**. Failed placement on a blocked tile produces no pile.

Their item selections differ. Wyvern uses the common fallback rewards and Gold. Fire-Wyvern and Abaddon also have distinct special item selections. Do not assume that a unique item associated with one boss is available from the others. See their canonical entries through [drop tables](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Drop-tables).

## Calendar pack

No additional seasonal Middleland reward is confirmed in ordinary play. Server-organized seasonal rewards depend on the announced event.

## Ownership and stacking

Ground items have no exclusive killer reservation. Anyone may [pick them up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up). A tile holds **12** piles; placing another removes the oldest pile. There is no guaranteed two-minute expiry. See [ground-item aging](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging).
