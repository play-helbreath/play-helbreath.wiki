# Item upgrades

An **upgrade** spends a stone or leftover [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) to raise a piece’s +N, rename it, or turn a hero cape into +1. How the bag strip picks a door is [Majestic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Majestic). This page is the attempt: what you drag, what is spent, and every outcome. The visual guide sits on the [upgrade dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Upgrade-dialog).

## Open and confirm

**F6**, Gizon strip, then **Normal item upgrade** or **Majestic item upgrade**. Drag a bag icon. Press **Upgrade**. The box says **Item upgrade is in process now. Wait a moment...** for about four seconds, then the world rolls.

There is no second “are you sure” box. Cancel before that wait ends.

The stone door prints **The number of upgrade(weapon): N** and **The number of upgrade(armor): N**. Zero Xelima prints **You can upgrade only armor.** Zero Merien prints **You can upgrade only weapon.**

## Materials

| Door | Spend | Who it hits |
| --- | --- | --- |
| Normal | One **StoneOfXelima** | Ordinary weapons and bows |
| Normal | One **StoneOfMerien** | Ordinary armor, hauberks, helms, and a hero cape +1 |
| Majestic | Leftover points | Majestic weapons / armor, [DK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dk-items) rename, [AngelicPandent](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel-items) |

Keepers do **not** stock the stones (catalogue price **−10000**). A [wild kill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops) can leave one (Demon / Cat tables in the game).

The two doors refuse each other’s targets (**Majestic items cannot be upgraded with this performance.** / **Normal items cannot be**).

## Ordinary stone outcomes

A success spends the stone and raises +N.

| Outcome | Line |
| --- | --- |
| Success | **Congratulation! item upgrade has been succeeded.** |
| Miss, piece stays | **Item upgrade has failed.** The stone is gone |
| Miss at +3 or higher | **Due to the failure of upgrade, the item is gone. Try next time!** Stone and piece both gone |
| Wrong family / Ancient prefix / DK clothes / Merien plate | **Upgrading the item is not possible.** Nothing spent |
| Already at the stone cap | The +N does not rise. The stone is not spent |

Ordinary weapons cap at **+7**. A crafted weapon (completion over **100**) can reach **+10**. Armor caps at **+10**. A successful armor step also raises maximum endurance by about **15%** (about **20%** on a crafted piece) and refills that much current endurance.

The first stone steps succeed often; later steps fall off sharply. Armor rolls with a doubled chance. For exact later odds, see [item-upgrade success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-upgrade-success).

An **Ancient** rare prefix cannot take a stone.

## Hero cape +1

Your bound **AresdenHeroCape** / **ElvineHeroCape**, one **StoneOfMerien**, **30** [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit), and **50** contribution become **AresdenHeroCape+1** / **ElvineHeroCape+1**. The stone is spent. The +1 cape stays bound. Short EK, short contribution, no stone, or a cape that is not yours prints **Upgrading the item is not possible.** For details, see [hero items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-items).

## Majestic points outcomes

No stones in the bag. Leftover must cover the printed **Needed upgrade point**.

| Outcome | Line |
| --- | --- |
| Success | **Congratulation! item upgrade has been succeeded.** +N rises (weapons and armor often **+2** per paid step, cap **+15**) |
| Rename | Same success, plus a new catalogue name ([DK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dk-items) flameberge → giant sword → **BlackKnightTemple**; staff → wand → **BlackMageTemple**) |
| Angel miss | **A point to upgrade items is not present** after spending **1**. The pendant stays |
| Angel success | +N or hidden Angel points up to a combined **20**. Costs **10–75** |
| Already +15 weapon / armor | **Upgrading the item is not possible any more.** |
| Not a Majestic target / not your bound piece | **Upgrading the item is not possible.** |
| Too few points | **A point to upgrade items is not present** |

A paid Majestic weapon or armor step **never** destroys the piece. How leftover is earned is [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon). The point formula is on Majestic.

For the chance and cost tables, see [item-upgrade success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-upgrade-success).
