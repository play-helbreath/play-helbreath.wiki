# Character selection screen

This is the **four-slot roster** after a good login. For how to pick a slot for play, see [select a character](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#select-character). For how Play enters the map, see [enter the game](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#enter-game). For the wait box, see [waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting). For create, see [create a character from the roster](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#create-character-roster). For delete, see [delete a character](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#delete-character). For the password lane, see [change a password](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Change-password). For the form, see [change-password](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Change-password).

![The Character List, with a selected character and the Start and character-management buttons.](https://raw.githubusercontent.com/wiki/play-helbreath/play-helbreath/assets/screenshots/character-select.png)

The Character List, with a selected character and the Start and character-management buttons.

## What you are looking at

A **640×480** select-character art. Four slots sit across the top. Five action lanes sit on the right. Help text sits under the slots. A grey **Helbreath** mark sits in the lower left. The main-menu author credits do **not** appear here.

An occupied slot shows a walking preview, the character name, the level, and the experience value. Empty slots stay blank. The highlight frame is the selection. Read the name under the figure, not a slot number.

When no lane is hovered, the lower block can also show:

| Line | What it is |
| --- | --- |
| Empty-account / mixed / full help | How to Play, Create, or Delete |
| **Account validated till (Y/M/D)** or **Account use time left** | Account clock. **It is not a registered account.** if none |
| **IP validity Time** or **IP meter-rate term** | IP clock, if the host sent one |
| **Last Logout:** date and time | Most recently used character on this account |
| World title | **ABADDON Server**, **APOCALYPSE Server**, or another title from [select a world](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Select-world) |

Those lines describe the account. They are not a second selection.

## The four slots

Focus starts on the first slot. **Left** / **Right** wrap. A click highlights. A second click on the **same** slot Plays if it is occupied, or opens Create if it is empty. **Enter** does the same.

The game does **not** move the highlight with **Up** / **Down**.

| Slot state | Play / Enter / second click |
| --- | --- |
| Occupied | Starts [enter the game](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#enter-game) |
| Empty | Opens [character creation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Create-character) |

Play on the **lane** when the highlight is empty does **nothing**. Use Create, or click the empty slot twice.

## The five lanes

Hover lights the lane art and replaces the help. A click activates at once. These lanes are **not** in the Left / Right wrap.

| Lane | Hover help | What happens |
| --- | --- | --- |
| Play | **Log in with the selected character.** / click or **Enter** | Plays the highlighted occupied slot. Empty highlight is ignored |
| New Character | **Make a new character.** | Opens Create if fewer than **four** slots are filled. Full roster: nothing |
| Delete | **Delete the selected character…** level **50** rule | Occupied and below **50**: opens the delete box. Empty or **50+**: nothing |
| Change Password | **Change the account password.** | The game opens the password form. |
| Cancel | **Back to the main menu.** | The game returns to the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu) |

**Escape** in the game roster also returns to the main menu.

Default help when no lane is hovered:

| Slots filled | Help |
| --- | --- |
| None | **There is no character in this account.** / four at most / NEW CHARACTER or a blank slot |
| One to three | START to play, and you can still make a new character |
| Four | START to play. Delete after you select a character |

## Delete box

Delete dims the roster and opens **Delete Character**. For the printed name, Yes / No, and the host answers, see [delete a character](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#delete-character). While that box is open, do not use Play.
