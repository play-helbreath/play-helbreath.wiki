# Character dialog

The **F5 Character Info** panel shows your character's equipment, name and standing, level, experience, Health, Mana, Stamina, carried weight, enemy kills, and six attributes. The equipment figure occupies the left side of the same panel; the numerical values appear on the right and below it.

![Character Info shows equipment, attributes, health, mana, stamina and carried weight.](https://raw.githubusercontent.com/wiki/play-helbreath/play-helbreath/assets/screenshots/character-panel.png)

Character Info shows equipment, attributes, health, mana, stamina and carried weight.

For how those six are spent, see [attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation). For what each derived `N/M` means, see [derived statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics).

Helbreath writes the numbers in Comic Sans ([fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts)).

## What you are looking at

Press **F5** or click the Character button. Labels are painted on the frame. The client only writes the numbers and the two title lines.

| Line | What it prints |
| --- | --- |
| Name row | `Name : ` then city **Contribution (N)**. While [PK-Count](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-standing) is above **0**, **Criminal (N)** is jammed in with no space before Contribution |
| Standing row | **Traveller**, or **Aresden** / **Elvine** **Civilian** / **Combatant**. A guild appends `(Name Guildmaster)` or `(Name Guildsman)` with no space before `(` |

**Traveller** on this sheet keeps that spelling. For civilian versus Combatant, see [hunter mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunter-mode). For city Contribution, see [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution).

## The columns

Values sit in the right column except the six attributes, which sit in two rows of three.

| Label on the art | Format | Details |
| --- | --- | --- |
| Level | `N` | [Leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling) |
| Exp | Current experience | Leveling |
| Next.Exp | Experience for the next ordinary level | Leveling |
| Health / Mana / Stamina | `current/max` | [Status bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars); maxima on derived statistics |
| Max.Load | `current/max` kilos | [Carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) |
| EK.Count | `N` | [EK standing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-standing) |
| STR / INT / VIT | Top attribute row | Attribute allocation |
| DEX / MAG / CHR | Bottom attribute row | Attribute allocation |

An [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) on Strength, Intelligence, Dexterity, or Magic paints **placed + Angel** in **blue**. Vitality and Charisma never do that.

Hit Ratio, Defense Ratio, Prize Gold, unspent LU, and hunger are **not** on this sheet. Unspent LU is the yellow playfield label and the [Level Up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points) window.

## Controls

| Control | Where | What it does |
| --- | --- | --- |
| **F5** / Character button | Shell | Open or close this sheet |
| **Esc** | Keyboard | Close |
| Drag the frame | Anywhere on the box | Move it |
| Drop a wearable here | The window | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) (doll page) |
| **Quest** | **15, 340** (**74×20**) | Closes this sheet. Opens the [quest dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quest-dialog) |
| **Party** | **98, 340** | Closes this sheet. Opens the [party dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Party-dialog) |
| **Level Set.** | **180, 340** | Closes this sheet. Opens Level Up Settings. Leftover **0** plus Gizon then opens [majestic statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Majestic-statistics-dialog) from that box |

The three lanes are always drawn. They do not grey when the unspent-point pool is **0** or when you hold no quest.

The child windows open offset **+20, +20** from this sheet.

## Updates

Numbers refresh while the sheet is open. A level increase, a hit, a wear, or a spend rewrites the matching cell. The doll updates with the same wear.
