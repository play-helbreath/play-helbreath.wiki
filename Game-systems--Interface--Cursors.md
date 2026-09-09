# Cursor states

This is the **pointer shape**. For names and target marks, see [target indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Target-indicators). For who a click will hit, see [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection). For what red and green mean, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors).

## What you are looking at

The client hides the system arrow and paints its own sprite. Empty ground and most windows use the **plain arrow**.

| Look | When it shows | Next click |
| --- | --- | --- |
| Plain arrow | Empty ground, shell, most dialogs | Walk, turn, or use that control |
| Flickering pickup | Pointer on a ground pile | [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up) |
| Sword | Hostile figure (Enemy) | Attack if the target rules allow |
| Talk / friendly | Neutral or Friendly figure | Talk in peace, or nothing |
| Blue spell | Waiting F7 / F2 target on empty ground or a friend | Cast there |
| Red spell | Waiting target on a hostile figure | Cast there |
| Hourglass | Front-door wait, or a spell still winding up | Nothing useful yet |
| Grab hand | An item asked you to pick a tile or another pile | Finish that [use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) |
| Five white dots | [Observer](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Camera) pan | Slide the view, not a swing |

The pickup look **flickers** (two frames). That is the only everyday animation.

A dragged bag icon **follows** the pointer. The arrow can stay the plain one under it. The name, **Weight**, and **Endurance** can print beside the drag.

## Valid and invalid

The sword does **not** promise a hit. Peace, safe-attack, range, and Ctrl rules still apply. Read [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection).

Hourglass during a cast means the command is not ready. Wait for the blue or red spell look.

A civic ShopKeeper, Howard, or Tom never takes the sword from an ordinary point. Hold **Ctrl** to force a target.

## Cancel

| You are | How you stop |
| --- | --- |
| Waiting on a spell target | Right-click or **Esc**. Prints **Canceled** |
| Dragging a bag icon | Drop in the field, or outside to [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop). Snap-back means the move failed |
| Item grab-hand | Right-click cancels that pointing |

Moving off a figure clears the sword or talk look. There is no sticky cursor.

## Front door

[Waiting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) uses the hourglass. Connection lost and version-mismatch use the plain arrow. Loading has no useful pointer.
