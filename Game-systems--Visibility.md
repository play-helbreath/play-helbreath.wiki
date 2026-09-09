# Visibility and nearby objects

You do not see the whole map. You see a **window** around your tile. The cut that paints that window sits on the [world viewport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Viewport). People, creatures, ground piles, and many effects exist only for you while they sit inside that window.

[Target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect) is how a visible figure is named. For every name kind, see [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names). This page is why they appear, update, or vanish. For the exact box, first-land dump, and hide table, see [Visibility](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Visibility).

## The window

Helbreath uses the same live range: about **ten** tiles east or west of you and **eight** tiles north or south. That is wider than the 640×480 playfield, so a figure can enter at the edge before it is in the middle of the screen.

You only see actors on **this** map. A player one map away is invisible here even if the coordinates match.

[Local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat) uses a tighter Helbreath box (**9** by **6**). Seeing someone does not mean they hear an unmarked say.

When you first land on a map, the client also loads a rectangle of ground around you (about **21×16** tiles). Walking then adds and drops the edge. Changing maps is the travel guide.

## Appear, update, vanish

| What happened | What you see |
| --- | --- |
| Someone walks into range | They appear, already facing their last heading |
| They walk, run, attack, or turn while still in range | Their figure updates |
| They walk out of range, log out, or change maps | They vanish. There is no off-screen slide |
| You walk | The same adds and drops happen around **you** |
| A pile is dropped or picked up in range | The pile appears or disappears |
| A mineral, flag, fire, or similar object is created or removed in range | That object appears or disappears |

Helbreath agrees on this enter / update / leave loop.

A vanished figure is not dead. Walk toward where they were, or wait for them to come back in range.

## What can hide a visible tile

- **Invisibility** (spell, potion, or scroll) can hide a player who is still in range. **Detect-Invisibility** and some later checks reveal them. The flag’s life is [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects).
- **Observer** (watch mode) does not draw a body for other players.
- Fog of the screen is not fog of war. Tiles behind a wall that are still in range still receive nearby people if they stand there. Walls block **steps**, not this window.

Names and city colors on a figure you can already see are [target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect).

## Looking without walking

It does not, by itself, load a new awareness window. You still only receive people around **your** tile.

Helbreath observer panning (GM) can ask the world for a shifted window. Ordinary play does not.

If a figure looks wrong or is missing while they should be next to you, take a step or wait. The next enter/update from the world is the recovery, not a local guess.
