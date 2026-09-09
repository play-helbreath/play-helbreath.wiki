# Movement and combat controls

<a id="walk-run"></a>

## Walk and run

Once you are in the world, movement is mostly the left mouse button. For all mouse gestures, see [mouse controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Mouse). For how the figure slides, see [movement poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Movement-poses). Click a ground tile. Your character faces that way and steps toward it. One accepted step, the slide, and every common refusal are [Walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking).

<a id="walk-run-click-to-move"></a>

### Click to move

- Click an **adjacent** empty tile to take one step.
- Click a **farther** empty tile to keep stepping toward that tile until you arrive, something occupies the next step, or the ground there is blocked. The long path is [click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move).
- Walls, water, and other people do not take a step. Click a clear tile instead.
- You cannot walk while dead.

The figure slides from tile to tile. That slide is the confirmation that the step was accepted. If you stay put, the click did not become a walk — you may have hit a person, a blocked tile, or a window.

Picking up items and attacking are related articles. An adjacent occupied tile is not a walk.

<a id="walk-run-walk-versus-run"></a>

### Walk versus run

Walk is the default. The step is slower and does not spend Staminar Point. The system page is [Walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking).

Run is the same click, faster. The system page is [Running](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running):

- Hold **Shift** while you click, and keep Shift down if you want the later steps of a long click to stay runs.
- Helbreath also toggles a lasting run mode with **Ctrl+R**.

Each accepted run step spends **1** Staminar Point. When Staminar Point is 0, the same click walks. Drink a **BigGreenPotion** or wait for stamina to return. The bar itself is [Staminar Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp).

<a id="walk-run-how-to-stop"></a>

### How to stop

You stop when you reach the tile you clicked, or when the next step cannot be taken.

Helbreath also treats a **right-click** as a stop (it can then become another command if the cursor is on something).

