# Magic dialog

This is the **F7** book: learned names, not the tower shop and not the F2 / F3 / F4 keys. For how a cast starts, see [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic). For how you click a target, see [targeted magic input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-magic). Named spells sit in the [spell index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells).

## What you are looking at

Press **F7** or click the Magic button. The title is **Circle One** through **Circle Ten**.

Only **learned** names appear. Unlearned slots are blank, not grey. Each circle shows up to **nine** rows. Hyphens print as spaces (**Magic-Missile** → **Magic Missile**).

A mana number sits on the right of each row. That is the live [mana cost](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs) (safe-attack and mana-save already applied).

| Color | Meaning |
| --- | --- |
| Navy | You can click it |
| White | Pointer is on that row |
| Dark / dull | Cost is above current MP. Helbreath will not start |

An empty circle prints:

**You have not learned any magic.** **You can learn magic at the Wizard Tower in town. To learn a spell you need sufficient gold and INT.**

There is no INT, Gold, or description column on this sheet. Those sit at the tower ([learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic)).

## Circles

A strip of ten marks sits near the bottom (**y 250**). Click a mark, or roll the wheel, to change circle. The wheel wraps from Ten back to One.

**Ctrl+1** … **Ctrl+0** also open that tab.

The line under the strip is **Casting Probability: N%**. It is for the open circle, not one row. Empty stamina, weather, level versus circle, Magic skill, Intelligence, and some wands move it. The floor is **1**. The cap is **100**.

## Controls

| Action | Result |
| --- | --- |
| Click a navy name | Starts that spell. Then click a target |
| Click a dull name | Nothing. |
| Circle mark / wheel / **Ctrl+N** | Change tab |
| Alchemy button (**154, 285**) | Opens the [crafting dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crafting-dialog) bowl if you know the skill and hold **AlchemyBowl** |
| **F7** / **Esc** | Close |

Clicking a name does not assign F2. Start the spell first, then [magic shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-shortcuts).

## Alchemy refuse

| Line | Why |
| --- | --- |
| **You should learn alchemy skill to use alchemy skill. Alchemy manual is purchasable in Shop.** | Alchemy mastery is **0** |
| **You need Alchemy Bowl to alchemy. It is purchasable in Shop.** | No bowl |
| **Using alchemy skill...** | The bowl window opened |
