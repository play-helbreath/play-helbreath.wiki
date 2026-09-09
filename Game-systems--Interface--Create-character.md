# Character creation screen

This is the **name, look, and 70-point** form after the roster. For how you open it, see [create a character from the roster](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#create-character-roster). For the name rule, see [choose a character name](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#character-name). For the five look rows, see [character appearance](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#appearance). For the pool, see [allocate starting attributes](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-attributes). For the three class buttons, see [beginner archetypes](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#archetypes).

## What you are looking at

A **640×480** new-character art. The name box is on the left. Five look rows sit under it. Six attribute rows sit under those. A walking preview stands on the right with **Hit Point**, **Mana Point**, and **Staminar Point**. Five buttons sit on the bottom row.

Opening the screen picks a random look. Every attribute starts at **10**. A grey **Helbreath** mark sits in the lower left. The main-menu author credits do **not** appear here.

Watch all six attribute values: they must total **70** before character creation succeeds.

There is **no** city pick here.

## The six focuses

Focus starts on the **name**. **Up** / **Down** wrap through the six. Hovering a bottom button also moves focus. A first click on Create, Cancel, or a class button only highlights. A second click on the **same** focused button activates it and plays the menu click.

| Focus | What you see | What happens |
| --- | --- | --- |
| Name | **Enter a character name.** / **Character Name** | Type up to **10** letters or digits |
| Create | Lit only when the name is valid **and** the six numbers total **70** | Sends the request |
| Cancel | Highlight when focused | Returns to the roster. Nothing is saved |
| Warrior | **Sets stats for a basic Warrior** | Fills STR **14** VIT **12** DEX **14** INT **10** MAG **10** CHR **10** |
| Mage | **Sets stats for a basic Mage** | Fills STR **10** VIT **12** DEX **10** INT **14** MAG **14** CHR **10** |
| Priest | **Sets stats for a basic Priest** | Fills STR **14** VIT **10** DEX **10** INT **10** MAG **12** CHR **14** |

You can still nudge the attribute arrows after a class click. Those buttons are not a class lock.

**Escape** or Cancel returns to the roster.

This Helbreath screen does **not** submit on **Enter**. Use Create.

## Look and attribute arrows

Each look row has a left and right arrow. The arrows wrap.

| Row | Hover help | Choices |
| --- | --- | --- |
| Gender | **Select character's gender.** | 2 |
| Skin Color | **Select character's skin.** | 3 |
| Hair Style | **Select character's hairstyle.** | 8 |
| Hair Color | **Select character's hair color.** | 16 |
| Underwear Color | **Select the color of underwear.** | 8 |

Each attribute row has plus and minus. Plus does nothing when that row is **14** or when no points are left. Minus does nothing when the row is **10**. Hover help repeats the STR / VIT / DEX / INT / MAG / CHR lines. For what those numbers do, see [what each attribute controls](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Attributes).

The right-hand gauges are a preview, not a second pool:

| Gauge | From the six numbers |
| --- | --- |
| Hit Point | Vitality × **3** + **2** + Strength ÷ **2** |
| Mana Point | Magic × **2** + **2** + Intelligence ÷ **2** |
| Staminar Point | Strength × **2** + **2** |

## Create highlight and refusals

Create uses the lit button art only when the form is ready **and** focus is on Create.

When Create is hovered, the help names the first problem:

| Help | Cause |
| --- | --- |
| **Please enter a character name.** | The name box is empty |
| **You need to select your character class.** | The six numbers do not yet total **70** |
| **Cannot use special characters** / **type another name.** | The name has punctuation or a space |
| **The character's name is not appropriate.** | The game also refuses a leftover banned-word list |
| **Create with the character** / **with the above settings.** | The form is valid |

## Submit and what replaces the panel

A good send opens the same wait as [login](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Login). For the box, see [waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting).

**Success**

- Helbreath: **New character created.**

You return to the [roster](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#select-character). The new name is in one of the four slots. You are not in the world yet.

For host refusals, see [create a character from the roster](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#create-character-roster).
