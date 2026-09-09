# The gameplay HUD

The live HelGame screen is always **640×480**. The world fills the top **427** pixels. A fixed bottom shell fills the remaining **53**. Windows you open sit on the world, not in a second screen.

![The gameplay screen, with the guide map at upper right and status bars and shortcuts along the bottom.](https://raw.githubusercontent.com/wiki/play-helbreath/play-helbreath/assets/screenshots/gameplay-hud.png)

The gameplay screen, with the guide map at upper right and status bars and shortcuts along the bottom.

This page names every major region. The visual guide for the playfield sits on the [world viewport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Viewport). For pointer gestures, see [mouse controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Mouse). How to read the gauges is [HP, MP, SP, hunger, and status](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Vitals). How to tell talk from notices is [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). The bag and doll are [inventory display](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Inventory-display). The [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map) is the telescope. F12 is the [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--System-menu).

## Labeled layout

```
0 +----------------------------------------------+
| Event list (top, six short lines) |
|  |
| PLAYFIELD |
| 640 × 427 |
| names, speech, weather, floating windows |
| Event list (lower, six short lines) |
| Chat type-in |
427+----------------------------------------------+
| HP |
| MP SP / map or rest-exp sword icons |
+----------------------------------------------+
```

| Region | Where | What it is for |
| --- | --- | --- |
| Playfield | Top 640×427 | Walk, fight, pick up, look |
| Event list | Upper-left and lower-left of the playfield | Action results, notices, other people's talk |
| Chat type-in | Just above the shell | The line you are about to send |
| HP / MP bars | Left of the shell | Whether you can stay in a fight or cast |
| SP bar | Middle of the shell | Whether you can keep running |
| Map / rest-exp strip | Middle of the shell, under the SP bar | Where you are, or how much experience remains |
| Combat icon | Sword left of the six buttons | [Peace or attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode) |
| Window icons | Right of the shell | Character, bag, magic, skills, chat log, system |
| Hover names | Next to the pointer | [What the next click will hit](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect) |
| Speech / hits | Over figures | Who said what, and damage |
| Floating windows | Over the playfield | F5–F9 and F12; |

Hunger is not a bar. It arrives as event-list lines when you are getting empty. Poison writes **Poisoned** on the HP bar in the game.

## The playfield

This is the map around your character: ground, people, creatures, items, weather, and night tint. Left-click empty ground to [walk](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run). The pointer over a figure or pile is [inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect).

The camera stays on you in the game.

If you die, movement and attack lock.

## The bottom shell

The shell never moves. It is the icon panel: gauges on the left, a long stamina bar and a location line in the middle, a combat sword, then six window buttons.

### Gauges

Two short bars sit on the far left: **HP** above **MP**, each with a number. A longer **SP** bar sits to their right.

The bars shrink as the value falls. For the visual guide, see [resource status bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars). What to do when they run down is on [HP, MP, SP, hunger, and status](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Vitals).

### Location and experience

The middle strip under the SP bar is a text lane, not a fourth resource.

- Helbreath writes the **map name** and your **tile** (`name(x,y)`).
- Point at that strip, or hold **Ctrl**, and Helbreath switches the same lane to remaining experience (**Rest Exp: …**). How the total rises is [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience).

The visual guide sits on the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guide-map).

### Combat sword

The sword at the left of the button row is the same switch as **Tab**. It lights in [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode). It can look slightly different when [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack) is off. For those marks, see [status indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators).

During a Crusade, Helbreath can add a city-duty icon just left of the sword. When you have unspent level-up points, a level-up icon can use that same place.

### Window buttons

Left to right, the six buttons match the keys:

| Button | Key | Opens |
| --- | --- | --- |
| Character | **F5** | Status, attributes, paper doll. Visual: [character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog); [equipment panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment). **Quest** opens the [tracker](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-track) |
| Inventory | **F6** | The bag. Visual guide: [inventory panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory) |
| Magic | **F7** | The spell book. Visual: [magic dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-dialog) |
| Skill | **F8** | The skill list. Visual: [skill dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Skill-dialog) |
| History | **F9** | Chat log. Visual guide: [chat log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log) |
| System | **F12** | Options, logout, restart. Visual: [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--System-menu) |

Press the key or click the button. Press it again to close. [Essential shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Shortcuts) is the key index.

Helbreath highlights the art and does not print those English labels.

The tiny **Helbreath** version mark on the far-left of the Helbreath shell is chrome.

## Messages and the chat line

Helbreath keeps two short stacks of six lines each on the playfield, at the upper left and just above the shell. A line fades after about five seconds. Color tells chat from notices; that reading is [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). The visual guide sits on the [event and system log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log).

When you type, Helbreath opens a dim strip just above the shell (around the 414-pixel line) for the words you are about to send.

## Floating windows

F5–F9 and F12 open dialogs over the playfield. You can drag most of them. They hide the world under their art. Close them with the same key, or **Esc**, when you need the ground again.

Helbreath opens that map with **Ctrl+M** or the Guide Map line inside F12.

**F2** / **F3** / **F4** are Helbreath item-or-spell shortcuts, not extra panels. See [magic and skill shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#ability-shortcuts). For the visual guide, see [magic shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-shortcuts).

## Cursor, names, and speech

The pointer is part of the HUD. A name on a figure, a pickup look on a pile, and a held item following the mouse while you drag are all screen regions, not a different mode. For pointer shapes, see [cursor states](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors).

Talk you send appears over your head as well as in the log. Hits float as short numbers. Those overlays live on the playfield and do not replace the event list. For the path map, see [action feedback](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Action-feedback).
