# Resource status bars

This is the **HP / MP / SP** row on the bottom shell, and the text lane under the SP bar. For what the numbers mean, see [HP, MP, SP, hunger, and status](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Vitals). For the whole HUD, see [the gameplay HUD](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Hud).

Hunger has **no** bar. For combat icons, see [status-indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators).

## What you are looking at

The shell starts at y **427**. The gauges never move.

| Gauge | Where | Number | Color |
| --- | --- | --- | --- |
| **HP** | **23, 437** | **85, 441** | Red (**200, 100, 100**) |
| **MP** | **23, 459** | **85, 463** | Blue (**100, 100, 200**) |
| **SP** | **147, 435** | None in the game | The long trough |

The number is the **current** amount, not the maximum. **F5** lists current / maximum. For the digit face and the **Poisoned** letters, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts). For what those tints mean, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors).

A dark cover grows over each trough as the value falls. Full is no cover. Empty is a full-length cover. Current cannot sit above the maximum; extra heal stops at the cap.

There is **no** hunger trough. Hunger only speaks as [event-list](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log) lines.

## Warnings on the bars

| You see | What it means |
| --- | --- |
| **Poisoned** on the HP trough | You are poisoned. The HP number tints. Ticks stop at **1** |
| A short HP trough, or **Warning! HP is very low. Danger!!** | Current HP is below **20**. That line is an event, not a new color |
| SP trough empty | You [walk](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#walk-run) instead of run |

Poison does not change the MP or SP troughs.

## Location and remaining experience

The lane under the SP bar (**135–328**, y **456**) is not a fourth resource.

For the location string, see [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names).

Default:

**mapname(x,y)**

in dull gold (**200, 200, 120**).

Point at that strip (**144–317**, **434–477**), or hold **Ctrl**, and the same lane switches to remaining experience:

**Rest Exp: N(P.pp%)**

That is how much you still need for the next level, then the percent of this level already earned. At or past the next-level total it prints **Exp: N(100.00%)**.

For how the total rises, see [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience).
