# Safe-attack toggle

This is **Home**. It sits on top of [combat-mode toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-mode). It is not peace. For the protect table, see [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack).

For the first-hour switch, see [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack). For the compact key list, see [controls quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Controls).

## How to toggle

Press **Home** in the world. There is no shell click for this switch. The sword cluster is Tab.

The event list prints **Safe attack mode activated.** or **Safe attack mode inactivated.** only when the flag changes.

A Helbreath login starts **off**. The enter notify is silent if you are already off.

**Home** on the menu, login, or roster does nothing here.

## How to recognize it

You only see a frame change while you are in **attack** mode.

| You see | Flag |
| --- | --- |
| Sword frame at **368, 440** (safe art) | On |
| The other sword frame | Off |
| No sword (peace) | Hidden. Home still flips |

For the mark, see [status indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators).

## What refuses

Dead ignores the flip in the game. There is no event line.

[Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) does **not** block Home in the game.

The flag is session-only. It is not written into the character file.

## While you type

Helbreath **Home** still flips while the chat line is open.
