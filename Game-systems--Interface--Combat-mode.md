# Combat-mode toggle

This is **Tab** and the shell sword. For **Home**, see [safe-attack toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Safe-attack). For what each stance allows, see [combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode).

For the first-hour toggle, see [combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode). For the compact key list, see [controls quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Controls).

## How to toggle

| Gesture | Result |
| --- | --- |
| **Tab** in the world | Ask the world to flip peace / attack |
| Left-click the sword cluster **362–404**, **434–475** | Same flip. Plays the leftover click tone |
| Start a learned spell while peace | Helbreath also asks for attack as part of the cast |

The event list prints **Converted to attack mode.** or **Converted to peace mode.** only when the world bit changes.

**Tab** on the menu, login, or roster walks focus. It is not this switch.

## How to recognize it

| You see | Stance |
| --- | --- |
| No sword on the shell | Peace |
| Sword at **368, 440** | Attack. One frame when [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack) is on, another when it is off |
| Weapon drawn on your figure | Attack. Other players see that |
| Weapon put away | Peace |

Hover the cluster to highlight it.

For the mark, see [status indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators).

## What refuses

Dead and [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) ignore the flip. There is no **Converted** line.

Helbreath still sends **Tab** and the click while you are dead. The world drops them.

A brand-new character is peace. The game can write the attack bits into the character file, so a later login can already be attack. The event list does not reprint until you flip.

## While you type

Helbreath **Tab** still flips combat while the chat line is open.
