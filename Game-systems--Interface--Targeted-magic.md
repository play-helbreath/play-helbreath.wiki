# Targeted magic input

This is how you **pick a spell and click a target**. For shared target rules, see [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). For how a land looks, see [magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects). For the book, see [magic dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-dialog).

For the first-hour cast, see [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic).

## How pointing starts

1. **Tab** to attack. Peace prints **You can't cast magic in peace mode.** Starting a spell also asks for attack.
2. Empty hands. Helbreath: **Your hands must be free for casting magic.**
3. Pick a learned name on **F7**, or fire **F2** / **F3** / **F4**.
4. The next **world** left-click is the target. There is no confirm box.

A leftover click is not the target. For the blue / red spell pointer, see [cursors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors).

You cannot pick another F7 name while pointing is still on.

## How you cancel

| Gesture | Result |
| --- | --- |
| Right-click | Pointing ends. **Canceled** |
| **Esc** | Same on the game |

A left-click is never a cancel. That click **is** the target.

After the target is sent, walk and Tab-to-peace do not rewind it ([casting interruption](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-interruption)).

## Every target shape

The target is always one **tile**. The shape is what the world does with it.

| You click | Shape | Details |
| --- | --- | --- |
| Your figure, or the tile you stand on | Self | [Self-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Self-target-magic) |
| A live figure | Actor | [Actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic) |
| Empty ground (the tile is the effect) | Tile | [Tile-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Tile-target-magic) |
| A center tile for a splash | Area / box | [Area](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Area-target-magic) / [rectangle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rectangle-target-magic) |
| A far tile the bolt walks toward | Line | [Line-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Line-target-magic) |
| A field or storm name | Field / storm | [Field](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic) / [storm](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic) |
| A wall name | Wall | [Wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic) |

There is no “out of range” line. If you can see the tile (about **10** by **8**), you may click it.

A corpse or Pretend-Corpse is empty ground. An invisible figure is not a target.

## What refuses the click

| You see | Why |
| --- | --- |
| **You can't cast magic in peace mode.** | Still peace |
| **Your hands must be free for casting magic.** | Weapon or shield on |
| **Can't cast while using a skill.** | A skill lock |
| **Canceled** | You dropped the wait |
| Silence | Dead, a no-attack map, a safe-tile offensive name, or an unknown refuse |

Safe-attack does **not** block the target. It can raise mana in the game.
