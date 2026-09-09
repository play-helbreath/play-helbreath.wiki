# Target indicators

This is what the **world** draws when you point or click. For the pointer shape, see [cursors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors). For how a target is chosen, see [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection). For hover names, see [target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect). For every name kind, see [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names). For how a body is drawn, see [creature sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Creature-sprites).

Helbreath has **no** sticky selected-target ring. The object under the mouse is the target. Move off it and it is cleared.

## Figures

Point at a person, NPC, or creature. The **name** paints on that figure. That is the inspect. There is no extra Inspect key.

A second line can add standing:

| Color / tag | Who |
| --- | --- |
| City civilian / combatant / criminal, Traveller, or a guild title | Players |
| **(Enemy)** red | Other city, or a criminal. NPCs use this too |
| **Neutral** blue | Traveler, or a civilian facing the other city |
| **(Friendly)** green | Same city |

For the RGB table, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors). For the pair catalog, see [player relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-relationships).

## Ground piles

Helbreath does not outline a pile. The pointer changes (later).

## Empty ground

Helbreath: no mark. A later click walks or turns.

| Tint | Meaning |
| --- | --- |
| Blue | A walk target |
| Yellow | An adjacent turn |
| Green | Your own tile |
| Red outline, footer **attack** | Adjacent combat target |

## Combat target

A combat target is the **tile you click** and the live body on it. Helbreath keeps reading that tile while the button is down. Release and the target is gone.

A corpse or Pretend-Corpse is not a live target. That click walks or picks up.

Your own tile is a pickup when a pile is there, not a swing at yourself.

## Spell target

A waiting F7 / F2 cast steals the next world click. That target is a cast, not a swing. Helbreath does not draw a second ring for it. Cancel with a right-click that clears pointing or **Esc**.

Area spells still use that one click. There is no painted radius in the game.

## Invalid and cleared

| You see | Meaning |
| --- | --- |
| No name | Empty ground, or you moved off the figure |
| Invisible enemy | Usually not drawn. You cannot point at them |
| Peace / safe-attack refuse | The name can still show. The click will not injure |
| Dead | You cannot start a swing |