Turning in place without traveling is on [turn and face](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#turn-face). Looking around without stepping is on [pan the view](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#pan-view).

<a id="turn-face"></a>

## Turn and face

Your character always faces one of eight directions: north, northeast, east, southeast, south, southwest, west, or northwest. The figure’s feet and body show which one. Why facing matters, and every supported turn, are [Turning and facing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning).

[Walking](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) or running already turns you toward the tile you clicked. Use this page when you want that facing **without** taking a step.

<a id="turn-face-why-facing-matters"></a>

### Why facing matters

A click swing [faces the target for you](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements).

You cannot turn while dead.

<a id="turn-face-how-to-turn-in-place"></a>

### How to turn in place

Helbreath: **right-click** empty ground in the direction you want. The character stays on the same tile and looks that way. Other players see the new facing.

- Hold **Ctrl** and **left-click** a tile in the direction you want.
- Or **right-click** an **adjacent** empty tile.

See [pan the view](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#pan-view).

If you are already facing that way, nothing changes.

<a id="turn-face-what-you-should-see"></a>

### What you should see

The standing figure rotates to the new compass point and does not slide. If the figure also moves, you issued a walk, not a turn — see [walk and run](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run).

<a id="pan-view"></a>

## Pan the view

The ordinary camera stays on you. Helbreath does not let a living character drag the world around. Walk toward what you want to see, or open the guide map with Ctrl+M. For the visual guide, see [camera](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Camera).

<a id="pan-view-helbreath"></a>

### Helbreath

The view follows your steps. There is no everyday drag-pan.

**Observer Mode** is a later, server-granted look. The event list says **Observer Mode On. Press 'SHIFT + ESC' to Log Out...** Push the mouse to a screen edge to slide the view. That is not the first-hour camera. A beginner on `default` stays centered on the figure.

<a id="target-inspect"></a>

## Target and inspect

Point at the world before you click. The mouse tells you what the next click will mean. The playfield those clicks hit sits on the [world viewport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Viewport). For the visual marks, see [target indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Target-indicators). For pointer shapes, see [cursor states](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors). For all mouse gestures, see [mouse controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Mouse).

<a id="target-inspect-people-npcs-and-creatures"></a>

### People, NPCs, and creatures

Move the pointer onto a figure. Helbreath writes the **name** on that figure. A second line can add standing:

- **Aresden Civilian** / **Combatant** / **Criminal**, the Elvine lines, **Traveller**, or a [guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-names) title
- **(Enemy)** in red on NPCs — the other city, or a criminal. Player names use the same colors
- **Neutral** in blue — a traveler, or a civilian facing the other city
- **(Friendly)** in green — the same city

The pair catalog (side, party, guild, criminal, war) is [player relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-relationships).

NPCs use the catalogue name (ShopKeeper-W, Howard, a Slime) plus Enemy / Neutral / Friendly the same way.

You do not need a separate Inspect key. The name **is** the inspect. For every name kind, see [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names). Why a figure is on your screen at all is [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility).

<a id="target-inspect-ground-items"></a>

### Ground items

A pile on the ground is an item, not a person. In the game the mouse cursor flickers to a pickup look when it sits on that pile.

Picking it up is on [pick up an item](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up).

<a id="target-inspect-empty-ground"></a>

### Empty ground

No name. A later left-click [walks](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) or [turns](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning). Helbreath keeps the ordinary arrow cursor on empty ground.

Do not click it until you have read [combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode). Who a click will attack, and when that target is lost, is [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection).

<a id="target-inspect-what-is-selected"></a>

### What is selected

There is no sticky “selected target” ring from this hover. The object under the mouse is the one a click will use. Move off it and you are no longer pointing at it. Combat target rules are [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection).

<a id="combat-mode"></a>

## Combat mode

Helbreath has two stances: **peace** and **attack**. You walk in both. You only fight in attack mode. The full stance rules are [combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode).

<a id="combat-mode-how-to-toggle"></a>

### How to toggle

Press **Tab**, or click the combat icon on the bottom bar (the left cluster, above the chat line).

The event list prints **Converted to attack mode.** or **Converted to peace mode.** Helbreath uses the same lines.

The figure draws its weapon in attack mode and puts it away in peace. The bottom-bar icon lights when you are in attack mode. For the visual guide, see [combat-mode toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-mode). For the sword mark, see [status indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators).

You cannot toggle while dead.

<a id="combat-mode-what-each-stance-allows"></a>

### What each stance allows

| Stance | You can | You cannot |
| --- | --- | --- |
| Peace | Walk, talk, pick up, open windows | Land a melee hit; cast ordinary magic |
| Attack | Walk and fight | Some civic actions that demand peace (related articles) |

Helbreath refuses magic with **You can't cast magic in peace mode.**

A click on an adjacent person while you are still in peace will not land. Tab first. How that click names a target is [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection). Starting a spell in the game will try to switch you into attack mode as part of the cast.

Safe-attack (Home) is a second switch that sits on top of attack mode. See [safe-attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack). The combat icon can look slightly different when safe-attack is off.

Leave attack mode with Tab or the same icon when you are done fighting, especially in town. The first-hour hunt is [fight the first creature](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-combat).

<a id="safe-attack"></a>

## Safe-attack mode

Safe-attack sits on top of [combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode). It is the switch that keeps you from turning a same-city click into a crime. The full table is [safe-attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack). For the visual guide, see [safe-attack toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Safe-attack).

<a id="safe-attack-how-to-toggle"></a>

### How to toggle

Press **Home**. The combat icon on the bottom bar changes with it (one frame when safe-attack is on, another when it is off).

Helbreath prints **Safe attack mode activated.** or **Safe attack mode inactivated.** in the event list.

You cannot toggle while dead.

<a id="safe-attack-what-it-protects"></a>

### What it protects

With safe-attack **on**, Helbreath will not let a melee hit injure a same-city innocent (or another allowed ally). The swing can still play. A fight-zone exception exists for a different guild; that is not the first hour.

Creatures and enemy-city players are still legal targets. Helbreath also cuts those allowed player hits in half while safe-attack is on.

<a id="safe-attack-defaults"></a>

### Defaults

A Helbreath login starts with safe-attack **off** until you press Home.

For the first hour, leave it **on** once you have toggled it. Hunt with Tab attack mode. Turn safe-attack **off** only when you intend to hit a player the safety would refuse.
