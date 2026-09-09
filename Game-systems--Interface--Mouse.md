# Mouse controls

This is all **mouse gestures**. For the shape of the pointer, see [cursors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors). For what a target is, see [target indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Target-indicators). For how a click confirms, see [action feedback](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Action-feedback).

For bag source and target pairs, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag). For spell target, see [targeted magic input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-magic). For skill target, see [targeted skill input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-skill).

## Buttons

Helbreath reads **left**, **right**, and the **wheel**. There is no everyday **middle** button.

Helbreath never does that.

## Point

No click. The name **is** the inspect.

| Pointer over | What you see |
| --- | --- |
| Empty ground | Plain arrow. |
| A figure | Name and standing on that body |
| A ground pile | Flickering pickup look |
| Shell **Rest Exp** strip | **Rest Exp: N** while you hover |
| Guide-map square | `x, y` or a building name |

Move off and the target is gone. There is no sticky ring in the game.

## World (the 640×427 playfield)

Windows on top steal the click. The shell (y **427** and down) is not this table.

| Gesture | Result |
| --- | --- |
| Left-click empty ground | [Walk](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) or keep stepping toward that tile |
| **Shift**+left-click empty ground | Same path as a [run](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) |
| Left-click a figure | Talk in peace, or [attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode) if target rules allow |
| **Ctrl**+left-click a civic body | Force a target. |
| Left-click a pile on your tile | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up) |
| Left-click and hold on a live target | Helbreath keeps reading that tile until you release |
| Right-click empty ground | [Stop](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run), then [turn](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#turn-face) that way |
| Right-click while a spell or item is pointing | [Cancel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors). Prints **Canceled** |
| Double-click a guide-map tile | Long walk toward it |

A corpse is not a live target. That click walks or picks up.

You cannot walk, turn, attack, or pick up while dead.

## Bottom shell

| Gesture | Result |
| --- | --- |
| Left-click a window icon | Open or close F5–F9 or F12 |
| Left-click the city-duty mark | Crusade toolkit ([event dialogs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-dialogs)) |
| Left-click the level-up mark | Does **not** open spend on the game. Use **F5** |
| Left-click the combat sword | [Combat-mode toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-mode) |

Gauges do not spend a click. Hover the map strip for remaining experience.

## Leftover boxes

| Gesture | Result |
| --- | --- |
| Left-click a control | That plate or row |
| Left-drag the frame | Move the box |
| Right-click the box | Usually closes it. A few refuse (Level Up Settings, fishing, upgrade, duty picker) |
| Wheel | Scroll F9, help text, shop and bank lists when that box is on top |
| Double-click an F6 icon | [Use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) or [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) |
| Left-drag an F6 icon | [Item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag) |

Right-click close waits about **300** ms so it does not eat the click that opened the box.

## Front door

Left-click a lit lane (Connect, the middle account lane, Exit). Hover lights the row. The pointer is the ordinary arrow.

[Waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) uses the hourglass. Clicks do nothing useful there.
