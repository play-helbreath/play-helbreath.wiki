# Quit flow

This is the **goodbye** screen after **Exit** on the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu). It is not a Yes / No confirm. For **F12 Log Out** from the world, see [logout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Logout).

## What you are looking at

The quit art fills the 640×480 view. After a short fade, a second plate sits at **255, 123**. A grey **Helbreath** mark sits in the lower left. This Helbreath paint also shows the main-menu author credits here.

There are **no** buttons. The whole screen is the click. You cannot return to the menu from here.

## How you get here

| Door | The game |
| --- | --- |
| Main-menu **Exit** (click or Enter) | This screen |
| Titlebar close on the main menu | This screen |
| Titlebar close while loading | Native close. No goodbye |
| Titlebar close in the world | Starts the **11** s [logout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Logout) count |
| **Connection Lost!** after a command-line handoff | This screen after five seconds |
| [Version-mismatch](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Version-mismatch) | Same wallpaper, plus the reject box, then close |

**Escape** on the main menu does **nothing** in the game.

## How it ends

Click anywhere, **Enter**, or **Escape** destroys the window. After about **100** paints (about **1.7** s) the game closes by itself even if you do nothing.

The first Exit click is ignored until you release it, so the same press does not skip the fade.

The game closes from this menu. You have not entered a character into the world.

## Other out-of-world leaves

These are **not** this screen:

| Where you are | This Helbreath leave |
| --- | --- |
| [Waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) | Escape after the hold → main menu |
| [Login](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Login) | Escape / Cancel → main menu |
| [Roster](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select) | Escape / Cancel → main menu |
| [Password-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Change-password) | Cancel → roster. Escape → main menu |
| [Connection-lost](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Connection-lost) | Five seconds → main menu |
| [Loading](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Loading) | Bar finishes → main menu |

A form you leave by Cancel keeps unsaved typing. It is not written. A wait you Escape from drops the socket.
