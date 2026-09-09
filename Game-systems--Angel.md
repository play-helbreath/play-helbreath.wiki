# Angel

**Angel** is a worn **AngelicPandent** (STR / DEX / INT / MAG) that adds a bonus to one attribute and draws a small **Tutelary Angel** beside you. For that follower, see [aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects). The Helbreath Command Hall calls the buy **Receive a Tutelary Angel**. The item name in the bag keeps the catalogue spelling **AngelicPandent**.

## How you start

1. Reach leftover [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) of at least **5** (after level **180**).
2. Talk to **Gail** in the Command Hall (`CmdHall_1` Aresden, `CmdHall_2` Elvine). The talk box titles him **Heldenian staff officer**. Pick **Trade**.
3. Choose **Receive a Tutelary Angel**.
4. Read **5 magesty points will be deducted upon receiving the Pendant of Tutelary Angel.** and **Item upgrade point: N**.
5. Pick **Tutelary Angel (STR / DEX / INT / MAG)**. Lines stay dull until leftover is **5** or more.

Success puts **AngelicPandent(…)** in the bag and spends **5**. A full bag prints the ordinary cannot-carry line, keeps the points, and leaves the pendant at your feet ([angel items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel-items)). The client also has Tutelary received / failed chat lines; this Helbreath server path uses the item-obtained notify instead.

Heldenian teleport, hired soldiers, and flags on the same Gail menu are [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall). You do not need a war running to buy a pendant.

You may hold more than one unused pendant. Only one neck piece can be worn.

## Wear it

Drag the pendant onto the character window. Its place is the **left finger**, not the necklace slot ([equipment positions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-positions)). A matching Tutelary Angel sprite follows you so others can see which flavor is on.

**F5** paints the matching attribute **blue** and prints placed + Angel (not a seventh spent point). For placed limits, see [attribute limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-limits). [Derived](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics) Hit Point, Mana Point, stamina, carry, defense ratio, and the other attribute gates use that total.

A fresh +0 piece already turns the F5 number blue. The Helbreath window adds **1** at +0. The live Helbreath server bonus is the upgrade step itself (**0** until the first successful Majestic step).

**Intelligence** in the game also counts Angel INT for [study and cast](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic). Spells you already parked for low INT can become castable while the INT pendant is on.

[Skill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery) ceilings use the Angel total. Putting the pendant on can jump the matching F8 percents to **2 ×** the new total (capped at **100**), except a skill already at 100. Taking it off puts those rows back to **2 ×** the bare attribute — a 100 can fall.

## How it advances

The same unspent-point pool upgrades the pendant in the [Majestic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Majestic) window. Costs start at **10** and can reach **75**. A step succeeds **70%** of the time; a miss spends **1** and keeps the pendant. Visible +N stops at **15**; further steps still add Angel points up to a combined **20**.

That loop, the fail lines, and the stone door stay on the Majestic page.

## How it ends

Unequip, bank, or lose the pendant: the follower leaves, F5 goes brown again, Angel totals return to **0**, and parked INT spells fall back to your placed Intelligence.

The pendant is an ordinary bag item once bought. It is not unique to your character id. A second **left-finger** piece replaces it. A necklace can stay on.

Destroying the item ends the bonuses. For death and transfer, see [angel items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel-items).
