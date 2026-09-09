# Crafting dialog

This is the shared **recipe window**: the Alchemy bowl, the smith list, and the vessel. For how each mix is judged, see [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy), [manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing), and [crafting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Crafting).

## How a window opens

Hands must be empty. A skill already running closes this family.

| Tool | How you open it | First line |
| --- | --- | --- |
| **AlchemyBowl** | Double-click, or the F7 / F8 pot | **Using alchemy skill...** |
| **ManufacturingHammer** | Double-click, or F6 **Manufacture** | **Using a manufacturing skill...** |
| **CraftingVessel** | Double-click | **Initiating item Crafting...** |

A **0** Alchemy or Manufacturing row refuses that tool. The vessel has no mastery gate.

The box parks at **100, 60** (**258×339**). You can drag it.

## Alchemy bowl

six ingredient slots. Drag or double-click parts into them. There is no in-game recipe book.

**Try Now!** starts the mix even if a ingredient slot is empty. The event list prints **Mixing a potion...** The button becomes **Creating...** for about **5** seconds. The bowl wobbles. Then the window closes.

| Line | Meaning |
| --- | --- |
| **Incorrect ingredients to mix the potion.** | No recipe |
| **Your alchemy level is too low to mix the potion.** | Gate missed |
| **You failed on mixing a potion.** | The roll missed |
| **You successfully mixed a potion!** | The bottle is made |

A refuse keeps every part.

## Smith list

**Name** and **Max.Skill**. Up to **13** rows. Blue means the bag already has the parts. Dark means parts are still missing.

**Select an item you want to manufacture.**

Click a name. The next page shows **Skill level: N/N**, **Ingredients Needed:** (grey if missing), and six ingredient slots.

**MANUFACTURE** stays dark until every needed ingredient slot is filled. **Back** returns the parts to the list.

Then **Manufacturing the items....** / **Please wait until manufacture finishes.** About **4** seconds.

| Line | Meaning |
| --- | --- |
| **Failed on manufacturing item.** / **Failed on manufacture..** | The roll missed, or the slots were wrong |
| **Item manufacture success!** / **Success in manufacture!** | Parts are gone |
| **The purity of product is N%.** | An ingot or refined coal |
| **The completion of product is N%.** | A weapon or mail piece |

A fail keeps every part.

## Vessel

The same six ingredient slots art as the bowl. **Try Now!** needs at least the first ingredient slot. Empty: **There is not enough crafting materials. Please put in more materials.**

A good click prints **Crafting the item in progress**, then **Creating...** for about **5** seconds.

| Line | Meaning |
| --- | --- |
| **There is not enough material** | No recipe |
| **There is not enough Contribution Point** | A necklace mix under **10** |
| **Crafting failed** | The roll missed |
| **Item manufacture success!** | The new piece is in **F6** |

This game server has no live crafting rows, so a stock mix answers the material line.
